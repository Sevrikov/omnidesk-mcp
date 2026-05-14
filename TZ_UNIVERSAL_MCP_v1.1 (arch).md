# ТЗ: Universal Desktop MCP Server v1.1 — Architectural Edition
**Кодова назва:** `omnidesk-mcp`
**Дата:** 2026-05-14
**Версія:** 1.1 (arch) — інтегровано архітектурний ревью після симуляції розробки
**Базується на:** TZ_UNIVERSAL_MCP_v1.md (2970 рядків, 23 variant blocks)
**Статус:** Готово до розробки

---

## Що нового в v1.1 vs v1.0

| # | Розділ | Зміна |
|---|--------|-------|
| §2 | Cargo.toml | +`fastembed` для offline vector embeddings |
| §5.1 | DXGI capture | Уточнено: GPU thread — окремий OS thread, НЕ tokio task |
| §5.2 | GPU init | Додано пояснення чому wgpu не Send між tokio tasks |
| §5.8 | frame_id | Виправлено collision після rebind → AtomicU64 глобальний лічильник |
| §5.11 | OCR кирилиця | ratio-based detection замість `any()` |
| §12 | Bug Memory | **MAJOR**: додано векторний пошук (sqlite-vss + fastembed) |
| §12 | Bug Memory | Нова таблиця `error_patterns` для крос-апп узагальнення |
| §13 | Knowledge Map | `playbooks` → окрема таблиця `playbook_steps` з `success_rate` |
| §14 | **НОВИЙ** | Vector Memory Architecture — повна специфікація |
| §15 | **НОВИЙ** | Deterministic Threading Model — GPU thread vs tokio runtime |
| §16 | **НОВИЙ** | Error Pattern Generalization — навчання між застосунками |
| §10 | Dev Plan | Оновлено: Тиждень 1–6 враховує нові компоненти |

---

## 1. Мета і контекст

### 1.1 Що будуємо

Локальний MCP-сервер (Model Context Protocol) для Windows, що дозволяє LLM-агенту керувати **будь-яким** десктопним застосунком — від браузера до SolidWorks і COMSOL — через єдиний уніфікований інтерфейс.

Агент відправляє одну команду:
```
get_annotated_map()  →  PNG з підсвіченими елементами + реєстр ID
click_element(7)     →  клік на кнопку #7 з карти
```

Сервер сам вирішує: як захопити екран, де шукати елементи, як відправити клік.

**v1.1 ключова ідея:** кожна взаємодія збагачує векторну пам'ять — система стає розумнішою з кожним проходом, семантично знаходить схожі помилки і не повторює їх.

### 1.2 Чому не підходять існуючі рішення

| Рішення | Проблема |
|---------|---------|
| pyautogui | Захоплює фізичну мишу, блокує ПК |
| Selenium/Playwright | Тільки браузер |
| AutoHotkey | Немає AI-інтеграції, крихкі скрипти |
| OpenAI Computer Use | Хмарний, дорогий, немає доступу до Win32 API |
| PrintWindow + OCR | Чорний екран на OpenGL/DirectX (SolidWorks, COMSOL) |

### 1.3 Ключові вимоги

- **Фоновий режим:** бот працює, користувач продовжує роботу за ПК
- **Будь-який рендерер:** OpenGL, DirectX, Vulkan, Java Swing — через DXGI
- **AMD Radeon GPU:** preprocessing і overlay рендеринг на wgpu/Vulkan
- **SoM візуальна карта:** PNG з кольоровими підсвічуваннями для LLM
- **Нативні API:** SolidWorks COM, COMSOL mph — без зайвих кліків
- **Надійність на реальному UI:** фільтрація шуму, злиття фрагментів, frame_id
- **Векторна пам'ять [v1.1]:** semantic search по помилках, крос-апп узагальнення

---

## 2. Технічний стек

### 2.1 Ядро (Rust) — повний Cargo.toml

```toml
[package]
name    = "omnidesk-mcp"
version = "0.1.0"
edition = "2021"
description = "Universal Windows Desktop Automation MCP Server"

[dependencies]
# === MCP протокол ===
# NOTE: rmcp 0.1 НЕ має proc-macro #[tool]. Реєстрація через ServerHandler trait.
rmcp        = "0.1"
tokio       = { version = "1", features = ["full"] }
serde       = { version = "1", features = ["derive"] }
serde_json  = "1"

# === Захват екрану ===
# DXGI Desktop Duplication — єдиний спосіб захопити OpenGL/DX/Vulkan вікна
windows-capture = "1"

# === Win32 API ===
windows = { version = "0.58", features = [
    "Win32_UI_WindowsAndMessaging",
    "Win32_Graphics_Gdi",
    "Win32_Foundation",
    "Win32_System_Com",
    "Win32_UI_Accessibility",
    "Win32_System_Threading",
    "Win32_UI_HiDpi",
] }

# === UI Automation ===
uiautomation = "0.3"

# === GPU (AMD Radeon через Vulkan/DX12) ===
wgpu     = "22"
bytemuck = { version = "1", features = ["derive"] }
pollster = "0.3"

# === OCR ===
leptess = "0.14"

# === Visual DOM ===
arc-swap    = "1"
parking_lot = "0.12"

# === Пошук елементів ===
fuzzy-matcher = "0.3"

# === PNG encode для SoM карти ===
image  = "0.25"
base64 = { version = "0.22", features = ["alloc"] }

# === Bug Memory + Knowledge Map ===
rusqlite = { version = "0.31", features = ["bundled"] }
uuid     = { version = "1", features = ["v4"] }
chrono   = { version = "0.4", features = ["serde"] }

# === Векторні Embeddings [v1.1] ===
# all-MiniLM-L6-v2: 22MB ONNX модель, ~2мс/embedding, offline, 384-dim
# Вантажиться при старті, модель кешується в XDG_DATA_DIR або %APPDATA%
# Не потребує мережі після першого завантаження
fastembed = "3"

# NOTE про sqlite-vss:
# sqlite-vss = HNSW vector search extension для SQLite.
# На Windows (2026-05): пакет нестабільний, потребує ручного build з C++.
# СТРАТЕГІЯ v1.1: embeddings зберігаємо як BLOB в rusqlite,
# cosine similarity реалізуємо в Rust (brute-force на ~1000 записів: < 1мс).
# Мігрувати на sqlite-vss коли вийде стабільний Windows package.
# Реалізація: src/vector_store.rs — зберігає Vec<f32>, шукає по cosine.

# === Утиліти ===
anyhow             = "1"
tracing            = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
config             = "0.14"
dirs               = "5"
regex              = "1"
tokio-util         = { version = "0.7", features = ["sync"] }

[[bin]]
name = "omnidesk-mcp"
path = "src/main.rs"
```

### 2.2 Python bridges (subprocess)

```
requirements-bridges.txt:
mph>=1.3          # COMSOL API
pywinauto>=0.6    # Java Access Bridge (COMSOL діалоги)
pywin32>=306      # COM для SolidWorks (fallback якщо Rust COM не вистачає)
```

### 2.3 Зовнішні залежності

| Програма | Версія | Де взяти |
|---------|--------|---------|
| Tesseract OCR | 5.3+ | winget install tesseract-ocr.tesseract |
| tessdata (rus+eng) | - | github.com/tesseract-ocr/tessdata |
| Python | 3.11+ | winget install Python.Python.3.11 |
| Vulkan Runtime | - | з драйвером AMD (автоматично) |
| all-MiniLM-L6-v2 | - | fastembed завантажує автоматично при першому запуску |

---

## 3. Архітектура: 4 рівні стратегій

```
╔══════════════════════════════════════════════════════════════════╗
║  LLM Агент (Claude / GPT-4V / Gemini)                           ║
║  get_annotated_map()  →  click_element(7)  →  sw_open_doc(path) ║
╚══════════════════╦═══════════════════════════════════════════════╝
                   ║ MCP stdio (JSON-RPC 2.0)
╔══════════════════▼═══════════════════════════════════════════════╗
║  omnidesk-mcp  (Rust, rmcp)                                     ║
║  ┌─────────────────────────────────────────────────────────┐    ║
║  │  App Profile Router  ←  profiles/*.json                 │    ║
║  └──────┬────────────┬────────────┬──────────┬────────────┘    ║
║         │            │            │          │                   ║
║  ┌──────▼──┐  ┌──────▼──┐  ┌─────▼───┐  ┌──▼──────────┐      ║
║  │ Level 1 │  │ Level 2 │  │ Level 3 │  │  Level 4    │      ║
║  │ Native  │  │  UIA /  │  │ Visual  │  │  AI Vision  │      ║
║  │   API   │  │   JAB   │  │  Layer  │  │  Fallback   │      ║
║  │COM/mph  │  │Win32/Qt │  │DXGI +   │  │screenshot   │      ║
║  │subproc  │  │Java JAB │  │GPU wgpu │  │→ base64     │      ║
║  └─────────┘  └─────────┘  └─────────┘  └─────────────┘      ║
║                                                                  ║
║  ┌──────────────────────────────────────────────────────────┐   ║
║  │  Vector Memory Layer [v1.1]                              │   ║
║  │  Bug Memory (semantic) ← fastembed ← rusqlite BLOB       │   ║
║  │  Error Patterns (крос-апп узагальнення)                  │   ║
║  │  Knowledge Map (playbook_steps з success_rate)           │   ║
║  └──────────────────────────────────────────────────────────┘   ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 4. Структура проекту

```
omnidesk-mcp/
├── Cargo.toml
├── config.toml
├── goals_vocab.json          # Словник синонімів (UA/EN) для find_playbook
│
├── src/
│   ├── main.rs               # точка входу — ВАЖЛИВО: дивись §15 threading model
│   ├── server.rs             # rmcp ServerHandler + всі MCP handlers
│   │
│   ├── profile/
│   │   ├── mod.rs            # AppProfile, ProfileRouter
│   │   └── schema.rs
│   │
│   ├── capture/
│   │   ├── mod.rs
│   │   ├── dxgi.rs           # DXGI → mpsc channel → GPU thread
│   │   └── print_window.rs
│   │
│   ├── gpu/
│   │   ├── mod.rs
│   │   ├── pipeline.rs       # wgpu init — живе в окремому OS thread (§15)
│   │   ├── preprocess.rs
│   │   ├── motion.rs
│   │   ├── overlay.rs
│   │   └── resize.rs
│   │
│   ├── shaders/
│   │   ├── preprocess.wgsl
│   │   ├── motion_diff.wgsl
│   │   ├── overlay_vert.wgsl
│   │   ├── overlay_frag.wgsl
│   │   └── resize.wgsl
│   │
│   ├── detection/
│   │   ├── mod.rs
│   │   ├── uia.rs
│   │   ├── ocr.rs
│   │   ├── contour.rs
│   │   ├── merger.rs
│   │   └── classifier.rs
│   │
│   ├── registry/
│   │   ├── mod.rs            # ElementRegistry — ГЛОБАЛЬНИЙ AtomicU64 frame_id (§5.8)
│   │   └── som.rs
│   │
│   ├── visual_dom/
│   │   └── mod.rs
│   │
│   ├── controller/
│   │   └── mod.rs
│   │
│   ├── vector_store/         # [v1.1 НОВИЙ]
│   │   ├── mod.rs            # VectorStore: BLOB embeddings + cosine sim
│   │   └── embedder.rs       # fastembed TextEmbedding wrapper
│   │
│   ├── bug_memory/
│   │   └── mod.rs            # + vector search (§12 v1.1)
│   │
│   ├── knowledge_map/
│   │   ├── mod.rs            # + playbook_steps table (§13 v1.1)
│   │   └── goal_normalizer.rs
│   │
│   └── adapters/
│       ├── solidworks.rs
│       ├── comsol.rs
│       └── generic.rs
│
├── bridges/
│   ├── comsol_bridge.py
│   └── jab_bridge.py
│
└── profiles/
    ├── google_ads.json
    ├── solidworks.json
    ├── comsol.json
    └── generic.json
```

---

## 5. Модулі: детальна специфікація

### 5.1 `capture/dxgi.rs` — захват вікна

```rust
pub struct DxgiCapture;

impl DxgiCapture {
    pub async fn capture_window(hwnd: HWND) -> Result<CaptureFrame>;
    pub async fn capture_monitor(index: usize) -> Result<CaptureFrame>;
}

pub struct CaptureFrame {
    pub data: Vec<u8>,    // BGRA, row-major
    pub width:  u32,
    pub height: u32,
    pub timestamp: Instant,
}
```

> #### 🔧 Варіант A — windows-capture callback → mpsc channel (обрано)
> `windows-capture` запускає власний event loop (`Capture::start()` блокує поток назавжди).
> Рішення: виділений системний поток + `std::sync::mpsc::SyncSender`:
> ```rust
> pub fn start_capture_thread(hwnd: HWND) -> Receiver<Arc<CaptureFrame>> {
>     let (tx, rx) = std::sync::mpsc::sync_channel::<Arc<CaptureFrame>>(2);
>     std::thread::spawn(move || {
>         struct Handler(SyncSender<Arc<CaptureFrame>>);
>         impl WindowsCaptureHandler for Handler {
>             type Flags = ();
>             fn on_frame_arrived(&mut self, frame: &mut Frame, _: &mut InternalCaptureControl) {
>                 let bgra = frame.buffer().unwrap().as_raw_buffer().to_vec();
>                 let cf = Arc::new(CaptureFrame {
>                     data: bgra,
>                     width: frame.width(),
>                     height: frame.height(),
>                     timestamp: Instant::now()
>                 });
>                 let _ = self.0.try_send(cf); // drop якщо GPU pipeline повільна
>             }
>             fn on_closed(&mut self) {}
>         }
>         Handler(tx).start(settings).unwrap();
>     });
>     rx
> }
> ```
> `try_send` з буфером=2: якщо GPU не встигає — кадр дропається, сканер не блокується.
>
> #### ⚡ Варіант B — пряме DXGI API (windows crate, без windows-capture)
> ~150 рядків boilerplate, але повний контроль. Обирати якщо windows-capture має баги з GPU.

---

### 5.2 `gpu/pipeline.rs` — ініціалізація wgpu для AMD Radeon

> #### 🚨 [v1.1] КРИТИЧНО: wgpu НЕ є `Send + Sync` між tokio tasks
>
> `wgpu::Device` і `wgpu::Queue` — НЕ `Send`. Якщо запустити GPU init з `tokio::main`:
> ```rust
> // ❌ НЕПРАВИЛЬНО — компілюється але deadlock або UB:
> #[tokio::main]
> async fn main() {
>     let gpu = GpuContext::new().await;  // Device зберігається в tokio task
>     tokio::spawn(async move { gpu.process(frame).await }); // Panic: not Send
> }
> ```
>
> **Правильно:** GPU живе в окремому OS thread, ніколи не перетинає thread boundaries.
> Детальна специфікація — §15 Deterministic Threading Model.
>
> #### 🔧 Варіант A — enumerate + explicit AMD select (обрано)
> ```rust
> pub async fn new(preferred_name: Option<&str>) -> Result<Self> {
>     let instance = wgpu::Instance::new(wgpu::InstanceDescriptor {
>         backends: wgpu::Backends::VULKAN | wgpu::Backends::DX12,
>         ..Default::default()
>     });
>
>     let adapters: Vec<_> = instance.enumerate_adapters(wgpu::Backends::all()).collect();
>
>     let adapter = if let Some(name) = preferred_name {
>         adapters.iter()
>             .find(|a| a.get_info().name.to_lowercase().contains(&name.to_lowercase()))
>             .ok_or_else(|| anyhow!("GPU '{}' not found", name))?
>             .clone()
>     } else {
>         adapters.iter()
>             .find(|a| a.get_info().device_type == wgpu::DeviceType::DiscreteGpu)
>             .or_else(|| adapters.first())
>             .ok_or_else(|| anyhow!("No GPU found"))?
>             .clone()
>     };
>
>     tracing::info!("GPU selected: {} ({:?})", adapter.get_info().name, adapter.get_info().backend);
>     // ...
> }
> ```
> config.toml: `preferred_gpu = "AMD Radeon"`.
>
> #### 🐛 Проблема: `HighPerformance` вибирає Intel iGPU замість AMD
> На системі Intel iGPU + AMD discrete → wgpu може обрати Intel (нижчий TDP).
> **Рішення:** Варіант A (enumerate explicit) + health check warning якщо Integrated вибрано.

---

### 5.3 `gpu/preprocess.rs` — GPU препроцесинг

```wgsl
// shaders/preprocess.wgsl
@group(0) @binding(0) var<storage, read>       input_bgra: array<u32>;
@group(0) @binding(1) var<storage, read_write> output_gray: array<u32>;
@group(0) @binding(2) var<uniform>             dims: vec2<u32>;

@compute @workgroup_size(16, 16)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
    if (id.x >= dims.x || id.y >= dims.y) { return; }
    let idx = id.y * dims.x + id.x;
    let px  = input_bgra[idx];
    let b = f32((px)       & 0xFFu) / 255.0;
    let g = f32((px >> 8)  & 0xFFu) / 255.0;
    let r = f32((px >> 16) & 0xFFu) / 255.0;
    // BT.601 luma
    let luma = 0.299 * r + 0.587 * g + 0.114 * b;
    // Adaptive contrast for Google Ads (#F8F9FA background)
    let stretched = clamp((luma - 0.3) / 0.6, 0.0, 1.0);
    output_gray[idx] = select(255u, 0u, stretched < 0.5);
}
```

---

### 5.4 `gpu/motion.rs` — motion detection для adaptive FPS

```wgsl
// shaders/motion_diff.wgsl
@group(0) @binding(0) var<storage, read>       frame_a: array<u32>;
@group(0) @binding(1) var<storage, read>       frame_b: array<u32>;
@group(0) @binding(2) var<storage, read_write> motion_count: array<atomic<u32>>;
@group(0) @binding(3) var<uniform>             threshold: u32;

@compute @workgroup_size(16, 16)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
    let diff = abs(i32(frame_a[idx]) - i32(frame_b[idx]));
    if (u32(diff) > threshold) {
        atomicAdd(&motion_count[0], 1u);
    }
}
```

---

### 5.5 `detection/ocr.rs` — OCR з Tesseract

```rust
pub struct OcrEngine { api: leptess::LepTess }

impl OcrEngine {
    pub fn new(tessdata_path: &Path, langs: &str) -> Result<Self> {
        let mut api = leptess::LepTess::new(
            Some(tessdata_path.to_str().unwrap()),
            langs,  // "rus+eng"
        )?;
        api.set_variable(leptess::Variable::TesseditPagesegMode, "11")?;
        Ok(Self { api })
    }

    pub fn scan_full(&mut self, gray: &[u8], w: u32, h: u32) -> Vec<RawElement>;
    pub fn scan_region(&mut self, gray_region: &[u8], rw: u32, rh: u32) -> Option<String>;
}
```

> #### 🔧 [v1.1 ОНОВЛЕНО] OCR confidence калібровка: кирилиця дає занижений conf
> Tesseract + `rus+eng`: кирилиця дає conf 55-70, латиниця — 80-95.
> `min_conf=65` → фільтрує валідний кирилічний текст ("Налаштування" → conf=58).
>
> **Варіант A — ratio-based кирилиця detection (обрано v1.1):**
> ```rust
> fn effective_min_conf(text: &str, base_conf: f32, factor: f32) -> f32 {
>     let total = text.chars().count();
>     if total == 0 { return base_conf; }
>
>     let cyrillic_count = text.chars()
>         .filter(|c| ('\u{0400}'..='\u{04FF}').contains(c))
>         .count();
>
>     let cyrillic_ratio = cyrillic_count as f32 / total as f32;
>
>     // Знижуємо поріг лише якщо текст переважно кириличний (> 30%)
>     if cyrillic_ratio > 0.3 {
>         base_conf * factor  // config: min_ocr_conf_cyrillic_factor = 0.8 → 65*0.8 = 52
>     } else {
>         base_conf
>     }
> }
> ```
> Ratio > 0.3: "Налаштування" (100% кирилиця) → поріг 52. "Setting1" (0% кирилиця) → 65.
> "Mix123" (50% кирилиця) → поріг 52. Краще ніж `any()` яке спрацьовує на одну букву.
>
> **Варіант B — OCR calibration при старті:**
> ```rust
> let test_conf = ocr.scan_text_confidence(TEST_CYRILLIC_IMAGE)?;
> let calibrated_min = (min_conf * test_conf / 85.0).max(45.0);
> ```
> Адаптується до конкретного середовища. Додати в Тиждень 3 при першій скарзі.

---

### 5.6 `detection/merger.rs` — злиття фрагментів

```rust
pub struct ElementMerger {
    pub min_text_chars:  usize,
    pub min_box_w:       u32,
    pub min_box_h:       u32,
    pub min_conf:        f32,
    pub merge_y_delta:   u32,
    pub merge_x_gap:     u32,
    pub merge_y_delta_factor: f32,  // адаптивний delta = max(fixed, avg_h * factor)
}
```

> #### 🐛 min_text_chars=3 відрізає кнопки "ОК", "Ні", "Так"
> **Рішення (обрано): whitelist + підвищений conf для коротких:**
> ```rust
> const SHORT_LABEL_WHITELIST: &[&str] = &[
>     "ok", "ок", "no", "ні", "да", "так", "yes", "add", "x", "✓", "go", "on", "off",
> ];
>
> // 2-символьні: пропускаємо тільки якщо conf >= high_conf_threshold (78.0)
> // АБО якщо в whitelist
> let effective_conf = if char_count <= 2 { cfg.high_conf_threshold } else { self.min_conf };
> ```
> config.toml: `min_chars_high_conf = 2`, `high_conf_threshold = 78.0`

> #### 🔧 Адаптивний Y-delta для великих шрифтів (150% DPI)
> ```rust
> let avg_h = elements.iter().map(|e| e.h).sum::<u32>() / elements.len().max(1) as u32;
> let effective_y_delta = self.merge_y_delta.max(
>     (avg_h as f32 * self.merge_y_delta_factor) as u32
> );
> ```
> config.toml: `merge_y_delta_factor = 0.6`

---

### 5.7 `detection/classifier.rs` — класифікація елементів

```rust
pub enum ElementType {
    Button, Input, Label, Dropdown, Checkbox, Link, Icon, Unknown,
}

impl ElementType {
    pub fn color(self) -> [f32; 3] {
        match self {
            Self::Button   => [1.00, 0.27, 0.27],  // червоний
            Self::Input    => [0.27, 1.00, 0.53],  // зелений
            Self::Label    => [0.27, 0.53, 1.00],  // синій
            Self::Dropdown => [1.00, 0.93, 0.27],  // жовтий
            Self::Checkbox => [0.80, 0.27, 1.00],  // фіолетовий
            Self::Link     => [0.27, 1.00, 0.93],  // блакитний
            Self::Icon     => [1.00, 0.65, 0.27],  // помаранчевий
            Self::Unknown  => [0.85, 0.85, 0.85],  // сірий
        }
    }
}
```

---

### 5.8 `registry/mod.rs` — Element Registry з монотонним frame_id

> #### 🚨 [v1.1 ВИПРАВЛЕНО] frame_id collision після bind_to_window нового вікна
>
> **Проблема:** `frame_counter` скидається до 0 при новому bind.
> LLM має `frame_id=15` з попереднього вікна → bind нове → frame_id=2.
> 15 > 2 → registry ПРИЙМАЄ старий ID як валідний → клік у неправильний елемент.
>
> **Рішення — глобальний монотонний AtomicU64 (обрано v1.1):**
> ```rust
> use std::sync::atomic::{AtomicU64, Ordering};
>
> // Глобальний лічильник — НІКОЛИ не скидається
> static GLOBAL_FRAME_COUNTER: AtomicU64 = AtomicU64::new(1);
>
> pub fn next_frame_id() -> u64 {
>     GLOBAL_FRAME_COUNTER.fetch_add(1, Ordering::Relaxed)
> }
>
> impl ElementRegistry {
>     pub fn invalidate_all(&mut self) {
>         self.elements.clear();
>         // Отримуємо НОВЕ значення з глобального лічильника — ніколи не 0
>         self.current_frame = next_frame_id();
>     }
> }
> ```
>
> `click_element(id, frame_id)` перевіряє `frame_id == registry.current_frame`:
> - Після bind нового вікна: current_frame = 8473, старий frame_id=15 → rejected.
> - Між bind'ами: нормальна валідація.
>
> `get_annotated_map()` відповідь включає frame_id для верифікації:
> ```json
> {
>   "frame_id": 8472,
>   "bound_window": "Google Ads - Chrome",
>   "elements": [...]
> }
> ```

```rust
use std::collections::HashMap;
use parking_lot::RwLock;
use std::sync::atomic::{AtomicU64, Ordering};

static GLOBAL_FRAME_COUNTER: AtomicU64 = AtomicU64::new(1);

pub struct ElementRegistry {
    inner: RwLock<RegistryInner>,
}

struct RegistryInner {
    elements:      HashMap<u32, Element>,
    current_frame: u64,
    is_stale:      bool,
}

impl ElementRegistry {
    pub fn update(&self, elements: Vec<Element>) -> u64 {
        let frame_id = GLOBAL_FRAME_COUNTER.fetch_add(1, Ordering::Relaxed);
        let mut inner = self.inner.write();
        inner.elements = elements.into_iter().map(|e| (e.id, e)).collect();
        inner.current_frame = frame_id;
        inner.is_stale = false;
        frame_id
    }

    pub fn invalidate_all(&self) {
        let mut inner = self.inner.write();
        inner.elements.clear();
        inner.current_frame = GLOBAL_FRAME_COUNTER.fetch_add(1, Ordering::Relaxed);
    }

    pub fn click_point(&self, id: u32, caller_frame_id: u64) -> Result<(u32, u32)> {
        let inner = self.inner.read();
        if inner.is_stale {
            anyhow::bail!("Registry stale. Call get_annotated_map() first.");
        }
        if inner.current_frame != caller_frame_id {
            anyhow::bail!(
                "Frame ID mismatch: you have {}, current is {}. UI changed.",
                caller_frame_id, inner.current_frame
            );
        }
        inner.elements.get(&id)
            .map(|el| (el.x + el.w / 2, el.y + el.h / 2))
            .ok_or_else(|| anyhow::anyhow!("Element {} not found.", id))
    }
}
```

---

### 5.9 `registry/som.rs` — SoM рендер (GPU overlay + CPU цифри)

```rust
pub struct SomRenderer {
    overlay: OverlayRenderer,
    resizer:  GpuResizer,
    digits:   DigitBitmaps,    // CPU: масштабовані bitmap цифри
}
```

> #### 🐛 DigitBitmaps не рендерить двозначні числа
> **Рішення (обрано):** рендер по цифрах зліва направо з cursor_x, scale=2 (10×14px).
> ```rust
> impl DigitBitmaps {
>     pub fn draw_id(&self, canvas: &mut Vec<u8>, stride: u32,
>                    x: u32, y: u32, id: u32) {
>         let s = self.scale;  // 2
>         let digits: Vec<u8> = id.to_string().bytes().map(|b| b - b'0').collect();
>         let label_w = digits.len() as u32 * (5 * s + 1) + 2;
>         fill_rect(canvas, stride, x, y, label_w, 7 * s + 4, self.bg_color);
>         let mut cursor_x = x + 1;
>         for &digit in &digits {
>             self.draw_glyph(canvas, stride, cursor_x, y + 2, digit);
>             cursor_x += 5 * s + 1;
>         }
>     }
> }
> ```

> #### 🐛 Дрібні елементи зникають після scale 0.4
> Елемент 10×10px → 4×4px → кольорова крапка, нечитабельна.
> **Рішення:** `min_element_size_px` фільтр — дрібні тільки в JSON metadata, без overlay.
> config.toml: `som.min_element_size_px = 15`. AnnotatedMap: `"hidden_small": 3`.

---

### 5.10 `visual_dom/mod.rs` — background scanner

**ВАЖЛИВО [v1.1]:** Scanner запускається в `tokio::spawn` — але GPU-залежні операції
делегуються через канали в окремий GPU thread. Дивись §15 Threading Model.

```rust
pub struct DomManager {
    dom:          Arc<ArcSwap<VisualDom>>,
    hwnd:         Arc<parking_lot::Mutex<Option<isize>>>,
    first_frame:  Arc<tokio::sync::Notify>,
    dom_updated:  Arc<tokio::sync::Notify>,
    force_scan:   Arc<AtomicBool>,
}
```

> #### 🐛 Перший `get_annotated_map()` до першого кадру сканера
> **Рішення (обрано):** `tokio::sync::Notify` "перший кадр готовий" + timeout 3с.

> #### 🔧 Startup order: scanner стартує тільки після `bind_window`
> **Рішення (обрано):** `scanner_started: AtomicBool` в AppState. Re-bind оновлює тільки HWND.

---

### 5.10b `detection/uia.rs` — Windows UI Automation

```rust
pub struct UiaLayer { auto: UIAutomation }

impl UiaLayer {
    pub fn scan_window(&self, hwnd: HWND, max_depth: u32) -> Vec<RawElement> {
        // GetWindowRect → нормалізація screen → window coords [КРИТИЧНО]
        let mut window_rect = RECT::default();
        unsafe { GetWindowRect(hwnd, &mut window_rect); }
        let win_x = window_rect.left;
        let win_y = window_rect.top;

        let root = match self.auto.element_from_handle(hwnd) {
            Ok(el) => el,
            Err(_) => return vec![],
        };
        let mut results = Vec::new();
        self.walk(&root, 0, max_depth, win_x, win_y, &mut results);
        results
    }

    fn walk(&self, el: &UiElement, depth: u32, max: u32,
            win_x: i32, win_y: i32, out: &mut Vec<RawElement>) {
        if depth > max { return; }
        if let Ok(rect) = el.get_bounding_rectangle() {
            if rect.width > 0 && rect.height > 0 {
                out.push(RawElement {
                    // Конвертація screen → window-relative (КРИТИЧНО для злиття з OCR)
                    x: (rect.x - win_x).max(0) as u32,
                    y: (rect.y - win_y).max(0) as u32,
                    w: rect.width as u32,
                    h: rect.height as u32,
                    text: el.get_name().unwrap_or_default(),
                    conf: 100.0,
                    source: DetectionSource::Uia,
                    uia_control_type: el.get_control_type().ok().map(|t| format!("{:?}", t)),
                });
            }
        }
        // ... walk children
    }
}
```

> #### 🐛 UIA walk зависає на Chrome (10+ рівнів, 2000+ вузлів)
> **Рішення (обрано):** `max_depth` з профілю + `IsEnabled` filter condition.
> Варіант C (WinEvent cache) — оптимізація після профілювання.

> #### 🔧 [КРИТИЧНО] UIA координати screen vs OCR координати window-relative
> UIA `get_bounding_rectangle()` → screen coords. OCR → window-relative.
> **Рішення:** GetWindowRect subtract в UiaLayer::scan_window (реалізовано вище).
> Це НАЙЧАСТІША причина неправильного злиття шарів.

---

### 5.11 `controller/mod.rs` — фонові дії (Win32)

```rust
pub struct Controller;

impl Controller {
    pub async fn click(&self, hwnd_raw: isize, x: u32, y: u32) -> Result<()> {
        let hwnd = HWND(hwnd_raw as _);
        let lparam = LPARAM(make_lparam(x, y));
        unsafe { PostMessageW(hwnd, WM_LBUTTONDOWN, WPARAM(1), lparam)?; }
        tokio::time::sleep(Duration::from_millis(50)).await;  // async, не блокує tokio
        unsafe { PostMessageW(hwnd, WM_LBUTTONUP,   WPARAM(0), lparam)?; }
        Ok(())
    }

    pub fn type_text_sync(&self, hwnd_raw: isize, text: &str) -> Result<()> {
        // sync + spawn_blocking для довгих текстів
        let hwnd = HWND(hwnd_raw as _);
        for ch in text.chars() {
            unsafe { SendMessageW(hwnd, WM_CHAR, WPARAM(ch as usize), LPARAM(0)); }
            std::thread::sleep(Duration::from_millis(10));
        }
        Ok(())
    }

    pub fn scroll(&self, hwnd_raw: isize, clicks: i32, cx: u32, cy: u32) -> Result<()> {
        let hwnd = HWND(hwnd_raw as _);
        unsafe {
            let mut pt = POINT { x: cx as i32, y: cy as i32 };
            ClientToScreen(hwnd, &mut pt);  // ВАЖЛИВО: WM_MOUSEWHEEL вимагає screen coords
            let delta = (clicks * 120) as u32;
            let wp = WPARAM(((delta & 0xFFFF) << 16) as usize);
            let lp = LPARAM(make_lparam(pt.x as u32, pt.y as u32));
            PostMessageW(hwnd, WM_MOUSEWHEEL, wp, lp)?;
        }
        Ok(())
    }
}
```

> #### 🐛 WM_CHAR не працює для Electron/CEF (Chrome-based apps)
> **Варіант A — SendInput з KEYEVENTF_UNICODE (фізична миша — порушує фоновий режим).**
> **Варіант B (обрано для Google Ads) — CDP Input.insertText через WebSocket.**
> Налаштування: `google_ads.json: "input_method": "cdp", "cdp_port": 9222`.

---

## 6. App Profiles

### 6.1 JSON Schema

```json
{
  "app_id": "string",
  "window_title_pattern": "regex",
  "process_name": "chrome.exe",
  "capture_strategy": "dxgi | print_window",
  "uia_max_depth": 4,
  "uia_timeout_ms": 2000,
  "input_method": "post_message | cdp | sendinput",
  "cdp_port": 9222,
  "regions": {
    "region_name": {
      "x_pct": 0.0, "y_pct": 0.0, "w_pct": 1.0, "h_pct": 1.0,
      "detection": "uia | jab | ocr | ai_vision | uia+ocr"
    }
  },
  "api": { "type": "com | python_subprocess | none" }
}
```

> #### 🔧 Регіони в % — DPI-aware правило
> ЗАВЖДИ `x_pct`/`y_pct` (0.0..1.0), ніколи абсолютні пікселі.
> Абсолютні пікселі ламаються на 150% DPI (logical 1920 ≠ physical 2880).

### 6.2-6.4 Профілі (google_ads, solidworks, comsol)

Без змін відносно v1.0 — дивись `profiles/*.json`.

---

## 7. MCP API — повний список інструментів

### 7.1 Підключення

```
bind_to_window(title: str, timeout_secs?: u32) → { status, hwnd, app_id }
list_windows() → [{ hwnd, title, process_name }]
bind_to_window_hwnd(hwnd: u64) → { status }
```

### 7.2 Visual Layer (SoM)

```
get_annotated_map(scale?, max_elements?, types?, region?, wait_ready?) → {
  image: "data:image/png;base64,...",
  frame_id: u64,
  element_count: usize,
  hidden_small: usize,
  elements: [{id, type, text}],
  color_legend: {...}
}

get_ui_tree() → { frame_id: u64, elements: [{id, type, text, x, y, w, h}] }
```

### 7.3 Взаємодія

```
click_element(id: u32, frame_id: u64) → { status, coordinates, warnings }
type_in_element(id: u32, frame_id: u64, text: str) → { status }
search_and_click(query: str) → { status, matched_text, coordinates }
window_click(x: u32, y: u32) → { status }
window_type(text: str) → { status }
window_scroll(clicks: i32, x?: u32, y?: u32) → { status }
press_key(key: str) → { status }
wait_for_element(query: str, timeout_ms?: u32, min_score?: u32) → { found, id?, coordinates? }
wait_for_disappear(query: str, timeout_ms?: u32) → { disappeared: bool }
```

### 7.4-7.6 AI Vision + SolidWorks + COMSOL

Без змін відносно v1.0.

---

## 8. config.toml

```toml
[tesseract]
exe_path  = "C:\\Program Files\\Tesseract-OCR\\tesseract.exe"
tessdata  = "C:\\Program Files\\Tesseract-OCR\\tessdata"
languages = "rus+eng"

[ocr]
backend                      = "leptess"   # "leptess" | "subprocess"
min_ocr_conf                 = 65.0
min_ocr_conf_cyrillic_factor = 0.8         # [v1.1] ratio-based, > 30% кирилиці
min_chars_high_conf          = 2           # для 2-симвільних ("ОК") підвищений поріг
high_conf_threshold          = 78.0

[gpu]
preferred_backend = "vulkan"   # "vulkan" | "dx12" | "auto"
power_preference  = "high"
preferred_gpu     = "AMD Radeon"

[scanner]
idle_fps              = 1.0
active_fps            = 10.0
motion_threshold_pct  = 0.5

[merger]
min_text_chars       = 3
min_box_w            = 20
min_box_h            = 10
min_ocr_conf         = 65.0
merge_y_delta        = 8
merge_x_gap          = 25
merge_y_delta_factor = 0.6    # адаптивний Y-delta

[som]
default_scale        = 0.4
default_max_elements = 80
border_width_px      = 3
fill_alpha           = 0.28
min_element_size_px  = 15
show_ids             = true
digit_scale          = 2

[bind]
default_timeout_secs = 5

[uia]
max_depth   = 4
timeout_ms  = 2000

# [v1.1] Векторна пам'ять
[vector_memory]
enabled              = true
model_name           = "all-MiniLM-L6-v2"   # fastembed auto-download
embedding_dim        = 384
similarity_threshold = 0.82                  # cosine > 0.82 = схожа помилка
max_results          = 20                    # топ-N при semantic search
# fastembed кешує модель в %APPDATA%\omnidesk-mcp\models\ (автоматично)

[python]
executable = "python"

[profiles_dir]
path = "profiles"

[data_dir]
path = "data"   # bugs.db, knowledge.db, goals_vocab.json
```

---

## 9. Health Check при старті

```
[omnidesk-mcp] Starting health check...
  ✓ GPU: AMD Radeon RX 6600 (Vulkan) — GPU thread initialized
  ✓ Tesseract 5.3.3: rus+eng loaded
  ✓ Python 3.11.9: mph=1.3.0, pywinauto=0.6.8
  ✓ Profiles loaded: google_ads, solidworks, comsol, autocad, generic
  ✓ Windows UI Automation: available
  ✓ DXGI capture: Windows 10 Build 17134 ✓
  ✓ Vector embeddings: all-MiniLM-L6-v2 ready (384-dim, ~2ms/query)
  ✓ Bug Memory: bugs.db (0 entries)
  ✓ Knowledge Map: knowledge.db (0 nodes)

[omnidesk-mcp] Ready on stdio.
```

> #### 🔧 main.rs — правильний порядок ініціалізації
> Дивись §15 Threading Model для правильного порядку. Ключовий момент:
> GPU ініціалізується в окремому OS thread ДО tokio runtime.

---

## 10. Порядок розробки (оновлено v1.1)

### Тиждень 1 — Фундамент (без GPU)

| # | Модуль | Дні | Ключове |
|---|--------|-----|---------|
| 1 | `Cargo.toml` + `config.toml` | 0.5 | fastembed включено з початку |
| 2 | `capture/dxgi.rs` | 1 | windows-capture mpsc channel |
| 3 | `controller/mod.rs` | 1 | async click + spawn_blocking type |
| 4 | `detection/ocr.rs` | 1 | leptess або subprocess |
| 5 | `detection/merger.rs` | 1.5 | whitelist + adaptive Y-delta |
| 6 | `registry/mod.rs` | 1 | **AtomicU64 глобальний frame_id** |
| 7 | `vector_store/embedder.rs` | 0.5 | fastembed init + test embedding |
| 8 | `bug_memory/mod.rs` | 1.5 | SQLite + BLOB embeddings + cosine sim |
| 9 | `server.rs` (заглушки) | 0.5 | rmcp trait |
| 10 | `main.rs` | 0.5 | init order + CancellationToken |

**Результат:** `get_ui_tree`, `search_and_click`, `report_bug` + `query_bugs_semantic` без GPU.

### Тиждень 2 — GPU Pipeline + Threading

| # | Модуль | Дні | Ключове |
|---|--------|-----|---------|
| 11 | **§15 threading model** | 1 | GPU OS thread + ProcessedFrame channel |
| 12 | `gpu/pipeline.rs` | 1 | AMD explicit select |
| 13 | `gpu/preprocess.rs` | 1 | BGRA→gray WGSL + ratio cyrillic OCR |
| 14 | `gpu/motion.rs` | 1 | frame diff + force_scan flag |
| 15 | `visual_dom/mod.rs` | 2 | scanner + Notify first_frame |

**Результат:** фоновий скан, GPU preprocessing, правильна threading модель.

### Тиждень 3 — SoM карта

| # | Модуль | Дні |
|---|--------|-----|
| 16 | `gpu/overlay.rs` | 2 |
| 17 | `gpu/resize.rs` | 1 |
| 18 | `registry/som.rs` | 1.5 |
| 19 | `server.rs` `get_annotated_map` | 1 |

**Результат:** `get_annotated_map()` — PNG з числами, hidden_small лічильник.

### Тиждень 4 — App Profiles + UIA + Native API

| # | Модуль | Дні |
|---|--------|-----|
| 20 | `profile/` | 1 |
| 21 | `detection/uia.rs` | 2 |
| 22 | `adapters/solidworks.rs` | 1.5 |
| 23 | `bridges/comsol_bridge.py` | 1 |
| 24 | `bind_to_window` | 0.5 |

### Тиждень 5 — Knowledge Map + Error Patterns

| # | Задача | Дні |
|---|--------|-----|
| 25 | `knowledge_map/mod.rs` + `playbook_steps` table | 2 |
| 26 | `find_playbook` + goal normalizer | 1 |
| 27 | `get_context_cascade` | 0.5 |
| 28 | **§16 Error Patterns** — `record_error_pattern` | 1 |
| 29 | `wait_for_element` + `wait_for_disappear` | 0.5 |
| 30 | JAB bridge + `screenshot_region` | 1.5 |

### Тиждень 6 — Тести на реальних застосунках

| # | Задача | Дні |
|---|--------|-----|
| 31 | Google Ads: повний workflow (bid change, negative kw) | 2 |
| 32 | SolidWorks: open → dimension → export | 1.5 |
| 33 | Vector memory evaluation: 50 bugs → semantic retrieval accuracy | 1 |
| 34 | Профілювання: latency budget, token savings measurement | 0.5 |

**Загальний час:** ~6 тижнів MVP. Після тижня 1 — корисно для Google Ads.

---

## 11. Відомі обмеження

| Обмеження | Причина | Обхід |
|-----------|---------|-------|
| SolidWorks 3D вьюпорт | OpenGL geometry | `screenshot_region` → AI Vision |
| COMSOL Java діалоги | Java Swing ≠ UIA | `jab_bridge.py` |
| Chrome HW Acceleration | GPU rendering | DXGI вирішує |
| Плашки що зсувають UI | Динамічний layout | frame_id + mark_stale |
| OCR фрагментація | Tesseract | merger.rs |
| WM_MOUSEWHEEL screen coords | Win32 специфіка | ClientToScreen |
| sqlite-vss нестабільний Windows | C++ build issues | BLOB + Rust cosine sim |

---

## 12. Bug Memory System v1.1 — Векторна семантична пам'ять

### 12.1 Концепція

LLM записує баги з прив'язкою до **ієрархічного шляху** і **векторного embedding** опису. При наступному виконанні — система знаходить схожі помилки **семантично**, не тільки лексично.

```
["google_ads", "Кампанії", "btn:Редагувати"] + "плашка зсуває елементи"
→ embedding[384-dim]
→ при будь-якому описі типу "після кліку елементи зсунулись" → cosine > 0.82 → match
```

### 12.2 Структури даних

```rust
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
pub enum BugSeverity { Ignore, Warn, Block }

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BugEntry {
    pub id:           String,
    pub path:         Vec<String>,
    pub path_search:  String,
    pub action:       String,
    pub description:  String,
    pub severity:     BugSeverity,
    pub resolution:   Option<String>,
    pub hit_count:    u32,
    pub first_seen:   DateTime<Utc>,
    pub last_seen:    DateTime<Utc>,
    pub resolved:     bool,
    // [v1.1] Векторний embedding для semantic search
    pub embedding:    Option<Vec<f32>>,   // 384-dim all-MiniLM-L6-v2
}
```

### 12.3 Зберігання: SQLite + BLOB embeddings

```sql
CREATE TABLE IF NOT EXISTS bug_entries (
    id           TEXT PRIMARY KEY,
    path_json    TEXT NOT NULL,
    path_search  TEXT NOT NULL,
    action       TEXT NOT NULL,
    description  TEXT NOT NULL,
    severity     TEXT NOT NULL DEFAULT 'warn',
    resolution   TEXT,
    hit_count    INTEGER DEFAULT 1,
    first_seen   TEXT NOT NULL,
    last_seen    TEXT NOT NULL,
    resolved     INTEGER DEFAULT 0,
    -- [v1.1] BLOB: little-endian f32 array (384 floats = 1536 bytes)
    embedding    BLOB
);

-- FTS5 для keyword fallback (кирилиця, опечатки)
CREATE VIRTUAL TABLE IF NOT EXISTS bugs_fts USING fts5(
    path_search, description, action,
    content = bug_entries, content_rowid = rowid
);

-- [v1.1] Error Patterns — узагальнення між застосунками
CREATE TABLE IF NOT EXISTS error_patterns (
    id             TEXT PRIMARY KEY,
    pattern_text   TEXT NOT NULL,
    embedding      BLOB,              -- той самий 384-dim простір
    occurrences    INTEGER DEFAULT 1,
    apps_json      TEXT,              -- ["google_ads", "solidworks"]
    fix_playbook   TEXT,
    created_at     TEXT NOT NULL,
    last_seen      TEXT NOT NULL
);
```

### 12.4 VectorStore — cosine similarity в Rust

```rust
// src/vector_store/mod.rs

pub struct VectorStore {
    embedder: Arc<Embedder>,
    conn:     Arc<parking_lot::Mutex<rusqlite::Connection>>,
}

impl VectorStore {
    /// Генерувати embedding для тексту
    pub fn embed(&self, text: &str) -> Result<Vec<f32>> {
        self.embedder.embed_one(text)
    }

    /// Cosine similarity між двома векторами
    pub fn cosine_sim(a: &[f32], b: &[f32]) -> f32 {
        let dot: f32 = a.iter().zip(b).map(|(x, y)| x * y).sum();
        let norm_a: f32 = a.iter().map(|x| x * x).sum::<f32>().sqrt();
        let norm_b: f32 = b.iter().map(|x| x * x).sum::<f32>().sqrt();
        if norm_a == 0.0 || norm_b == 0.0 { return 0.0; }
        dot / (norm_a * norm_b)
    }

    /// Semantic search: знайти top-K схожих по embedding
    /// Brute-force на ~1000 записах: < 1мс (384-dim × 1000 = 384K float ops)
    pub fn search_similar(
        &self,
        query_emb: &[f32],
        table: &str,          // "bug_entries" | "error_patterns"
        top_k: usize,
        min_sim: f32,
    ) -> Result<Vec<(String, f32)>> {  // (id, cosine_similarity)
        let conn = self.conn.lock();
        let mut stmt = conn.prepare(
            &format!("SELECT id, embedding FROM {} WHERE embedding IS NOT NULL AND resolved = 0", table)
        )?;

        let mut results: Vec<(String, f32)> = stmt.query_map([], |row| {
            let id: String   = row.get(0)?;
            let blob: Vec<u8> = row.get(1)?;
            Ok((id, blob))
        })?
        .filter_map(|r| r.ok())
        .filter_map(|(id, blob)| {
            let stored = bytes_to_f32_vec(&blob);
            let sim = Self::cosine_sim(query_emb, &stored);
            if sim >= min_sim { Some((id, sim)) } else { None }
        })
        .collect();

        results.sort_by(|a, b| b.1.partial_cmp(&a.1).unwrap());
        results.truncate(top_k);
        Ok(results)
    }
}

fn bytes_to_f32_vec(bytes: &[u8]) -> Vec<f32> {
    bytes.chunks_exact(4)
        .map(|c| f32::from_le_bytes([c[0], c[1], c[2], c[3]]))
        .collect()
}

fn f32_vec_to_bytes(v: &[f32]) -> Vec<u8> {
    v.iter().flat_map(|f| f.to_le_bytes()).collect()
}
```

### 12.5 Embedder — fastembed wrapper

```rust
// src/vector_store/embedder.rs

use fastembed::{TextEmbedding, InitOptions, EmbeddingModel};

pub struct Embedder {
    model: TextEmbedding,
}

impl Embedder {
    pub fn new() -> Result<Self> {
        // all-MiniLM-L6-v2: 22MB, завантажується в %APPDATA%\omnidesk-mcp\models\
        // Перший запуск: ~3с (download). Наступні: ~200мс (load from cache).
        let model = TextEmbedding::try_new(
            InitOptions::new(EmbeddingModel::AllMiniLML6V2)
        )?;
        Ok(Self { model })
    }

    pub fn embed_one(&self, text: &str) -> Result<Vec<f32>> {
        let mut results = self.model.embed(vec![text], None)?;
        Ok(results.remove(0))
    }

    pub fn embed_batch(&self, texts: &[&str]) -> Result<Vec<Vec<f32>>> {
        self.model.embed(texts.to_vec(), None)
    }
}
```

### 12.6 BugMemory — hybrid query (semantic + path + FTS)

```rust
impl BugMemory {
    /// Hybrid пошук: semantic vector + path prefix + FTS5 fallback
    pub async fn query_hybrid(
        &self,
        path: &[String],
        action: Option<&str>,
        context: &str,         // поточний контекст для semantic search
    ) -> Vec<BugEntry> {
        let conn = Arc::clone(&self.conn);
        let store = Arc::clone(&self.vector_store);
        let path = path.to_vec();
        let action = action.map(String::from);
        let context = context.to_string();

        tokio::task::spawn_blocking(move || {
            // 1. Exact path match
            let exact = query_exact_sync(&conn, &path, action.as_deref());

            // 2. Semantic: embed context → cosine search
            let sem_ids = if let Ok(emb) = store.embed(&context) {
                store.search_similar(&emb, "bug_entries",
                    20, 0.82).unwrap_or_default()
            } else {
                vec![]
            };

            // 3. Path-filter semantic results: тільки цей або батьківський шлях
            let path_prefix = path.join("/");
            let sem_entries: Vec<BugEntry> = sem_ids.iter()
                .filter_map(|(id, _)| fetch_bug_by_id(&conn, id))
                .filter(|b| {
                    let bp = b.path.join("/");
                    bp.starts_with(&path_prefix) || path_prefix.starts_with(&bp)
                })
                .collect();

            // 4. FTS5 fallback для тих що не знайшли семантично
            let fts = if exact.is_empty() && sem_entries.is_empty() {
                query_fts_sync(&conn, &normalize_path(&path), action.as_deref())
            } else { vec![] };

            let mut all = [exact, sem_entries, fts].concat();
            all.dedup_by_key(|b| b.id.clone());
            all.retain(|b| !b.resolved);
            all.sort_by(|a, b| b.hit_count.cmp(&a.hit_count));
            all
        }).await.unwrap_or_default()
    }

    /// Записати баг з автогенерованим embedding
    pub async fn record(&self, entry: BugEntry) -> Result<String> {
        let store = Arc::clone(&self.vector_store);
        let conn  = Arc::clone(&self.conn);
        let desc  = entry.description.clone();

        tokio::task::spawn_blocking(move || {
            // Генеруємо embedding для опису + path контексту
            let embed_text = format!("{}: {}", entry.path.join(" > "), desc);
            let embedding = store.embed(&embed_text).ok();
            let emb_blob  = embedding.as_ref().map(|v| f32_vec_to_bytes(v));

            upsert_bug_sync(&conn, &entry, emb_blob.as_deref())
        }).await?
    }
}
```

### 12.7 MCP інструменти Bug Memory

```
report_bug(path, action, description, severity?, resolution?) → { bug_id }
  [v1.1] Автоматично генерує vector embedding при збереженні.

query_bugs(path, action?, context?) → [BugEntry + cosine_score]
  [v1.1] context параметр активує semantic search.
  Без context — тільки exact + FTS (як v1.0).

mark_bug_resolved(bug_id, resolution?) → { status }
list_bugs(app_profile?, severity?, resolved?) → [BugEntry]
get_bug_summary() → { total, unresolved, top_locations }
```

---

## 13. UI Knowledge Map v1.1 — playbook_steps з success_rate

### 13.1-13.4 (без змін відносно v1.0)

Структури PathNode, ActionPlaybook, MCP tools — дивись v1.0 §13.1-13.4.

### 13.5 [v1.1 ОНОВЛЕНО] Окрема таблиця playbook_steps з success_rate

> #### 🔧 [v1.1] Замість `commands_json TEXT` в playbooks — окрема таблиця
>
> **Проблема v1.0:** `commands_json` як TEXT → не можна оновити один крок без
> десеріалізації всього JSON → re-serialize → overwrite.
> Не можна відстежувати success_rate окремого кроку.
>
> **Рішення v1.1 — таблиця `playbook_steps`:**

```sql
CREATE TABLE IF NOT EXISTS playbooks (
    id              TEXT PRIMARY KEY,
    node_id         TEXT REFERENCES path_nodes(id),
    goal            TEXT NOT NULL,
    expected_result TEXT NOT NULL,
    success_count   INTEGER DEFAULT 0,
    fail_count      INTEGER DEFAULT 0,
    last_used       TEXT,
    -- success_rate обчислюється: success_count / (success_count + fail_count + 1)
    active          INTEGER DEFAULT 1
);

-- Окрема таблиця для кроків плейбуку
CREATE TABLE IF NOT EXISTS playbook_steps (
    id           TEXT PRIMARY KEY,
    playbook_id  TEXT REFERENCES playbooks(id) ON DELETE CASCADE,
    step_idx     INTEGER NOT NULL,
    tool         TEXT NOT NULL,      -- "click_element" | "type_in_element" | ...
    params_json  TEXT NOT NULL,      -- {"query": "btn:Зберегти"}
    wait_ms      INTEGER,
    verify       TEXT,               -- що перевірити після кроку
    success_rate REAL DEFAULT 1.0,   -- 0.0..1.0
    fail_count   INTEGER DEFAULT 0,
    PRIMARY KEY (playbook_id, step_idx)
);
```

```rust
impl KnowledgeMap {
    /// Оновити success_rate конкретного кроку після виконання
    pub fn record_step_result(
        &self,
        playbook_id: &str,
        step_idx: u32,
        success: bool,
    ) -> Result<()> {
        let conn = self.conn.lock();
        if success {
            conn.execute("
                UPDATE playbook_steps
                SET success_rate = (success_rate * (fail_count + success_rate) + 1.0)
                    / (fail_count + success_rate + 1.0)
                WHERE playbook_id = ?1 AND step_idx = ?2
            ", params![playbook_id, step_idx])?;
        } else {
            conn.execute("
                UPDATE playbook_steps
                SET fail_count   = fail_count + 1,
                    success_rate = success_rate * fail_count / (fail_count + 1)
                WHERE playbook_id = ?1 AND step_idx = ?2
            ", params![playbook_id, step_idx])?;
        }
        Ok(())
    }

    /// Знайти "ненадійні" кроки — кандидати на оновлення
    pub fn get_stale_steps(&self, playbook_id: &str) -> Vec<(u32, f32)> {
        // success_rate < 0.7 → крок failing > 30% випадків
        // При Execute Mode: якщо такий крок є → перейти в Explore для переписування
    }
}
```

**Логіка самонавчання:** якщо крок failing > 30% → `active = 0` → Execute Mode
автоматично перемикається в Explore для цього підмаршруту → переписує плейбук.

### 13.6 (без змін) Каскадне розкриття + batch query

Дивись v1.0 §13.6. Рекомендація v1.1: Варіант B (in-memory HashMap cache) для production.

---

## 14. [НОВИЙ §14] Vector Memory Architecture

### 14.1 Загальна схема

```
Текстовий контекст (опис помилки, дія, шлях)
    ↓
fastembed::TextEmbedding (all-MiniLM-L6-v2, ONNX, offline)
    ↓
Vec<f32> [384 dim]  ←→  rusqlite BLOB (1536 bytes/embedding)
    ↓
VectorStore::search_similar (brute-force cosine, < 1мс для 1000 записів)
    ↓
Top-K results → path filter → merge with exact/FTS results
```

### 14.2 Чому all-MiniLM-L6-v2

| Параметр | Значення |
|----------|---------|
| Розмір моделі | 22MB ONNX |
| Час inference | ~2мс/запит (CPU) |
| Embedding dim | 384 |
| Мови | EN/UA/RU (мультилінгвальна) |
| Якість | MTEB score 56.9 (достатньо для UI контексту) |
| Offline | ✓ fastembed кешує модель |
| Ліцензія | Apache 2.0 |

Для задачі "знайти схожі помилки в UI автоматизації" — якість достатня.
Кирилиця підтримується — моделі типу multilingual-e5-small дають кращий UA результат
але 90MB проти 22MB. Міграція можлива через `config.toml: model_name`.

### 14.3 Коли косинусна схожість > 0.82

```
"Плашка зсуває елементи після кліку"        ← zbережено
"після натискання елементи зсунулись вниз"   → sim = 0.89 ✓
"кнопка переміщує layout"                    → sim = 0.84 ✓
"елемент не знайдено в реєстрі"              → sim = 0.31 ✗

"Submit button не відповідає"                ← збережено
"кнопка Submit не реагує"                    → sim = 0.91 ✓
"button doesn't respond"                     → sim = 0.87 ✓ (EN↔UA!)
"timeout при кліку"                          → sim = 0.71 ✗
```

Threshold 0.82 виключає хибні спрацювання, але знаходить семантично ідентичні описи
навіть при різних формулюваннях або різних мовах.

### 14.4 Масштабування

| Кількість записів | Search latency | Пам'ять (embeddings) |
|------------------|----------------|----------------------|
| 100              | ~0.1мс         | ~150KB               |
| 1 000            | ~1мс           | ~1.5MB               |
| 10 000           | ~10мс          | ~15MB                |
| 100 000          | ~100мс         | ~150MB               |

При > 10 000 записів → мігрувати на sqlite-vss (HNSW index, O(log N) замість O(N)).
Для типового використання (кілька застосунків, місяці роботи) → максимум ~5000 записів.
Brute-force достатній.

### 14.5 План міграції на sqlite-vss

Коли вийде стабільний Windows build sqlite-vss:
```sql
-- Додати virtual table
CREATE VIRTUAL TABLE bug_vss USING vss0(embedding(384));

-- Migrate: INSERT INTO bug_vss SELECT rowid, embedding FROM bug_entries;

-- Оновити VectorStore::search_similar:
-- замість Rust brute-force → SQL ANN query
SELECT b.id, vss_distance_l2(v.embedding, ?) as dist
FROM bug_vss v JOIN bug_entries b ON v.rowid = b.rowid
WHERE vss_search(v.embedding, vss_search_params(?, 20))
ORDER BY dist;
```

---

## 15. [НОВИЙ §15] Deterministic Threading Model

### 15.1 Проблема: wgpu не є Send між tokio tasks

`wgpu::Device`, `wgpu::Queue`, `wgpu::Buffer` — не є `Send + Sync`.
Tokio multi-thread runtime переміщує tasks між threads.
Якщо GPU context живе в tokio task → компілятор дозволяє, але UB при runtime.

```rust
// ❌ НЕ КОМПІЛЮЄТЬСЯ (або UB якщо обійти):
#[tokio::main]
async fn main() {
    let gpu = GpuContext::new().await;       // не Send
    tokio::spawn(async move { use_gpu(gpu) }); // помилка: gpu не Send
}
```

### 15.2 Правильна архітектура: два треди

```
┌─────────────────────────────────────────────────────┐
│ OS Thread 1: GPU Thread                              │
│                                                      │
│  pollster::block_on(GpuContext::new())               │
│  loop {                                              │
│    recv CaptureFrame from DXGI thread                │
│    gpu.preprocess(frame) → gray                      │
│    gpu.motion_detect(gray) → has_motion              │
│    if has_motion:                                    │
│      gpu.overlay(frame, elements) → annotated_bgra   │
│      gpu.resize(annotated_bgra) → scaled             │
│    send ProcessedFrame to Rx channel                 │
│  }                                                   │
└─────────────────────────────────────────────────────┘
         ↑ Rx channel (ProcessedFrame)
┌─────────────────────────────────────────────────────┐
│ OS Thread 2: tokio multi-thread runtime              │
│                                                      │
│  DomManager::start_scanner (tokio::spawn)            │
│    recv ProcessedFrame from GPU thread               │
│    spawn_blocking(OCR + UIA)                         │
│    arc_swap VisualDom                                │
│    notify dom_updated                                │
│                                                      │
│  rmcp MCP server (stdio JSON-RPC)                    │
│    handle get_annotated_map                          │
│    handle click_element                              │
│    ...                                               │
└─────────────────────────────────────────────────────┘
```

### 15.3 Реалізація main.rs

```rust
// src/main.rs

use std::sync::mpsc;

pub struct ProcessedFrame {
    pub annotated_bgra: Vec<u8>,
    pub width:          u32,
    pub height:         u32,
    pub gray:           Vec<u8>,      // для OCR
    pub has_motion:     bool,
    pub frame_id_hint:  u64,
}

fn main() -> anyhow::Result<()> {
    // 1. Логування — першим
    init_tracing();

    // 2. Config
    let config = Arc::new(Config::load("config.toml")?);

    // 3. GPU Thread — окремий OS thread, назавжди
    // ProcessedFrame channel: буфер 2 (drop старі якщо MCP server повільний)
    let (proc_tx, proc_rx) = mpsc::sync_channel::<ProcessedFrame>(2);
    // CaptureFrame channel: DXGI → GPU
    let (cap_tx, cap_rx) = mpsc::sync_channel::<Arc<CaptureFrame>>(2);

    let config_gpu = Arc::clone(&config);
    let gpu_thread = std::thread::Builder::new()
        .name("omnidesk-gpu".to_string())
        .spawn(move || {
            // GpuContext живе ТІЛЬКИ тут — ніколи не виходить за межі цього thread
            let gpu = pollster::block_on(GpuContext::new(
                config_gpu.gpu.preferred_gpu.as_deref()
            )).expect("GPU init failed");

            let preprocessor     = Preprocessor::new(&gpu);
            let motion_detector  = MotionDetector::new(&gpu);
            let overlay_renderer = OverlayRenderer::new(&gpu);
            let resizer          = GpuResizer::new(&gpu);

            let mut prev_gray: Option<Vec<u8>> = None;

            // Shared elements для overlay (оновлюються з tokio side через Mutex)
            // GPU thread читає для рендерингу
            loop {
                // Чекаємо кадр від DXGI thread
                let frame = match cap_rx.recv() {
                    Ok(f) => f,
                    Err(_) => break,  // DXGI thread завершився
                };

                let gray = pollster::block_on(preprocessor.run(&gpu, &frame));

                let has_motion = prev_gray.as_ref()
                    .map(|p| pollster::block_on(
                        motion_detector.has_motion(&gpu, &gray, p, frame.width, frame.height)
                    ))
                    .unwrap_or(true);

                prev_gray = Some(gray.clone());

                let annotated = if has_motion {
                    // overlay і resize — GPU side
                    pollster::block_on(overlay_renderer.render_placeholder(
                        &gpu, &frame.data, frame.width, frame.height
                    ))
                } else {
                    frame.data.clone()
                };

                let _ = proc_tx.try_send(ProcessedFrame {
                    annotated_bgra: annotated,
                    width: frame.width,
                    height: frame.height,
                    gray,
                    has_motion,
                    frame_id_hint: 0, // заповнюється в DomManager
                });
            }
        })?;

    // 4. tokio runtime — після GPU thread
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()?;

    rt.block_on(async move {
        // 5. Ресурси
        let ocr     = Arc::new(tokio::sync::Mutex::new(
            OcrEngine::new(&config.tesseract.tessdata_path(), &config.tesseract.languages)?
        ));
        let embedder = Arc::new(Embedder::new()?);
        let vstore   = Arc::new(VectorStore::new(Arc::clone(&embedder)));
        let bug_mem  = Arc::new(BugMemory::new(
            &config.data_dir.join("bugs.db"),
            Arc::clone(&vstore)
        )?);
        let km       = Arc::new(KnowledgeMap::new(&config.data_dir.join("knowledge.db"))?);
        let profiles = ProfileRouter::load(&config.profiles_dir)?;
        let ctrl     = Arc::new(Controller);
        let dom_mgr  = Arc::new(DomManager::new(proc_rx));  // читає ProcessedFrame

        // 6. DXGI thread — третій OS thread
        // (запускається при bind_to_window, не тут)

        // 7. AppState
        let state = Arc::new(AppState {
            ocr, vector_store: vstore, bug_memory: bug_mem,
            knowledge_map: km, profiles, dom_manager: dom_mgr,
            controller: ctrl, cap_tx_holder: Arc::new(parking_lot::Mutex::new(None)),
            scanner_started: AtomicBool::new(false),
            config: Arc::clone(&config),
        });

        // 8. Graceful shutdown
        let shutdown = CancellationToken::new();
        let sd_clone = shutdown.clone();
        tokio::spawn(async move {
            tokio::signal::ctrl_c().await.ok();
            tracing::info!("Shutdown signal");
            sd_clone.cancel();
        });

        // 9. MCP server — займає event loop
        let server = OmniDeskServer { state };
        server.serve(stdio()).await?;

        Ok::<(), anyhow::Error>(())
    })?;

    // GPU thread завершиться коли cap_tx dropped
    gpu_thread.join().ok();
    Ok(())
}
```

### 15.4 Повідомлення між тредами

```
┌─────────────────────────────────────────────────────────────────┐
│ DXGI Thread                                                     │
│  windows-capture callback → Arc<CaptureFrame> → cap_tx.try_send│
└───────────────────────────────┬─────────────────────────────────┘
                                │ sync_channel<CaptureFrame>(2)
┌───────────────────────────────▼─────────────────────────────────┐
│ GPU Thread                                                      │
│  preprocess → motion → (overlay → resize) → ProcessedFrame     │
│  → proc_tx.try_send                                             │
└───────────────────────────────┬─────────────────────────────────┘
                                │ sync_channel<ProcessedFrame>(2)
┌───────────────────────────────▼─────────────────────────────────┐
│ tokio Runtime (Thread Pool)                                     │
│  DomManager::recv_loop → spawn_blocking(OCR + UIA)              │
│  → ArcSwap<VisualDom> → Notify dom_updated                      │
│  MCP handlers читають VisualDom через ArcSwap                   │
└─────────────────────────────────────────────────────────────────┘
```

**Ключові правила:**
1. GpuContext ніколи не виходить за межі GPU Thread
2. Всі канали — `sync_channel` з `try_send` (drop замість блокування)
3. Shared state між tokio tasks — тільки через `ArcSwap`, `Arc<Mutex>`, `AtomicU64`
4. HWND передається як `isize` (Copy + Send), конвертація в HWND тільки при використанні

---

## 16. [НОВИЙ §16] Error Pattern Generalization — навчання між застосунками

### 16.1 Концепція

Деякі помилки — не специфічні для одного застосунку, а є загальними патернами UI автоматизації:

```
Google Ads: "Dropdown закривається до того як item вибраний"
SolidWorks: "Dropdown list closes before selection completes"
COMSOL:     "Список матеріалів закрився до вибору"

→ Семантично ідентичні (cosine > 0.88)
→ Одне рішення: "open dropdown → pause 200ms → click item" (не click dropdown AND item)
```

### 16.2 Структура

```rust
pub struct ErrorPattern {
    pub id:           String,
    pub pattern_text: String,      // людський опис типового патерну
    pub embedding:    Vec<f32>,    // для semantic matching
    pub occurrences:  u32,
    pub apps:         Vec<String>, // в яких застосунках зустрічали
    pub fix_playbook: Option<String>,  // JSON PlaybookCommand sequence
    pub created_at:   DateTime<Utc>,
    pub last_seen:    DateTime<Utc>,
}
```

### 16.3 Auto-clustering нових помилок

При кожному `report_bug`:

```rust
pub async fn maybe_create_pattern(
    &self,
    new_bug: &BugEntry,
    new_emb: &[f32],
) -> Option<String> {
    // 1. Шукаємо схожі bugs з ІНШИХ застосунків (path[0] != new_bug.path[0])
    let similar = self.vstore.search_similar(new_emb, "bug_entries", 10, 0.88)?;

    let cross_app: Vec<_> = similar.iter()
        .filter(|(id, _)| {
            let bug = fetch_bug_by_id(&self.conn, id)?;
            bug.path.first() != new_bug.path.first()  // різний app
        })
        .collect();

    if cross_app.len() >= 2 {
        // Є 2+ схожих помилок в інших застосунках → це загальний патерн
        let pattern_id = self.create_pattern(new_bug, &cross_app).ok()?;
        Some(pattern_id)
    } else {
        None
    }
}
```

### 16.4 MCP інструменти Error Patterns

```
get_error_patterns(min_occurrences?: u32) → [ErrorPattern]
  Всі відомі загальні патерни. Агент може використовувати для pre-flight checks.

record_error_pattern(
  pattern_text: str,
  apps: [str],
  fix_playbook?: [{tool, params}]
) → { pattern_id }
  Вручну записати відомий патерн (наприклад з документації або досвіду).

match_error_pattern(description: str) → {
  matched: bool,
  pattern?: ErrorPattern,
  similarity: f32,
  fix_available: bool
}
  Перед виконанням складної дії — перевірити чи є загальний патерн.
```

### 16.5 Приклад роботи після 1 місяця використання

```
Агент отримує нове завдання в COMSOL (перший раз):
→ match_error_pattern("вибрати матеріал зі списку")
← {
    matched: true,
    pattern: {
      "pattern_text": "Dropdown closes before selection in desktop apps",
      "occurrences": 5,
      "apps": ["google_ads", "solidworks"],
      "fix_playbook": [
        {"tool": "click_element", "params": {"query": "dropdown"}, "wait_ms": 50},
        {"tool": "wait_for_element", "params": {"query": "item"}, "timeout_ms": 1000},
        {"tool": "click_element", "params": {"query": "target item"}}
      ]
    },
    similarity: 0.91,
    fix_available: true
  }

→ Агент застосовує fix_playbook без Explore Mode
→ Успіх з першого разу, незважаючи на те що COMSOL не зустрічали раніше
```

---

## 17. Відповіді на питання ревью

### Q: FTS5 vs Vector DB — остаточна відповідь

**FTS5 залишається** як fallback для keyword/prefix пошуку (кирилиця, опечатки, часткові шляхи).
**Vector search** — новий primary layer для semantic similarity.
Hybrid: vector → path filter → FTS fallback якщо нічого не знайшли.

### Q: Найстабільніша архітектура

1. **GPU в окремому OS thread** — усуває основний ризик UB
2. **DXGI → mpsc(2) → GPU → mpsc(2) → tokio** — back-pressure без блокувань
3. **AtomicU64 frame_id** — усуває collision після rebind
4. **ArcSwap для VisualDom** — lock-free читання для MCP handlers
5. **SQLite WAL mode** — concurrent readers без блокувань

### Q: Найшвидша архітектура

1. **GPU preprocessing**: BGRA→gray шейдер ~0.5мс (замість CPU ~15мс)
2. **Motion detection**: skip OCR якщо < 0.5% змін → idle = 0 OCR overhead
3. **Knowledge Map Execute Mode**: 100 токенів замість 700 при знайомих маршрутах
4. **In-memory HashMap cache для PathNodes**: cascade = N HashMap lookups (мікросекунди)
5. **Brute-force cosine < 1мс** для < 5000 записів — не потрібен HNSW

### Q: Векторна БД для пам'яті помилок

Реалізація v1.1: fastembed (offline embeddings) + rusqlite BLOB + Rust cosine sim.
Міграція на sqlite-vss HNSW index при > 10K записів або при стабілізації Windows package.

---

## 18. Порівняння v1.0 vs v1.1

| Аспект | v1.0 | v1.1 |
|--------|------|------|
| Bug search | FTS5 keyword | Hybrid: vector + path + FTS5 |
| Error generalization | немає | error_patterns table + auto-cluster |
| Playbook tracking | TEXT JSON | окрема таблиця + success_rate |
| GPU threading | implicit | explicit OS thread |
| frame_id collision | можливий | виправлено AtomicU64 |
| OCR кирилиця | `any()` check | ratio > 0.3 |
| Offline embeddings | немає | fastembed all-MiniLM-L6-v2 |
| Cross-app learning | немає | ErrorPattern generalization |
| main.rs structure | implicit order | explicit 2-thread arch |

---

*TZ v1.1 (arch) — готово до розробки. Тиждень 1 можна починати з registry/mod.rs (AtomicU64) + vector_store/embedder.rs (fastembed) паралельно.*

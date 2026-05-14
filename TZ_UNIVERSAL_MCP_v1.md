# ТЗ: Universal Desktop MCP Server v1.0
**Кодова назва:** `udesktop-mcp`
**Дата:** 2026-05-14
**Статус:** Готово до розробки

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

---

## 2. Технічний стек

### 2.1 Ядро (Rust)

```toml
[package]
name    = "udesktop-mcp"
version = "1.0.0"
edition = "2021"

[dependencies]
# === MCP протокол ===
# УВАГА: rmcp 0.1 НЕ має proc-macro #[tool] на відміну від Python FastMCP.
# Реєстрація інструментів — вручну через ServerHandler trait. Див. §5.12 Варіант A/B.
rmcp        = "0.1"
tokio       = { version = "1", features = ["full"] }
serde       = { version = "1", features = ["derive"] }
serde_json  = "1"

# === Захват екрану ===
# DXGI Desktop Duplication — єдиний спосіб захопити OpenGL/DX/Vulkan вікна
windows-capture = "1"

# === Win32 API (клік, типінг, скрол, UIA) ===
windows = { version = "0.58", features = [
    "Win32_UI_WindowsAndMessaging",   # PostMessage, WM_LBUTTON, WM_CHAR
    "Win32_Graphics_Gdi",             # PrintWindow fallback
    "Win32_Foundation",               # HWND, RECT, POINT
    "Win32_System_Com",               # COM dispatch (SolidWorks API)
    "Win32_UI_Accessibility",         # IUIAutomation (UIA)
    "Win32_System_Threading",         # процеси
] }

# === UI Automation (вищий рівень) ===
uiautomation = "0.3"

# === GPU (AMD Radeon через Vulkan/DX12) ===
wgpu      = "22"
bytemuck  = { version = "1", features = ["derive"] }   # zero-copy GPU буфери
pollster  = "0.3"    # block_on для async GPU init

# === OCR ===
# ВАРІАНТ A (обрано): leptess — Rust bindings, ~0мс overhead, але потребує
#   Tesseract як .lib/.dll (не тільки exe). На Windows: vcpkg install tesseract
#   або завантажити pre-built DLLs з UB-Mannheim. Якщо збірка не вдається → Варіант B.
# ВАРІАНТ B (fallback): subprocess до tesseract.exe через std::process::Command.
#   +80мс на виклик але zero setup — достатньо winget install tesseract-ocr.tesseract.
#   Вибір між A і B винесений у config.toml: ocr.backend = "leptess" | "subprocess"
leptess = "0.14"

# === Visual DOM ===
arc-swap     = "1"   # lock-free атомарна заміна Arc<VisualDom>
parking_lot  = "0.12"

# === Пошук ===
fuzzy-matcher = "0.3"   # SkimMatcherV2 (нечіткий пошук)

# === PNG encode для SoM карти ===
image  = "0.25"
base64 = { version = "0.22", features = ["alloc"] }

# === Утиліти ===
anyhow              = "1"
tracing             = "0.1"
tracing-subscriber  = { version = "0.3", features = ["env-filter"] }
config              = "0.14"    # config.toml
dirs                = "5"       # шляхи до tessdata, profiles
```

### 2.2 Python bridges (subprocess)

```
requirements-bridges.txt:
mph>=1.3          # COMSOL API
pywinauto>=0.6    # Java Access Bridge (COMSOL діалоги)
pywin32>=306      # COM для SolidWorks (fallback якщо Rust COM не вистачає)
```

### 2.3 Зовнішні залежності (встановити окремо)

| Програма | Версія | Де взяти |
|---------|--------|---------|
| Tesseract OCR | 5.3+ | winget install tesseract-ocr.tesseract |
| tessdata (rus+eng) | - | github.com/tesseract-ocr/tessdata |
| Python | 3.11+ | winget install Python.Python.3.11 |
| Vulkan Runtime | - | з драйвером AMD (встановлено автоматично) |

---

## 3. Архітектура: 4 рівні стратегій

```
╔══════════════════════════════════════════════════════════════════╗
║  LLM Агент (Claude / GPT-4V / Gemini)                           ║
║  get_annotated_map()  →  click_element(7)  →  sw_open_doc(path) ║
╚══════════════════╦═══════════════════════════════════════════════╝
                   ║ MCP stdio (JSON-RPC 2.0)
╔══════════════════▼═══════════════════════════════════════════════╗
║  udesktop-mcp  (Rust, rmcp)                                     ║
║  ┌─────────────────────────────────────────────────────────┐    ║
║  │  App Profile Router  ←  profiles/*.json                 │    ║
║  │  Обирає стратегію для кожного регіону вікна             │    ║
║  └──────┬────────────┬────────────┬──────────┬────────────┘    ║
║         │            │            │          │                   ║
║  ┌──────▼──┐  ┌──────▼──┐  ┌─────▼───┐  ┌──▼──────────┐      ║
║  │ Level 1 │  │ Level 2 │  │ Level 3 │  │  Level 4    │      ║
║  │ Native  │  │  UIA /  │  │ Visual  │  │  AI Vision  │      ║
║  │   API   │  │   JAB   │  │  Layer  │  │  Fallback   │      ║
║  │         │  │         │  │         │  │             │      ║
║  │COM/mph  │  │Win32/Qt │  │DXGI +   │  │screenshot   │      ║
║  │subproc  │  │Java JAB │  │GPU wgpu │  │→ base64     │      ║
║  │         │  │         │  │+ OCR    │  │→ LLM очима  │      ║
║  └─────────┘  └─────────┘  └─────────┘  └─────────────┘      ║
╚══════════════════════════════════════════════════════════════════╝
```

**Правило вибору:** для кожного запиту `find_element` / `search_and_click` сервер пробує рівні **зверху вниз**, зупиняється на першому успішному.

---

## 4. Структура проекту

```
udesktop-mcp/
│
├── Cargo.toml
├── config.toml                    # шляхи Tesseract, порти, дефолтні параметри
│
├── src/
│   ├── main.rs                    # точка входу, ініціалізація, MCP сервер
│   ├── server.rs                  # impl FastClickServer + всі #[tool] хендлери
│   │
│   ├── profile/
│   │   ├── mod.rs                 # AppProfile, ProfileRouter
│   │   └── schema.rs              # Deserialize структури JSON профілів
│   │
│   ├── capture/
│   │   ├── mod.rs
│   │   ├── dxgi.rs                # DXGI Desktop Duplication (основний)
│   │   └── print_window.rs        # PrintWindow fallback (GDI apps)
│   │
│   ├── gpu/
│   │   ├── mod.rs
│   │   ├── pipeline.rs            # wgpu Device, Queue, ініціалізація
│   │   ├── preprocess.rs          # BGRA → grayscale + threshold
│   │   ├── motion.rs              # frame diff для adaptive FPS
│   │   ├── overlay.rs             # SoM кольорові рамки (render pipeline)
│   │   └── resize.rs              # bilinear downscale
│   │
│   ├── shaders/                   # WGSL шейдери (вбудовуються через include_wgsl!)
│   │   ├── preprocess.wgsl
│   │   ├── motion_diff.wgsl
│   │   ├── overlay_vert.wgsl
│   │   ├── overlay_frag.wgsl
│   │   └── resize.wgsl
│   │
│   ├── detection/
│   │   ├── mod.rs
│   │   ├── uia.rs                 # Windows UI Automation
│   │   ├── ocr.rs                 # Tesseract (leptess)
│   │   ├── contour.rs             # GPU contour detection
│   │   ├── merger.rs              # злиття фрагментів + noise filter
│   │   └── classifier.rs          # тип елемента → колір
│   │
│   ├── registry/
│   │   ├── mod.rs                 # ElementRegistry, frame_id, stale logic
│   │   └── som.rs                 # SoM рендер + PNG encode
│   │
│   ├── visual_dom/
│   │   └── mod.rs                 # VisualDom, DomManager, background scanner
│   │
│   ├── controller/
│   │   └── mod.rs                 # background click / type / scroll (Win32)
│   │
│   └── adapters/
│       ├── mod.rs
│       ├── solidworks.rs          # COM IDispatch
│       ├── comsol.rs              # Python mph subprocess
│       └── generic.rs             # fallback (DXGI + OCR для невідомих apps)
│
├── bridges/                       # Python subprocess скрипти
│   ├── comsol_bridge.py
│   └── jab_bridge.py
│
└── profiles/                      # JSON профілі застосунків
    ├── google_ads.json
    ├── solidworks.json
    ├── comsol.json
    ├── autocad.json
    └── generic.json
```

---

## 5. Модулі: детальна специфікація

### 5.1 `capture/dxgi.rs` — захват вікна

**Вимога:** працювати з будь-яким рендерером (Chrome, SolidWorks OpenGL, COMSOL Java).

```rust
pub struct DxgiCapture;

impl DxgiCapture {
    /// Захват конкретного вікна по HWND через Windows Graphics Capture API
    /// Вимога Windows 10 1803+ (квітень 2018) — на всіх сучасних машинах є
    pub async fn capture_window(hwnd: HWND) -> Result<CaptureFrame>;

    /// Захват всього монітора (для застосунків без явного HWND)
    pub async fn capture_monitor(index: usize) -> Result<CaptureFrame>;
}

pub struct CaptureFrame {
    pub data: Vec<u8>,    // BGRA, row-major
    pub width:  u32,
    pub height: u32,
    pub timestamp: Instant,
}
```

**Примітка:** `windows-capture` crate використовує `IDXGIOutputDuplication` внутрішньо — читає DWM-композит, тому захоплює фінальний кадр незалежно від рендерера вікна.

> #### 🔧 Варіант A — windows-capture callback → mpsc channel (обрано)
> `windows-capture` запускає власний event loop (`Capture::start()` блокує поток назавжди).
> Фоновий сканер потребує кадри як `Arc<CaptureFrame>` в основному async runtime.
> Рішення: виділений системний поток + `std::sync::mpsc::SyncSender`:
> ```rust
> pub fn start_capture_thread(hwnd: HWND) -> Receiver<Arc<CaptureFrame>> {
>     let (tx, rx) = std::sync::mpsc::sync_channel::<Arc<CaptureFrame>>(2); // буфер 2
>     std::thread::spawn(move || {
>         struct Handler(SyncSender<Arc<CaptureFrame>>);
>         impl WindowsCaptureHandler for Handler {
>             type Flags = ();
>             fn on_frame_arrived(&mut self, frame: &mut Frame, _: &mut InternalCaptureControl) {
>                 let bgra = frame.buffer().unwrap().as_raw_buffer().to_vec();
>                 let cf = Arc::new(CaptureFrame { data: bgra, width: frame.width(), height: frame.height(), timestamp: Instant::now() });
>                 let _ = self.0.try_send(cf); // drop якщо сканер не встигає
>             }
>             fn on_closed(&mut self) {}
>         }
>         let settings = Settings::new(hwnd, CursorCaptureSettings::WithoutCursor,
>             DrawBorderSettings::WithoutBorder, ColorFormat::Bgra8, ());
>         Handler(tx).start(settings).unwrap();
>     });
>     rx
> }
> ```
> `SyncSender::try_send` з буфером=2: якщо GPU pipeline не встигає — кадр просто дропається,
> сканер ніколи не блокується. Це краще ніж unbounded channel який росте в пам'яті.
>
> #### ⚡ Варіант B — пряме DXGI API (windows crate, без windows-capture)
> Більше коду (~150 рядків boilerplate: `IDXGIOutputDuplication`, `AcquireNextFrame`, `MapDesktopSurface`),
> але повний контроль над форматом і timing. Обирати якщо windows-capture має баги з конкретним GPU.
> ```rust
> // Pseudo-code прямого DXGI
> let output: IDXGIOutput1 = adapter.EnumOutputs(0)?.cast()?;
> let duplication: IDXGIOutputDuplication = output.DuplicateOutput(&device)?;
> loop {
>     let (frame_info, resource) = duplication.AcquireNextFrame(timeout_ms)?;
>     // resource → ID3D11Texture2D → Map → &[u8] BGRA
>     duplication.ReleaseFrame()?;
> }
> ```
> **Висновок:** Варіант A достатній і підтримується. Варіант B — резерв для edge-cases.

---

### 5.2 `gpu/pipeline.rs` — ініціалізація wgpu для AMD Radeon

```rust
pub struct GpuContext {
    pub device:  wgpu::Device,
    pub queue:   wgpu::Queue,
    pub adapter_info: wgpu::AdapterInfo,  // логуємо назву GPU при старті
}

impl GpuContext {
    pub async fn new() -> Result<Self> {
        let instance = wgpu::Instance::new(wgpu::InstanceDescriptor {
            // Vulkan — кращий для AMD на Windows (нижча латентність)
            // DX12  — резервний (якщо Vulkan недоступний)
            backends: wgpu::Backends::VULKAN | wgpu::Backends::DX12,
            ..Default::default()
        });

        let adapter = instance
            .request_adapter(&wgpu::RequestAdapterOptions {
                power_preference: wgpu::PowerPreference::HighPerformance,
                force_fallback_adapter: false,
                compatible_surface: None,
            })
            .await
            .context("GPU adapter not found. Перевір драйвер AMD.")?;

        // Логуємо: "GPU: AMD Radeon RX 6600 (Vulkan)"
        tracing::info!("GPU: {} ({:?})", adapter.get_info().name, adapter.get_info().backend);

        let (device, queue) = adapter
            .request_device(
                &wgpu::DeviceDescriptor {
                    required_features: wgpu::Features::empty(),
                    required_limits: wgpu::Limits::default(),
                    ..Default::default()
                },
                None,
            )
            .await?;

        Ok(Self { device, queue, adapter_info: adapter.get_info() })
    }
}
```

> #### 🐛 Проблема: `HighPerformance` на ноутбуці або десктопі з Intel iGPU
> `PowerPreference::HighPerformance` зазвичай вибирає дискретну AMD — але не завжди.
> Якщо в системі є Intel Integrated + AMD discrete, wgpu може обрати Intel (нижчий TDP).
> Health check відображає "GPU: Intel UHD 630 (Vulkan)" → вся обробка на слабкому iGPU.
>
> **Варіант A — enumerate + explicit AMD select (обрано):**
> ```rust
> pub async fn new(preferred_name: Option<&str>) -> Result<Self> {
>     let instance = wgpu::Instance::new(/* ... */);
>
>     // Перебираємо всі адаптери і шукаємо явно AMD
>     let adapters: Vec<_> = instance.enumerate_adapters(wgpu::Backends::all()).collect();
>
>     let adapter = if let Some(name) = preferred_name {
>         // config.toml: preferred_gpu = "AMD Radeon"
>         adapters.iter()
>             .find(|a| a.get_info().name.to_lowercase().contains(&name.to_lowercase()))
>             .ok_or_else(|| anyhow!("GPU '{}' not found", name))?
>             .clone()
>     } else {
>         // Автовибір: discrete > integrated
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
> config.toml додати: `preferred_gpu = "AMD Radeon"` — якщо порожньо, автовибір.
>
> **Варіант B — залишити HighPerformance + перевірка в health check:**
> Простіше, але може мовчки використовувати iGPU. Health check повинен явно логувати
> і попереджати якщо вибрано Integrated GPU: "⚠️ Using integrated GPU — performance degraded".
>
> **Висновок:** Варіант A + health check warning. У config.toml поле `preferred_gpu`.

---

### 5.3 `gpu/preprocess.rs` — GPU препроцесинг зображення

**Вхід:** BGRA буфер з DXGI (наприклад 1920×1080 × 4 байти)
**Вихід:** grayscale + adaptive threshold буфер (1 байт на піксель, 0 або 255)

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

    // BT.601 яскравість
    let luma = 0.299 * r + 0.587 * g + 0.114 * b;

    // Адаптивний контраст: розтягуємо діапазон [0.3, 0.9] → [0, 1]
    // Критично для Google Ads (сірий #F8F9FA фон, темний текст)
    let stretched = clamp((luma - 0.3) / 0.6, 0.0, 1.0);

    // Threshold: текст темніший → 0 (чорний), фон → 255 (білий)
    // Для Tesseract PSM 11 потрібен білий фон + чорний текст
    output_gray[idx] = select(255u, 0u, stretched < 0.5);
}
```

**Rust обгортка:**
```rust
pub struct Preprocessor { /* compute pipeline, bind group layout */ }

impl Preprocessor {
    pub async fn run(
        &self,
        ctx: &GpuContext,
        frame: &CaptureFrame,
    ) -> Vec<u8>;  // gray bytes, same w×h
}
```

---

### 5.4 `gpu/motion.rs` — motion detection для adaptive FPS

```wgsl
// shaders/motion_diff.wgsl
// Порівнює два grayscale кадри піксель за пікселем
// Записує кількість пікселів що змінились у motion_count[0]

@group(0) @binding(0) var<storage, read>       frame_a: array<u32>;
@group(0) @binding(1) var<storage, read>       frame_b: array<u32>;
@group(0) @binding(2) var<storage, read_write> motion_count: array<atomic<u32>>;
@group(0) @binding(3) var<uniform>             threshold: u32;  // default 30

@compute @workgroup_size(16, 16)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
    // ...
    let diff = abs(i32(frame_a[idx]) - i32(frame_b[idx]));
    if (u32(diff) > threshold) {
        atomicAdd(&motion_count[0], 1u);
    }
}
```

```rust
pub struct MotionDetector { /* ... */ }

impl MotionDetector {
    /// Повертає true якщо змінилось > 0.5% пікселів
    pub async fn has_motion(
        &self,
        ctx: &GpuContext,
        gray_a: &[u8],
        gray_b: &[u8],
        width: u32,
        height: u32,
    ) -> bool;
}
```

---

### 5.5 `detection/ocr.rs` — OCR з Tesseract

```rust
pub struct OcrEngine {
    api: leptess::LepTess,
}

impl OcrEngine {
    pub fn new(tessdata_path: &Path, langs: &str) -> Result<Self> {
        let mut api = leptess::LepTess::new(
            Some(tessdata_path.to_str().unwrap()),
            langs,  // "rus+eng"
        )?;
        api.set_variable(leptess::Variable::TesseditPagesegMode, "11")?; // PSM 11
        api.set_variable(leptess::Variable::TesseditCharWhitelist, "")?;
        Ok(Self { api })
    }

    /// Повний скан grayscale зображення → сирі елементи
    pub fn scan_full(&mut self, gray: &[u8], w: u32, h: u32) -> Vec<RawElement>;

    /// Скан тільки одного регіону (для [UI Element] без тексту)
    /// gray_region вже вирізаний і збільшений ×2 перед передачею
    pub fn scan_region(&mut self, gray_region: &[u8], rw: u32, rh: u32) -> Option<String>;
}

#[derive(Debug, Clone)]
pub struct RawElement {
    pub text:  String,
    pub x: u32, pub y: u32,
    pub w: u32, pub h: u32,
    pub conf:  f32,           // 0.0..100.0
    pub source: DetectionSource,
    pub uia_control_type: Option<String>,  // якщо знайдено через UIA
}

#[derive(Debug, Clone, Copy)]
pub enum DetectionSource {
    Ocr,
    Uia,
    Contour,  // [UI Element] без тексту
}
```

---

### 5.6 `detection/merger.rs` — КРИТИЧНИЙ МОДУЛЬ (досвід v2)

Вирішує дві задокументовані проблеми з реальних сканів Google Ads:
1. Шум: `"м"`, `"©"`, `"pro}"`, `"="` — одиночні символи
2. Фрагментація: `"Уведомле-"` + `"ния"` = два елементи замість одного

```rust
pub struct ElementMerger {
    pub min_text_chars:  usize,   // default 3 — відсіюємо < 3 символів
    pub min_box_w:       u32,     // default 20px
    pub min_box_h:       u32,     // default 10px
    pub min_conf:        f32,     // default 65.0
    pub merge_y_delta:   u32,     // default 8px  — допуск по Y для злиття
    pub merge_x_gap:     u32,     // default 25px — макс розрив між словами
}

impl ElementMerger {
    /// Головний метод: фільтрація + злиття фрагментів
    pub fn process(&self, raw: Vec<RawElement>) -> Vec<RawElement> {
        let filtered = self.filter_noise(raw);
        let merged   = self.merge_fragments(filtered);
        merged
    }

    /// Крок 1: видалити шум
    fn filter_noise(&self, elements: Vec<RawElement>) -> Vec<RawElement> {
        elements.into_iter().filter(|el| {
            // Мінімальна кількість символів
            let char_count = el.text.chars().count();
            if char_count < self.min_text_chars && el.source == DetectionSource::Ocr {
                return false;
            }
            // Мінімальний розмір bbox
            if el.w < self.min_box_w || el.h < self.min_box_h {
                return false;
            }
            // Мінімальна впевненість OCR
            if el.source == DetectionSource::Ocr && el.conf < self.min_conf {
                return false;
            }
            // Текст не складається виключно з нелітерних символів
            if el.text.chars().all(|c| !c.is_alphanumeric()) {
                return false;
            }
            true
        }).collect()
    }

    /// Крок 2: злиття сусідніх фрагментів у один елемент
    /// "Уведомле-"(y=166) + "ния"(y=180) → "Уведомления" (y=166, h=охоплює обидва)
    fn merge_fragments(&self, mut elements: Vec<RawElement>) -> Vec<RawElement> {
        // Сортуємо за Y, потім X
        elements.sort_by_key(|e| (e.y, e.x));

        let mut result: Vec<RawElement> = Vec::new();

        'outer: for el in elements {
            // Шукаємо елемент що можна злити з поточним
            for existing in result.iter_mut().rev().take(5) {
                let y_close = (el.y as i32 - existing.y as i32).unsigned_abs() <= self.merge_y_delta;
                let x_adjacent = el.x >= existing.x + existing.w
                    && el.x - (existing.x + existing.w) <= self.merge_x_gap;
                let same_source = el.source == existing.source;

                if y_close && x_adjacent && same_source {
                    // Зливаємо: об'єднуємо текст, розширюємо bbox
                    existing.text = format!("{} {}", existing.text.trim_end_matches('-'), el.text);
                    existing.w = (el.x + el.w) - existing.x;
                    existing.h = existing.h.max(el.h);
                    existing.conf = (existing.conf + el.conf) / 2.0;
                    continue 'outer;
                }
            }
            result.push(el);
        }
        result
    }
}
```

> #### 🐛 Знайдена проблема: min_text_chars=3 відрізає легітимні кнопки
> Тест на реальному UI: кнопки "ОК", "Ні", "Так", "No", "OK" — всі 2 символи, всі фільтруються.
> Діалоги підтвердження стають невидимими для агента.
>
> **Варіант A — whitelist коротких лейблів (обрано):**
> ```rust
> const SHORT_LABEL_WHITELIST: &[&str] = &[
>     "ok", "ок", "no", "ні", "да", "так", "yes", "add", "ok",
>     "x", "✓", "−", "+", "go", "on", "off",
> ];
>
> fn filter_noise(&self, elements: Vec<RawElement>) -> Vec<RawElement> {
>     elements.into_iter().filter(|el| {
>         let char_count = el.text.chars().count();
>         let is_whitelisted = SHORT_LABEL_WHITELIST
>             .contains(&el.text.to_lowercase().trim());
>         if char_count < self.min_text_chars
>             && el.source == DetectionSource::Ocr
>             && !is_whitelisted {
>             return false;
>         }
>         // ... решта фільтрів
>         true
>     }).collect()
> }
> ```
>
> **Варіант B — min_chars=2 + bbox-constraint замість whitelist:**
> Будь-який елемент з 2+ символами проходить, але bbox обмежено знизу: `w >= 30px`.
> Це відсіює одиночні символи-шум ("м", "©") але пропускає "ОК" (ширина > 30px).
> Ризик: "d)" або "1." — 2 символи, ширина > 30px — можуть пройти.
>
> **Варіант C — знизити min_chars до 2, підняти min_conf до 75.0 для 2-символьних:**
> ```rust
> let char_count = el.text.chars().count();
> let effective_min_conf = if char_count <= 2 { 75.0 } else { self.min_conf };
> if el.source == DetectionSource::Ocr && el.conf < effective_min_conf { return false; }
> ```
> Коротке слово з низькою впевненістю = шум. "ОК" як правило дає conf > 80. Елегантно.
>
> **Висновок:** Варіант A + C комбінувати: whitelist для абсолютно відомих + підвищений
> поріг conf для невідомих коротких. Оновити config.toml: `min_chars_high_conf = 2`, `high_conf_threshold = 78.0`

> #### 🔧 Проблема merge_fragments: Y-delta=8 замало для великих шрифтів
> На дисплеях з масштабуванням 150% і великими шрифтами (16pt+) перенос рядка дає Y-зсув 20-24px.
> "Уведомле-" (y=166) + "ния" (y=190) → зсув 24px > 8px → НЕ зливається.
>
> **Рішення:** адаптивний Y-delta на основі висоти рядка:
> ```rust
> // merge_y_delta = max(fixed_delta, avg_line_height * 0.6)
> let avg_h = elements.iter().map(|e| e.h).sum::<u32>() / elements.len().max(1) as u32;
> let effective_y_delta = self.merge_y_delta.max(avg_h * 6 / 10);
> ```
> Якщо середня висота елемента = 20px → effective_y_delta = max(8, 12) = 12px.
> Якщо 36px → effective_y_delta = max(8, 21) = 21px. Масштабується автоматично.
> Додати в config.toml: `merge_y_delta_factor = 0.6` (множник від avg_h).

---

### 5.7 `detection/classifier.rs` — класифікація елементів

```rust
#[derive(Debug, Clone, Copy, PartialEq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum ElementType {
    Button,
    Input,
    Label,
    Dropdown,
    Checkbox,
    Link,
    Icon,
    Unknown,
}

impl ElementType {
    /// RGB колір для SoM карти
    pub fn color(self) -> [f32; 3] {
        match self {
            Self::Button   => [1.00, 0.27, 0.27],  // #FF4444 червоний
            Self::Input    => [0.27, 1.00, 0.53],  // #44FF88 зелений
            Self::Label    => [0.27, 0.53, 1.00],  // #4488FF синій
            Self::Dropdown => [1.00, 0.93, 0.27],  // #FFEE44 жовтий
            Self::Checkbox => [0.80, 0.27, 1.00],  // #CC44FF фіолетовий
            Self::Link     => [0.27, 1.00, 0.93],  // #44FFEE блакитний
            Self::Icon     => [1.00, 0.65, 0.27],  // #FFA644 помаранчевий
            Self::Unknown  => [0.85, 0.85, 0.85],  // #D9D9D9 сірий
        }
    }
    pub fn as_str(self) -> &'static str { /* ... */ }
}

/// Класифікація: UIA тип → наш тип
pub fn classify(raw: &RawElement) -> ElementType {
    // 1. Пріоритет: UIA control type (найточніше)
    if let Some(ref uia_type) = raw.uia_control_type {
        return match uia_type.as_str() {
            "Button"    | "MenuItem"         => ElementType::Button,
            "Edit"      | "Document"         => ElementType::Input,
            "Text"      | "Header"           => ElementType::Label,
            "ComboBox"  | "List"             => ElementType::Dropdown,
            "CheckBox"  | "RadioButton"      => ElementType::Checkbox,
            "Hyperlink"                      => ElementType::Link,
            "Image"     | "Custom"           => ElementType::Icon,
            _                               => ElementType::Unknown,
        };
    }

    // 2. Fallback: розмір bbox + текст
    let aspect = raw.w as f32 / raw.h.max(1) as f32;

    if raw.h >= 20 && raw.h <= 45 && aspect >= 1.5 && aspect <= 8.0 {
        // Типовий розмір кнопки
        if raw.text.chars().count() <= 20 {
            return ElementType::Button;
        }
    }
    if raw.h >= 20 && raw.h <= 40 && raw.w >= 100 && raw.text.is_empty() {
        return ElementType::Input;
    }
    if raw.h <= 18 {
        return ElementType::Label;
    }

    ElementType::Unknown
}
```

---

### 5.8 `registry/mod.rs` — Element Registry з frame_id

```rust
use std::collections::HashMap;
use parking_lot::RwLock;

#[derive(Debug, Clone, serde::Serialize)]
pub struct Element {
    pub id:      u32,
    pub x: u32,  pub y: u32,
    pub w: u32,  pub h: u32,
    pub el_type: ElementType,
    pub text:    String,
    pub conf:    f32,
}

pub struct ElementRegistry {
    inner: RwLock<RegistryInner>,
}

struct RegistryInner {
    elements:  HashMap<u32, Element>,
    frame_id:  u64,
    is_stale:  bool,  // true після кліку — наступний click_element поверне помилку
}

impl ElementRegistry {
    pub fn new() -> Self {
        Self { inner: RwLock::new(RegistryInner {
            elements: HashMap::new(),
            frame_id: 0,
            is_stale: false,
        })}
    }

    /// Оновлення після нового скану (thread-safe)
    pub fn update(&self, elements: Vec<Element>, frame_id: u64) {
        let mut inner = self.inner.write();
        inner.elements = elements.into_iter().map(|e| (e.id, e)).collect();
        inner.frame_id = frame_id;
        inner.is_stale = false;
    }

    /// Позначити як застарілий після кліку/вводу
    pub fn mark_stale(&self) {
        self.inner.write().is_stale = true;
    }

    /// Отримати координати центру елемента
    pub fn click_point(&self, id: u32, caller_frame_id: u64) -> Result<(u32, u32)> {
        let inner = self.inner.read();

        // Захист від застарілих координат (досвід v2: плашка "Установите приложение")
        if inner.is_stale {
            anyhow::bail!(
                "Registry is stale after last action. Call get_annotated_map() again."
            );
        }
        if inner.frame_id != caller_frame_id {
            anyhow::bail!(
                "Frame ID mismatch: you have {}, current is {}. UI changed since last scan.",
                caller_frame_id, inner.frame_id
            );
        }

        inner.elements.get(&id)
            .map(|el| (el.x + el.w / 2, el.y + el.h / 2))
            .ok_or_else(|| anyhow::anyhow!("Element {} not found in registry.", id))
    }

    /// Нечіткий пошук по тексту (для search_and_click)
    pub fn fuzzy_find(&self, query: &str) -> Option<u32> {
        use fuzzy_matcher::{FuzzyMatcher, skim::SkimMatcherV2};
        let matcher = SkimMatcherV2::default();
        let inner = self.inner.read();

        inner.elements.values()
            .filter(|el| el.el_type != ElementType::Label || el.conf > 80.0)
            .filter_map(|el| matcher.fuzzy_match(&el.text, query).map(|s| (s, el.id)))
            .max_by_key(|(s, _)| *s)
            .map(|(_, id)| id)
    }

    /// Короткий JSON-список для відповіді агенту (без зайвих деталей)
    pub fn summary(&self) -> Vec<serde_json::Value> {
        let inner = self.inner.read();
        inner.elements.values()
            .filter(|el| el.el_type != ElementType::Unknown || !el.text.is_empty())
            .map(|el| serde_json::json!({
                "id":   el.id,
                "type": el.el_type.as_str(),
                "text": el.text,
            }))
            .collect()
    }

    pub fn frame_id(&self) -> u64 { self.inner.read().frame_id }
}
```

---

### 5.9 `registry/som.rs` — SoM рендер (GPU overlay + CPU цифри)

```rust
/// Повний пайплайн: кадр → анотована PNG → base64
pub struct SomRenderer {
    overlay: OverlayRenderer,     // GPU render pipeline
    resizer:  GpuResizer,         // GPU bilinear downscale
    digits:   DigitBitmaps,       // CPU: 10 bitmap цифр 0-9 (16×20 px)
}

impl SomRenderer {
    pub async fn render_annotated_map(
        &self,
        ctx: &GpuContext,
        frame: &CaptureFrame,
        elements: &[Element],
        output_width: u32,   // default 768
    ) -> Result<AnnotatedMap> {

        // 1. GPU: малюємо кольорові рамки поверх кадру (~0.5мс)
        let gpu_overlays: Vec<GpuOverlay> = elements.iter().map(|el| {
            let [r, g, b] = el.el_type.color();
            GpuOverlay { x: el.x as f32, y: el.y as f32,
                         w: el.w as f32, h: el.h as f32,
                         r, g, b, border_width: 3.0, fill_alpha: 0.28 }
        }).collect();

        let annotated_bgra = self.overlay
            .render(ctx, &frame.data, frame.width, frame.height, &gpu_overlays)
            .await?;

        // 2. GPU: масштабуємо до target width зі збереженням аспекту (~0.3мс)
        let scale = output_width as f32 / frame.width as f32;
        let output_height = (frame.height as f32 * scale) as u32;
        let scaled = self.resizer
            .run(ctx, &annotated_bgra, frame.width, frame.height, output_width, output_height)
            .await?;

        // 3. CPU: малюємо цифри ID поверх кожного елементу (~1-2мс)
        let mut canvas = scaled;
        for el in elements {
            let label_x = (el.x as f32 * scale) as u32;
            let label_y = (el.y as f32 * scale) as u32;
            self.digits.draw_id(&mut canvas, output_width, label_x + 2, label_y + 2, el.id);
        }

        // 4. PNG encode + base64
        let png = encode_png_rgb(&canvas, output_width, output_height)?;
        let b64 = base64::encode(&png);

        Ok(AnnotatedMap {
            image_base64: format!("data:image/png;base64,{}", b64),
            frame_id: frame.timestamp.elapsed().as_nanos() as u64,
            element_count: elements.len(),
            output_width,
            output_height,
        })
    }
}

pub struct AnnotatedMap {
    pub image_base64:  String,
    pub frame_id:      u64,
    pub element_count: usize,
    pub output_width:  u32,
    pub output_height: u32,
}
```

> #### 🐛 Проблема: `DigitBitmaps` не вміє малювати двозначні числа
> Оригінальний план: 10 bitmap'ів (0-9), 16×20px кожен. `draw_id(canvas, x, y, id)`.
> Але `id` може бути 10, 27, 63, 80 — двозначне число.
> Якщо просто малювати одну цифру — "1" замість "10", "6" замість "63". Баг непомітний.
>
> **Варіант A — render по цифрах з відступом (обрано):**
> ```rust
> pub struct DigitBitmaps {
>     glyphs: [[[u8; 5]; 7]; 10],  // 10 символів, 5×7 пікселів кожен
>     scale:  u32,                  // множник: 1→5×7px, 2→10×14px, 3→15×21px
> }
>
> impl DigitBitmaps {
>     pub fn draw_id(&self, canvas: &mut Vec<u8>, stride: u32,
>                    x: u32, y: u32, id: u32, bg: [u8; 4]) {
>         let s = self.scale;
>         let digits: Vec<u8> = id.to_string()
>             .bytes()
>             .map(|b| b - b'0')
>             .collect();
>
>         // Темний фон під лейблом (читабельність)
>         let label_w = digits.len() as u32 * (5 * s + 1) + 2;
>         let label_h = 7 * s + 4;
>         fill_rect(canvas, stride, x, y, label_w, label_h, bg);
>
>         // Малюємо кожну цифру зліва направо
>         let mut cursor_x = x + 1;
>         for &digit in &digits {
>             self.draw_glyph(canvas, stride, cursor_x, y + 2, digit);
>             cursor_x += 5 * s + 1;
>         }
>     }
>
>     fn draw_glyph(&self, canvas: &mut Vec<u8>, stride: u32,
>                   x: u32, y: u32, digit: u8) {
>         let glyph = &self.glyphs[digit as usize];
>         let s = self.scale;
>         for (row, pixels) in glyph.iter().enumerate() {
>             for (col, &on) in pixels.iter().enumerate() {
>                 if on > 0 {
>                     // Масштабований піксель: s×s блок
>                     for dy in 0..s { for dx in 0..s {
>                         let px = x + col as u32 * s + dx;
>                         let py = y + row as u32 * s + dy;
>                         let idx = (py * stride + px) as usize * 4;
>                         if idx + 3 < canvas.len() {
>                             canvas[idx]     = 255; // R
>                             canvas[idx + 1] = 255; // G
>                             canvas[idx + 2] = 255; // B
>                             canvas[idx + 3] = 255; // A
>                         }
>                     }}
>                 }
>             }
>         }
>     }
> }
> ```
> Масштаб `scale=2` дає 10×14px символи — добре читаються на 768px широкому виводі.
> Фон під лейблом (`bg`) = колір рамки елемента → колірне кодування зберігається.
>
> **Варіант B — `imageproc` crate з TrueType шрифтом:**
> ```toml
> imageproc = "0.23"
> rusttype  = "0.9"
> ```
> ```rust
> imageproc::drawing::draw_text_mut(&mut img, Rgba([255,255,255,255]),
>     x as i32, y as i32, scale, &font, &id.to_string());
> ```
> Гарно виглядає, але +2 MB binary (шрифт вбудований), складніша збірка,
> потрібно бандлити .ttf файл. Оверкіл для цифр 0-99.
>
> **Варіант C — ID лише в JSON metadata, не на зображенні:**
> Не малювати цифри взагалі — LLM бачить кольорові рамки, а ID передається в
> полі `elements: [{id, type, text, color_hint}]` поряд з base64 зображенням.
> LLM знаходить елемент по тексту + кольору + позиції без цифр на картинці.
> Простіше технічно, але менш зручно для LLM при > 30 елементів.
>
> **Висновок:** Варіант A — bitmap digits, scale=2, 5×7 hardcoded матриці.
> Варіант C як опція: `config.toml: som.show_ids = false` для vision-only режиму.

> #### 🐛 Проблема: дрібні елементи зникають після scale 0.4
> При scale=0.4 від 1920×1080: елемент 10×10px → 4×4px на виводі.
> Рамка 3px border_width займає весь bbox — елемент виглядає як кольорова крапка.
> LLM не може клікнути по ній (занадто мала для ідентифікації).
>
> **Рішення — min_element_size фільтр перед overlay render:**
> ```rust
> // В SomRenderer::render_annotated_map, перед побудовою gpu_overlays:
> let min_px = config.som.min_element_size_px; // default: 15px (в оригінальних координатах)
> let visible_elements: Vec<&Element> = elements.iter()
>     .filter(|el| el.w >= min_px && el.h >= min_px)
>     .collect();
>
> // Якщо елемент відфільтрований — він є в JSON metadata але без рамки на PNG
> // LLM може знайти його через search_and_click(text) якщо знає текст
> ```
> config.toml: `som.min_element_size_px = 15`. Елементи < 15px — тільки в JSON, без overlay.
> Додати в AnnotatedMap: `"hidden_small": 3` — LLM знає скільки елементів не показано.

**GPU Overlay Shaders (фрагменти):**

```wgsl
// shaders/overlay_frag.wgsl
// Малює рамку border_width px + напівпрозорий fill

struct FragInput {
    @location(0) color:        vec4<f32>,
    @location(1) border_width: f32,
    @location(2) uv:           vec2<f32>,  // 0..1 всередині bbox
    @location(3) box_size:     vec2<f32>,  // w, h в пікселях
}

@fragment
fn fs_main(in: FragInput) -> @location(0) vec4<f32> {
    let px_x = in.uv.x * in.box_size.x;
    let px_y = in.uv.y * in.box_size.y;

    let on_border =
        px_x < in.border_width || px_x > in.box_size.x - in.border_width ||
        px_y < in.border_width || px_y > in.box_size.y - in.border_width;

    let alpha = select(in.color.a, 1.0, on_border);
    return vec4(in.color.rgb, alpha);
}
```

---

### 5.10 `visual_dom/mod.rs` — background scanner

```rust
use arc_swap::ArcSwap;
use std::sync::Arc;

pub struct VisualDom {
    pub elements: Vec<Element>,
    pub frame_id: u64,
    pub captured_at: Instant,
}

pub struct DomManager {
    dom:  Arc<ArcSwap<VisualDom>>,
    hwnd: Arc<parking_lot::Mutex<Option<isize>>>,
}

impl DomManager {
    pub fn start_scanner(
        self: Arc<Self>,
        gpu:      Arc<GpuContext>,
        ocr:      Arc<tokio::sync::Mutex<OcrEngine>>,
        uia:      Arc<UiaLayer>,
        merger:   ElementMerger,
        registry: Arc<ElementRegistry>,
    ) {
        tokio::spawn(async move {
            let mut fps: f64 = 1.0;
            let mut prev_gray: Option<Vec<u8>> = None;
            let mut frame_counter: u64 = 0;
            let motion_detector = MotionDetector::new(&gpu);
            let preprocessor    = Preprocessor::new(&gpu);

            loop {
                tokio::time::sleep(
                    tokio::time::Duration::from_millis((1000.0 / fps) as u64)
                ).await;

                let hwnd_val = match *self.hwnd.lock() {
                    Some(h) => h,
                    None    => continue,
                };
                let hwnd = HWND(hwnd_val as _);

                // --- Захват кадру ---
                let frame = match DxgiCapture::capture_window(hwnd).await {
                    Ok(f)  => f,
                    Err(e) => { tracing::warn!("Capture failed: {}", e); continue; }
                };

                // --- GPU preprocessing ---
                let gray = preprocessor.run(&gpu, &frame).await;

                // --- Motion detection ---
                let motion = match &prev_gray {
                    Some(prev) => motion_detector
                        .has_motion(&gpu, &gray, prev, frame.width, frame.height)
                        .await,
                    None => true,
                };

                // Adaptive FPS: 1 FPS idle → 10 FPS при русі
                fps = if motion { 10.0 } else { 1.0 };
                prev_gray = Some(gray.clone());

                if !motion { continue; }

                frame_counter += 1;

                // --- Element detection (у blocking thread щоб не блокувати tokio) ---
                let gray_clone = gray.clone();
                let fw = frame.width;
                let fh = frame.height;
                let hwnd_isize = hwnd_val;
                let ocr_arc  = Arc::clone(&ocr);
                let uia_arc  = Arc::clone(&uia);
                let merger_c = merger.clone();

                let elements = tokio::task::spawn_blocking(move || {
                    let hwnd_local = HWND(hwnd_isize as _);

                    // 1. UIA: отримуємо семантичне дерево (кнопки, поля — точно)
                    let uia_elements = uia_arc.get_elements(hwnd_local);

                    // 2. OCR: текст з preprocessed gray image
                    let mut ocr_guard = tokio::runtime::Handle::current()
                        .block_on(ocr_arc.lock());
                    let mut ocr_elements = ocr_guard.scan_full(&gray_clone, fw, fh);

                    // 3. Для [UI Element] без тексту — retry OCR з zoom ×2
                    for el in ocr_elements.iter_mut() {
                        if el.source == DetectionSource::Contour && el.text.is_empty() {
                            let region = crop_gray(&gray_clone, fw, el.x, el.y, el.w, el.h);
                            let zoomed = zoom_2x(&region, el.w, el.h);
                            if let Some(text) = ocr_guard.scan_region(&zoomed, el.w * 2, el.h * 2) {
                                el.text = text;
                            }
                        }
                    }

                    // 4. Злиття: UIA має пріоритет, OCR доповнює
                    let combined = merge_uia_and_ocr(uia_elements, ocr_elements);

                    // 5. Фільтрація шуму + злиття фрагментів
                    merger_c.process(combined)
                }).await.unwrap();

                // 6. Пронумерувати елементи
                let numbered: Vec<Element> = elements.into_iter()
                    .enumerate()
                    .map(|(i, raw)| Element {
                        id: i as u32,
                        x: raw.x, y: raw.y,
                        w: raw.w, h: raw.h,
                        el_type: classify(&raw),
                        text: raw.text,
                        conf: raw.conf,
                    })
                    .collect();

                // 7. Atomic swap VisualDom (агент ніколи не блокується)
                self.dom.store(Arc::new(VisualDom {
                    elements: numbered.clone(),
                    frame_id: frame_counter,
                    captured_at: Instant::now(),
                }));

                // 8. Оновити реєстр
                registry.update(numbered, frame_counter);
            }
        });
    }
}
```

> #### 🐛 Проблема: перший `get_annotated_map()` до першого кадру сканера
> `DomManager::start_scanner()` запускається в `tokio::spawn` і робить перший скан
> через ~200-500мс (DXGI + GPU preprocessing + OCR). Якщо LLM відразу викликає
> `get_annotated_map()` — отримає `elements: []`, `frame_id: 0`.
> LLM вирішить що вікно порожнє або не прив'язане.
>
> **Варіант A — `tokio::sync::Notify` "перший кадр готовий" (обрано):**
> ```rust
> pub struct DomManager {
>     dom:           Arc<ArcSwap<VisualDom>>,
>     hwnd:          Arc<parking_lot::Mutex<Option<isize>>>,
>     first_frame:   Arc<tokio::sync::Notify>,   // ← нове
> }
>
> // В scanner loop після першого store():
> if frame_counter == 1 {
>     self.first_frame.notify_waiters();
> }
>
> // В get_annotated_map MCP handler:
> pub async fn get_annotated_map(&self, ...) -> Result<...> {
>     let dom = self.dom.load();
>     if dom.frame_id == 0 {
>         // Чекаємо перший кадр, max 3 секунди
>         tokio::time::timeout(
>             Duration::from_secs(3),
>             self.first_frame.notified()
>         ).await.map_err(|_| anyhow!("Window scan timeout. Перевір bind_window."))?;
>     }
>     let dom = self.dom.load(); // тепер точно є дані
>     // ...
> }
> ```
> LLM бачить або реальну карту, або зрозумілу помилку з поясненням.
>
> **Варіант B — явна помилка `NOT_READY` з ETA:**
> ```rust
> if dom.frame_id == 0 {
>     return Err(McpError::new("DOM_NOT_READY",
>         "First scan not complete. Retry in 1 second."));
> }
> ```
> Простіше, але перекладає polling на LLM. LLM робитиме retry-loop — зайві токени.
>
> **Варіант C — `get_annotated_map` з параметром `wait_ready: bool`:**
> Default `true` — чекає (Варіант A). `false` — повертає помилку одразу (для polling сценаріїв).
>
> **Висновок:** Варіант A + C: завжди чекає за замовчуванням, опціональний `wait_ready=false`.

> #### 🔧 Проблема: AppState startup order — scanner стартує до `bind_window`
> `main.rs` ініціалізує `DomManager` і одразу запускає `start_scanner()`.
> Але HWND невідомий до виклику `bind_window()` від LLM.
> Сканер крутиться вхолосту (перевіряє `hwnd.lock()` → `None` → `continue`).
>
> **Варіант A — lazy start, сканер стартує тільки після `bind_window` (обрано):**
> ```rust
> // bind_window MCP tool:
> pub async fn bind_window(&self, title_pattern: &str) -> Result<...> {
>     let hwnd = find_window_by_pattern(title_pattern)?;
>     *self.state.dom_manager.hwnd.lock() = Some(hwnd.0 as isize);
>
>     // Запускаємо сканер тільки при першому bind
>     if !self.state.scanner_started.swap(true, Ordering::SeqCst) {
>         let dm = Arc::clone(&self.state.dom_manager);
>         dm.start_scanner(/* ... */);
>     }
>     Ok(json!({ "status": "ok", "hwnd": hwnd.0 }))
> }
> ```
> `scanner_started: AtomicBool` в AppState. Re-bind просто оновлює HWND без перезапуску.
>
> **Варіант B — сканер завжди запущений, HWND Mutex із `wait`:**
> Сканер спить поки HWND `None`, не витрачаючи ресурсів. Але tokio task завжди є в runtime.
> Простіше — не потрібен `AtomicBool`. Мінус: зайвий task навіть без bind.

---

### 5.10b `detection/uia.rs` — Windows UI Automation layer

```rust
use uiautomation::UIAutomation;

pub struct UiaLayer {
    auto: UIAutomation,
}

impl UiaLayer {
    pub fn scan_window(&self, hwnd: HWND, max_depth: u32) -> Vec<RawElement> {
        let root = match self.auto.element_from_handle(hwnd) {
            Ok(el) => el,
            Err(_) => return vec![],
        };
        let mut results = Vec::new();
        self.walk(&root, 0, max_depth, &mut results);
        results
    }

    fn walk(&self, el: &UiElement, depth: u32, max: u32, out: &mut Vec<RawElement>) {
        if depth > max { return; }
        if let Ok(rect) = el.get_bounding_rectangle() {
            if rect.width > 0 && rect.height > 0 {
                out.push(RawElement {
                    x: rect.x as u32, y: rect.y as u32,
                    w: rect.width as u32, h: rect.height as u32,
                    text: el.get_name().unwrap_or_default(),
                    conf: 100.0,  // UIA — 100% впевненість
                    source: DetectionSource::Uia,
                    uia_control_type: el.get_control_type().ok()
                        .map(|t| format!("{:?}", t)),
                });
            }
        }
        if let Ok(children) = el.find_all(TreeScope::Children, &self.auto.create_true_condition().unwrap()) {
            for child in children { self.walk(&child, depth + 1, max, out); }
        }
    }
}
```

> #### 🐛 Проблема: UIA walk зависає на Chrome (10+ рівнів, 2000+ вузлів)
> Chrome DOM через UIA: кожна вкладка → власне дерево → 12-15 рівнів вглиб.
> Рекурсивний `walk` на всьому дереві `depth=unlimited` → 5-15 секунд, 3000+ елементів,
> більшість — внутрішні Chromium вузли без видимого тексту.
>
> **Варіант A — `max_depth` з профілю + TreeScope::Subtree з фільтром (обрано):**
> ```rust
> // google_ads.json: "uia_max_depth": 4
> // Для Chrome достатньо 3-4 рівні щоб знайти кнопки і поля
> let condition = auto.create_property_condition(
>     UIProperty::IsEnabled, true.into()
> )?;
> // TreeScope::Subtree з condition — UIA сам фільтрує, не ми в Rust
> let elements = root.find_all(TreeScope::Subtree, &condition)?;
> ```
> UIA повертає тільки enabled елементи — відсіває ~70% Chrome-специфічних вузлів.
> max_depth=4 як safety net через `walk` рекурсію.
>
> **Варіант B — паралельний timeout через `std::thread::spawn` + join з timeout:**
> ```rust
> let handle = std::thread::spawn(move || uia_layer.scan_window(hwnd, 6));
> match handle.join_timeout(Duration::from_secs(2)) {
>     Ok(results) => results,
>     Err(_) => { tracing::warn!("UIA scan timeout, falling back to OCR"); vec![] }
> }
> ```
> Якщо UIA зависла > 2с → fallback на OCR. `join_timeout` нестабільний в Rust (немає в std),
> потрібен `thread::Builder` + `channel` + `recv_timeout`.
>
> **Варіант C — кешування UIA дерева між сканами:**
> UIA повний скан робити 1 раз при bind, потім оновлювати тільки при WinEvent
> (`EVENT_OBJECT_CREATE`, `EVENT_OBJECT_DESTROY`). Між подіями — читати кеш.
> ```rust
> // Підписатися на WinEventHook
> SetWinEventHook(EVENT_OBJECT_CREATE, EVENT_OBJECT_DESTROY, hwnd, callback, ...);
> // В callback: інвалідувати UIA кеш → re-scan тільки changed subtree
> ```
> Найефективніше (~0мс на читання), але складна реалізація WinEvent hooks.
>
> **Рекомендація:** Варіант A для першої версії. Варіант C — оптимізація після профілювання.
> Додати в AppProfile: `"uia_max_depth": 4`, `"uia_timeout_ms": 2000`.

> #### 🔧 Проблема: UIA координати — абсолютні екранні, OCR — відносні до вікна
> UIA `get_bounding_rectangle()` повертає **screen coordinates** (глобальні).
> OCR сканує DXGI кадр — координати **відносні до вікна** (0,0 = верхній лівий кут вікна).
> При merge UIA + OCR елементів у merger.rs координати несумісні → неправильне злиття.
>
> **Рішення — нормалізація в UiaLayer.scan_window:**
> ```rust
> pub fn scan_window(&self, hwnd: HWND, max_depth: u32) -> Vec<RawElement> {
>     // Отримуємо позицію вікна в screen coords
>     let mut window_rect = RECT::default();
>     unsafe { GetWindowRect(hwnd, &mut window_rect); }
>     let win_x = window_rect.left;
>     let win_y = window_rect.top;
>
>     // Конвертуємо кожен UIA елемент: screen → window-relative
>     elements.iter_mut().for_each(|el| {
>         el.x = el.x.saturating_sub(win_x as u32);
>         el.y = el.y.saturating_sub(win_y as u32);
>     });
> }
> ```
> Це критичний баг якщо не врахувати — merger буде зливати UIA кнопку з іншого
> кутка екрану з OCR текстом з вікна. Перевіряти завжди при інтеграції шарів.

---

### 5.11 `controller/mod.rs` — фонові дії (Win32)

```rust
pub struct Controller;

impl Controller {
    /// Клік лівою кнопкою без захоплення фізичної миші
    /// Реалізація: PostMessage WM_LBUTTONDOWN/UP з локальними координатами вікна
    pub fn click(&self, hwnd: HWND, x: u32, y: u32) -> Result<()> {
        let lparam = LPARAM(make_lparam(x, y));
        unsafe {
            PostMessageW(hwnd, WM_LBUTTONDOWN, WPARAM(1), lparam)?;
            std::thread::sleep(Duration::from_millis(50));
            PostMessageW(hwnd, WM_LBUTTONUP,   WPARAM(0), lparam)?;
        }
        Ok(())
    }

    /// Введення тексту посимвольно через WM_CHAR (кирилиця OK)
    pub fn type_text(&self, hwnd: HWND, text: &str) -> Result<()> {
        for ch in text.chars() {
            unsafe { SendMessageW(hwnd, WM_CHAR, WPARAM(ch as usize), LPARAM(0)); }
            std::thread::sleep(Duration::from_millis(10));
        }
        Ok(())
    }

    /// Скролл — ВАЖЛИВО: WM_MOUSEWHEEL вимагає глобальні координати екрану
    /// (задокументована проблема з v2, вирішена через ClientToScreen)
    pub fn scroll(&self, hwnd: HWND, clicks: i32, client_x: u32, client_y: u32) -> Result<()> {
        unsafe {
            let mut pt = POINT { x: client_x as i32, y: client_y as i32 };
            ClientToScreen(hwnd, &mut pt);  // конвертація локальних → глобальні

            let delta   = (clicks * 120) as u32;
            let wparam  = WPARAM(((delta & 0xFFFF) << 16) as usize);
            let lparam  = LPARAM(make_lparam(pt.x as u32, pt.y as u32));
            PostMessageW(hwnd, WM_MOUSEWHEEL, wparam, lparam)?;
        }
        Ok(())
    }

    /// Натискання клавіші (Escape, Enter, Tab, стрілки)
    pub fn press_key(&self, hwnd: HWND, vk: u16) -> Result<()> {
        unsafe {
            PostMessageW(hwnd, WM_KEYDOWN, WPARAM(vk as usize), LPARAM(0))?;
            std::thread::sleep(Duration::from_millis(30));
            PostMessageW(hwnd, WM_KEYUP,   WPARAM(vk as usize), LPARAM(0))?;
        }
        Ok(())
    }
}

fn make_lparam(x: u32, y: u32) -> isize {
    ((y as isize) << 16) | (x as isize & 0xFFFF)
}
```

> #### 🐛 Проблема: WM_CHAR не працює для деяких застосунків (Electron, CEF)
> `WM_CHAR` з Unicode codepoint чудово працює для Win32/MFC/WPF.
> Але Electron (Google Ads у браузері Chrome/Edge) обробляє введення через
> власний message loop — WM_CHAR не доходить до JS input поля.
>
> **Варіант A — WM_IME_CHAR для Electron/CEF:**
> ```rust
> pub fn type_text_electron(&self, hwnd: HWND, text: &str) -> Result<()> {
>     // Для Chromium-based apps: WM_KEYDOWN з VK_PACKET + WM_CHAR
>     for ch in text.chars() {
>         let vk_code = 0xE7u16; // VK_PACKET — передає Unicode напряму
>         unsafe {
>             // Потрібен SetForegroundWindow для Chrome-based
>             SetForegroundWindow(hwnd);
>             // INPUT struct через SendInput — обходить message queue
>             let mut inputs = [INPUT {
>                 r#type: INPUT_KEYBOARD,
>                 Anonymous: INPUT_0 {
>                     ki: KEYBDINPUT {
>                         wVk: VIRTUAL_KEY(0),
>                         wScan: ch as u16,  // Unicode скан-код
>                         dwFlags: KEYEVENTF_UNICODE,
>                         time: 0, dwExtraInfo: 0,
>                     }
>                 }
>             }];
>             SendInput(&inputs, size_of::<INPUT>() as i32);
>         }
>         std::thread::sleep(Duration::from_millis(5));
>     }
>     Ok(())
> }
> ```
> ⚠️ `SendInput` захоплює фізичну мишу/клавіатуру — порушує фоновий режим.
> Використовувати тільки якщо `WM_CHAR` не спрацьовує (fallback).
>
> **Варіант B — JavaScript injection через DevTools Protocol (CDP):**
> Для браузерних застосунків: відкрити CDP порт Chrome (`--remote-debugging-port=9222`),
> надіслати `Input.insertText` через WebSocket. Повністю фоновий, але потребує
> явного запуску Chrome з цим прапором.
> ```rust
> // CDP message (JSON-RPC over WebSocket)
> {"method":"Input.insertText","params":{"text":"keyword bid 15"}}
> ```
> Додати в google_ads profile: `"input_method": "cdp"` і `"cdp_port": 9222`.
>
> **Рекомендація:** Спочатку PostMessage + WM_CHAR. Якщо не спрацьовує (визначати по
> відсутності тексту в полі після type_in_element) → авто-fallback на Варіант A.
> CDP — тільки якщо обидва не працюють, потребує конфігурації від користувача.

> #### 🔧 Розвилка: server.rs — реєстрація інструментів rmcp
> rmcp 0.1 не має `#[tool]` proc-macro (це концепт Python FastMCP).
> Є два підходи до реєстрації MCP handlers у Rust:
>
> **Варіант A — impl ServerHandler trait (офіційний rmcp підхід):**
> ```rust
> use rmcp::{ServerHandler, tool, InitializeResult, ServerInfo};
>
> #[derive(Clone)]
> pub struct UDesktopServer { pub state: Arc<AppState> }
>
> #[tool(tool_box)]
> impl UDesktopServer {
>     #[tool(description = "Отримати анотовану SoM карту поточного вікна")]
>     async fn get_annotated_map(&self,
>         #[tool(param)] scale: Option<f32>,
>     ) -> Result<CallToolResult, McpError> {
>         let map = self.state.som.render(scale.unwrap_or(0.4)).await?;
>         Ok(CallToolResult::success(vec![Content::text(
>             serde_json::to_string(&map)?
>         )]))
>     }
> }
>
> // main.rs:
> let service = UDesktopServer { state }.serve(stdio()).await?;
> ```
> rmcp 0.2+ (нічний) вже має `#[tool]` macro. Варіант A — стабільна версія.
>
> **Варіант B — власний JSON-RPC диспетчер без rmcp:**
> Якщо rmcp виявиться нестабільним або несумісним — написати мінімальний stdio
> JSON-RPC сервер (~80 рядків). MCP протокол простий: читати рядки stdin,
> парсити `{"method":"tools/call","params":{"name":...,"arguments":...}}`,
> dispatch через `match method { "tools/call" => ..., "tools/list" => ... }`.
> Повна незалежність від crate, але треба писати tools/list schema вручну.
>
> **Висновок:** Варіант A (rmcp). Якщо `#[tool]` macro ще не в стабільній версії →
> перевірити rmcp changelog; можливо потрібен `rmcp = { git = "...", branch = "main" }`.

> #### 🐛 Проблема: Controller методи — sync + `thread::sleep`, але сервер async
> `Controller::click()` містить `std::thread::sleep(50ms)` між DOWN і UP.
> `Controller::type_text()` — sleep 10ms між кожним символом.
> Виклик цих методів напряму з async MCP хендлера блокує tokio worker thread.
> При 10 символах: `type_text("Hello World")` → 110ms блокування → інші MCP запити чекають.
>
> **Варіант A — `spawn_blocking` для кожного Controller виклику (обрано):**
> ```rust
> // В MCP хендлері click_element:
> let ctrl = Arc::clone(&state.controller);
> let hwnd_val = state.current_hwnd()?;
> tokio::task::spawn_blocking(move || {
>     ctrl.click(HWND(hwnd_val as _), x, y)
> }).await??;
> ```
> spawn_blocking виділяє окремий blocking thread — tokio worker не блокується.
> Overhead: ~100μs на spawn. Для кліку (50ms) — незначно.
>
> **Варіант B — замінити `thread::sleep` на `tokio::time::sleep` в async методах:**
> ```rust
> impl Controller {
>     pub async fn click_async(&self, hwnd: HWND, x: u32, y: u32) -> Result<()> {
>         let lparam = make_lparam(x, y);
>         unsafe { PostMessageW(hwnd, WM_LBUTTONDOWN, WPARAM(1), LPARAM(lparam))?; }
>         tokio::time::sleep(Duration::from_millis(50)).await;  // не блокує!
>         unsafe { PostMessageW(hwnd, WM_LBUTTONUP, WPARAM(0), LPARAM(lparam))?; }
>         Ok(())
>     }
> }
> ```
> Чистіше — не потрібен spawn_blocking. Але PostMessageW є `unsafe` і `!Send`,
> HWND не є `Send` — потрібна обережність з передачею між потоками.
> Рішення: зберігати HWND як `isize` (Copy + Send), конвертувати назад при використанні.
>
> **Висновок:** Варіант B для click/scroll (короткі затримки).
> Варіант A для type_text (довгі затримки пропорційні довжині тексту).

> #### 🐛 Проблема: `frame_id` — конфлікт після `bind_to_window` нового вікна
> `frame_id` рахується від запуску сканера: `frame_counter: u64 = 0`.
> Якщо LLM зробив `get_annotated_map()` → отримав `frame_id=15` → потім `bind_to_window`
> нового вікна → сканер reset, знову `frame_counter=0` → LLM робить `click_element(id, frame_id=15)`.
> `frame_id=15` більше за поточний `frame_id=2` → registry приймає як валідний! Стале ID
> з попереднього вікна кликає в нове вікно.
>
> **Рішення — `session_id` + `frame_id` разом (або monotonic timestamp):**
> ```rust
> // Замість просто frame_counter: u64
> // Використовуємо UNIX timestamp наносекунди — гарантовано зростає між сесіями
> let frame_id = std::time::SystemTime::now()
>     .duration_since(std::time::UNIX_EPOCH)
>     .unwrap()
>     .as_nanos() as u64;
>
> // Або: при кожному bind_to_window → генерувати новий session_id (UUID)
> // і включати в frame_id як старші 32 біти:
> // frame_id = (session_epoch_secs << 32) | frame_counter
> ```
> При новому bind сканер отримує новий epoch → всі старі frame_id автоматично невалідні.
>
> **Простіше:** при `bind_to_window` → `registry.invalidate_all()` → будь-який старий
> `frame_id` більше не валідний (registry повністю очищається). Потрібна лише 1 перевірка.

> #### 🔧 OCR confidence калібровка: кирилиця дає занижений conf
> Tesseract 5 + `rus+eng` мова: кирилічний текст на світлому фоні дає conf 55-70,
> той самий текст латиницею — 80-95. `min_conf=65` → фільтрує валідний кирилічний текст.
>
> **Виявлено при тесті на scan_results_admin.json:**
> - "Електроном" → conf=61 (фільтрується!)
> - "Налаштування" → conf=58 (фільтрується!)
> - "Campaigns" → conf=88 (проходить)
>
> **Варіант A — окремий поріг для кирилиці (обрано):**
> ```rust
> // Визначаємо мову тексту по Unicode range
> fn is_cyrillic(s: &str) -> bool {
>     s.chars().any(|c| matches!(c, '\u{0400}'..='\u{04FF}'))
> }
>
> fn effective_min_conf(el: &RawElement, base_conf: f32) -> f32 {
>     if is_cyrillic(&el.text) {
>         base_conf * 0.8  // -20% для кирилиці: 65 → 52, 75 → 60
>     } else {
>         base_conf
>     }
> }
> ```
> config.toml додати: `min_ocr_conf_cyrillic_factor = 0.8`.
>
> **Варіант B — DPI-aware preprocessing підвищує conf:**
> Tesseract краще читає на 300 DPI рівноважних символах. При capture 96 DPI + scale 2x
> перед Tesseract → conf зростає на 10-15%. Вже є в TZ як `--dpi 300` параметр OCR.
> Але це сповільнює OCR на ~40% через resize. Trade-off.
>
> **Варіант C — confidence calibration через еталонні рядки:**
> При старті OCR engine пропускати еталонний тест-рядок "Зберегти Відхилити Налаштування"
> через Tesseract і виміряти реальний conf. Якщо < 70 → автоматично знизити min_conf.
> ```rust
> let test_conf = ocr.scan_text_confidence(TEST_CYRILLIC_IMAGE)?;
> let calibrated_min = (min_conf * test_conf / 85.0).max(45.0);
> tracing::info!("OCR calibrated min_conf: {} (test_conf={})", calibrated_min, test_conf);
> ```
> Найрозумніше — адаптується до конкретного середовища. Реалізація: 30 хвилин.
>
> **Висновок:** Варіант A швидко. Варіант C — при першій скарзі на пропущені елементи.

---

## 6. App Profiles

### 6.1 JSON Schema

```json
{
  "$schema": "udesktop-mcp/profile-schema.json",
  "app_id": "string",
  "window_title_pattern": "string (regex)",
  "capture_strategy": "dxgi | print_window",
  "regions": {
    "region_name": {
      "x_pct": "number 0..1 (відсоток від ширини вікна)",
      "y_pct": "number 0..1",
      "w_pct": "number 0..1",
      "h_pct": "number 0..1",
      "detection": "uia | jab | ocr | ai_vision | uia+ocr"
    }
  },
  "api": {
    "type": "com | python_subprocess | none",
    "progid": "string (для COM)",
    "script": "string (шлях до .py для subprocess)"
  },
  "click_strategy": "post_message | set_foreground + pyautogui",
  "scroll_center": { "x_pct": 0.5, "y_pct": 0.5 }
}
```

### 6.2 `profiles/google_ads.json`

```json
{
  "app_id": "google_ads",
  "window_title_pattern": "Google (Реклама|Ads)",
  "capture_strategy": "dxgi",
  "regions": {
    "top_chrome_bar":  { "y_pct": 0,    "h_pct": 0.06, "detection": "ocr" },
    "left_sidebar":    { "x_pct": 0,    "w_pct": 0.18, "detection": "uia+ocr" },
    "main_content":    { "x_pct": 0.18, "w_pct": 0.65, "detection": "uia+ocr" },
    "right_panel":     { "x_pct": 0.83, "w_pct": 0.17, "detection": "ocr" }
  },
  "api": { "type": "none" },
  "click_strategy": "post_message",
  "scroll_center": { "x_pct": 0.5, "y_pct": 0.5 }
}
```

> #### 🐛 Проблема: регіони в % неправильно рахуються при частково-прихованому вікні
> Якщо вікно Chrome частково за межами екрану або мінімізоване → `GetWindowRect`
> повертає розміри з негативними координатами або нульовий rect.
> `region.x_pct * 0 = 0` → всі регіони колапсують в точку.
>
> **Рішення — перевірка при crop + fallback на весь кадр:**
> ```rust
> pub fn resolve_region(region: &ProfileRegion, frame_w: u32, frame_h: u32)
>     -> Option<(u32, u32, u32, u32)>  // (x, y, w, h)
> {
>     if frame_w < 100 || frame_h < 100 {
>         // Вікно, мабуть, мінімізоване або за екраном
>         return None;  // пропустити регіон, не аварія
>     }
>     let x = (region.x_pct.unwrap_or(0.0) * frame_w as f32) as u32;
>     let y = (region.y_pct.unwrap_or(0.0) * frame_h as f32) as u32;
>     let w = (region.w_pct.unwrap_or(1.0) * frame_w as f32) as u32;
>     let h = (region.h_pct.unwrap_or(1.0) * frame_h as f32) as u32;
>     // Захист від виходу за межі
>     let w = w.min(frame_w.saturating_sub(x));
>     let h = h.min(frame_h.saturating_sub(y));
>     if w < 10 || h < 10 { return None; }
>     Some((x, y, w, h))
> }
> ```
> При `None` — регіон пропускається, сканер не крешиться. Логується `warn`.

> #### 🔧 Проблема: регіони не враховують DPI scaling вікна
> `GetWindowRect` повертає logical pixels (з урахуванням DPI scaling).
> DXGI кадр — physical pixels (реальні пікселі GPU).
> На 150% DPI: logical 1920×1080 → physical 2880×1620.
> Відсоткові регіони правильні (вони від розміру кадру), але якщо хтось
> захоче задати регіон в пікселях (`x_px`, `y_px`) — розбіжність буде 1.5x.
>
> **Правило:** в профілях ЗАВЖДИ використовувати `x_pct`/`y_pct` (0.0..1.0),
> ніколи абсолютні пікселі. Абсолютні пікселі тільки для debug override в config.toml.
> Додати в JSON Schema validator: якщо є `x_px` — warning при завантаженні профілю:
> `"⚠️ Absolute pixel regions are DPI-sensitive. Prefer x_pct/y_pct."`

### 6.3 `profiles/solidworks.json`

```json
{
  "app_id": "solidworks",
  "window_title_pattern": "SOLIDWORKS",
  "capture_strategy": "dxgi",
  "regions": {
    "menu_bar":         { "y_pct": 0,    "h_pct": 0.03, "detection": "uia" },
    "command_manager":  { "y_pct": 0.03, "h_pct": 0.08, "detection": "uia" },
    "feature_tree":     { "x_pct": 0,    "w_pct": 0.18, "detection": "uia" },
    "property_manager": { "x_pct": 0,    "w_pct": 0.18, "detection": "uia+ocr" },
    "viewport_3d":      { "x_pct": 0.18, "w_pct": 0.65, "detection": "ai_vision" },
    "status_bar":       { "y_pct": 0.97, "h_pct": 0.03, "detection": "ocr" }
  },
  "api": {
    "type": "com",
    "progid": "SldWorks.Application"
  },
  "click_strategy": "post_message",
  "scroll_center": { "x_pct": 0.6, "y_pct": 0.5 }
}
```

### 6.4 `profiles/comsol.json`

```json
{
  "app_id": "comsol",
  "window_title_pattern": "COMSOL Multiphysics",
  "capture_strategy": "dxgi",
  "regions": {
    "ribbon":         { "y_pct": 0,    "h_pct": 0.08, "detection": "jab" },
    "model_tree":     { "x_pct": 0,    "w_pct": 0.2,  "detection": "jab" },
    "settings_panel": { "x_pct": 0,    "w_pct": 0.2,  "detection": "jab+ocr" },
    "graphics_view":  { "x_pct": 0.2,  "w_pct": 0.6,  "detection": "ai_vision" },
    "results_panel":  { "x_pct": 0.8,  "w_pct": 0.2,  "detection": "jab+ocr" }
  },
  "api": {
    "type": "python_subprocess",
    "script": "bridges/comsol_bridge.py"
  },
  "click_strategy": "post_message",
  "scroll_center": { "x_pct": 0.4, "y_pct": 0.5 }
}
```

---

## 7. MCP API — повний список інструментів

### 7.1 Підключення та конфігурація

```
bind_to_window(title: str) → { status, hwnd, app_id, profile_loaded }
  Знаходить вікно за частковим заголовком, завантажує профіль, 
  запускає background scanner.

list_windows() → [ { hwnd, title, process_name } ]
  Список всіх видимих вікон — щоб агент міг обрати потрібне.

> #### 🐛 Проблема: `bind_to_window("Chrome")` знаходить 5 вікон
> `EnumWindows` + `GetWindowText` по частковому рядку → відкриті вкладки Google Ads,
> YouTube, Gmail — всі заголовки містять "Chrome" або "Google".
> Без disambiguaion сервер бере перше — може бути не те вікно.
>
> **Варіант A — повертати список якщо > 1 match + вимагати уточнення (обрано):**
> ```rust
> pub fn bind_to_window_impl(title: &str) -> Result<BindResult> {
>     let matches = enumerate_windows_matching(title);
>
>     if matches.is_empty() {
>         bail!("No window found matching '{title}'. Use list_windows() to see all.");
>     }
>
>     if matches.len() > 1 {
>         // Повертаємо список для LLM — нехай вибирає по process_name або hwnd
>         return Ok(BindResult::Ambiguous {
>             candidates: matches.iter().map(|w| json!({
>                 "hwnd": w.hwnd,
>                 "title": w.title,
>                 "process": w.process_name,
>                 "hint": format!("Use bind_to_window_hwnd({}) for exact match", w.hwnd)
>             })).collect()
>         });
>     }
>
>     // Один збіг — bind одразу
>     do_bind(matches[0].hwnd)
> }
> ```
> Додатковий tool `bind_to_window_hwnd(hwnd: u64)` для точного bind по HWND.
> LLM робить: `list_windows()` → знаходить потрібний → `bind_to_window_hwnd(hwnd)`.
>
> **Варіант B — пріоритет по process_name з профілю:**
> `google_ads.json` має поле `"process_name": "chrome.exe"`. Якщо profile відомий —
> фільтрувати по process_name: серед усіх Chrome вікон шукати те що містить
> `window_title_pattern: "Google (Реклама|Ads)"`. Regex match по заголовку.
> ```rust
> let re = Regex::new(&profile.window_title_pattern)?;
> let matches: Vec<_> = windows.iter()
>     .filter(|w| w.process_name == profile.process_name && re.is_match(&w.title))
>     .collect();
> ```
>
> **Варіант C — bind по PID (process ID):**
> `bind_to_pid(pid: u32)` — якщо LLM знає PID з `list_windows()`.
> Найточніший метод, не залежить від заголовку.
>
> **Рекомендація:** Варіант B як основний (профіль знає process_name + regex).
> Варіант A як fallback коли профіль не визначено. Варіант C — завжди доступний.
> Додати в AppProfile schema: `"process_name": "chrome.exe"` (обов'язкове поле).

> #### 🔧 Проблема: `GetWindowText` не повертає заголовок для деяких вікон
> Деякі Win32 застосунки використовують `SetWindowText` пізно або мають порожній
> заголовок але видиме вікно (SolidWorks: "SOLIDWORKS 2025 - [Part1]" з'являється
> через 2-3с після запуску). Bind відразу після відкриття → "No window found".
>
> **Рішення — retry з timeout в `bind_to_window`:**
> ```rust
> pub async fn bind_to_window(title: &str, timeout_secs: u32) -> Result<BindResult> {
>     let deadline = Instant::now() + Duration::from_secs(timeout_secs as u64);
>     loop {
>         match bind_to_window_impl(title) {
>             Ok(r) => return Ok(r),
>             Err(_) if Instant::now() < deadline => {
>                 tokio::time::sleep(Duration::from_millis(500)).await;
>             }
>             Err(e) => return Err(e),
>         }
>     }
> }
> ```
> Default `timeout_secs = 5`. MCP tool приймає опційний параметр `timeout_secs`.
> Корисно для автоматизації: відкрити SolidWorks → bind_to_window("SOLIDWORKS", timeout=15).
```

### 7.2 Visual Layer (SoM)

```
get_annotated_map(
  scale?:         f32,          // default 0.4 (40% від оригіналу)
  max_elements?:  u32,          // default 80 (фільтр дрібних елементів)
  types?:         [str],        // ["button","input"] — показати тільки ці типи
  region?:        str           // "left_sidebar" — тільки цей регіон
) → {
  image:         "data:image/png;base64,...",
  frame_id:      u64,
  element_count: usize,
  elements: [ { id, type, text } ],
  color_legend: { red:"buttons", green:"inputs", ... }
}

get_ui_tree() → {
  frame_id: u64,
  elements: [ { id, type, text, x, y, w, h } ]
}
Без картинки — просто поточний реєстр. Для агентів без vision.
```

### 7.3 Взаємодія

```
click_element(id: u32, frame_id: u64) → { status, coordinates }
  Клік по елементу з карти. frame_id валідується — помилка якщо UI змінився.

type_in_element(id: u32, frame_id: u64, text: str) → { status }
  Фокус на поле + введення тексту. Підтримує кирилицю через WM_CHAR.

search_and_click(query: str) → { status, matched_text, coordinates }
  Нечіткий пошук по тексту + клік. Не потребує frame_id.
  Алгоритм: Fuzzy match → click_point → PostMessage.

window_click(x: u32, y: u32) → { status }
  Прямий клік по координатах (без реєстру).

window_type(text: str) → { status }
  Введення тексту в активне поле.

window_scroll(clicks: i32, x?: u32, y?: u32) → { status }
  Скролл. Позитивне = вгору, негативне = вниз.
  x,y — точка скролу (default: центр вікна).

press_key(key: str) → { status }
  Натискання клавіші: "Enter", "Escape", "Tab", "F5" тощо.

wait_for_element(query: str, timeout_ms?: u32) → { found, id?, coordinates? }
  Чекати поки елемент з текстом query з'явиться на екрані.
  Корисно після навігації або відкриття діалогу.

> #### 🔧 Розвилка: як реалізувати polling в wait_for_element
> Наїв: `loop { sleep(200ms); scan(); fuzzy_match(query) }` — але `scan()` важкий (OCR ~200ms).
> При timeout=5000ms: 25 повних сканів = 5 секунд OCR overhead.
>
> **Варіант A — підписатись на `first_frame` Notify з loop (обрано):**
> ```rust
> pub async fn wait_for_element(
>     &self, query: &str, timeout_ms: u32
> ) -> Result<WaitResult> {
>     let deadline = Instant::now() + Duration::from_millis(timeout_ms as u64);
>     let matcher  = SkimMatcherV2::default();
>
>     loop {
>         // Читаємо поточний DOM (вже відсканований фоновим scanner'ом)
>         let dom = self.dom.load();
>         let found = dom.elements.iter().find(|el| {
>             matcher.fuzzy_match(&el.text, query).map(|s| s > 60).unwrap_or(false)
>         });
>
>         if let Some(el) = found {
>             return Ok(WaitResult::Found { id: el.id, x: el.x, y: el.y });
>         }
>
>         if Instant::now() >= deadline {
>             return Ok(WaitResult::Timeout);
>         }
>
>         // Чекаємо наступний кадр від background scanner — не опитуємо активно
>         tokio::time::timeout(
>             deadline - Instant::now(),
>             self.dom_updated.notified()   // Notify що тригериться після кожного store()
>         ).await.ok();  // timeout або notify — обидва варіанти OK
>     }
> }
> ```
> Ключ: `dom_updated: Arc<Notify>` — scanner повідомляє після кожного `dom.store()`.
> `wait_for_element` не сканує сам — просто чекає наступного готового кадру.
> CPU під час wait: ~0% (tokio async sleep).
>
> **Варіант B — форсований scan при wait_for_element (підвищити FPS до max):**
> ```rust
> // Сигналізуємо scanner підвищити FPS поки хтось чекає
> self.force_scan.store(true, Ordering::SeqCst);
> // ... wait loop ...
> self.force_scan.store(false, Ordering::SeqCst);
> ```
> Scanner читає `force_scan` і ігнорує adaptive FPS → сканує максимально швидко.
> Корисно якщо потрібна швидка реакція (< 100ms). Вища CPU вартість.
>
> **Проблема false positive:** fuzzy match score > 60 може спрацювати на інший елемент.
> "Зберегти" знайде "Скасувати" (score=65 через спільні символи).
> Рішення: `min_score = 75` для `wait_for_element` (суворіше ніж `search_and_click`).
> Опціональний параметр: `wait_for_element(query, min_score=75)`.

> #### 🔧 Нова фіча: `wait_for_disappear(query, timeout_ms)` — симетрична операція
> Після кліку "Видалити" потрібно почекати поки елемент зникне (діалог підтвердження закрився).
> Реалізація аналогічна: чекати поки `fuzzy_match` НЕ знаходить елемент.
> ```rust
> // Те саме але логіка інвертована
> if found.is_none() { return Ok(WaitResult::Disappeared); }
> ```
> Додати в MCP API. Use case: `click_element(del_btn)` → `wait_for_disappear("Видалити", 3000)`
> → впевнились що діалог закрився → далі.
```

### 7.4 AI Vision fallback

```
screenshot_region(region?: str) → { image: "data:image/png;base64,..." }
  Скріншот поточного вікна (або регіону з профілю) без анотацій.
  Для агента: подивитись очима на 3D вьюпорт, нечитаємий UI тощо.
```

### 7.5 SolidWorks-specific (Level 1 API)

```
sw_open_document(path: str) → { status }
sw_save_document() → { status }
sw_close_document(save?: bool) → { status }
sw_rebuild() → { status, warnings: [str] }
sw_get_mass_properties() → { mass_kg, volume_m3, cog_xyz }
sw_set_dimension(name: str, value: f64, unit?: str) → { status }
sw_export(path: str, format: "STL"|"STEP"|"PDF"|"DXF") → { status }
sw_run_macro(path: str) → { status, output }
sw_get_feature_names() → [ str ]
sw_suppress_feature(name: str) → { status }
sw_unsuppress_feature(name: str) → { status }
```

### 7.6 COMSOL-specific (Level 1 API)

```
comsol_load_model(path: str) → { status, model_name }
comsol_save_model(path?: str) → { status }
comsol_set_parameter(name: str, value: str) → { status }
comsol_get_parameter(name: str) → { value, unit }
comsol_solve(study?: str) → { status, time_s }
comsol_get_result(expression: str, unit: str) → { values: [[f64]] }
comsol_export_data(path: str, format: "CSV"|"VTK"|"TXT") → { status }
comsol_get_convergence() → { converged: bool, iterations: u32, residual: f64 }
comsol_list_parameters() → [ { name, value, unit, description } ]
```

---

## 8. config.toml

```toml
[tesseract]
exe_path    = "C:\\Program Files\\Tesseract-OCR\\tesseract.exe"
tessdata    = "C:\\Program Files\\Tesseract-OCR\\tessdata"
languages   = "rus+eng"

[gpu]
preferred_backend = "vulkan"    # "vulkan" | "dx12" | "auto"
power_preference  = "high"      # "high" | "low"

[scanner]
idle_fps       = 1.0
active_fps     = 10.0
motion_threshold_pct = 0.5     # % пікселів зміни для switc до active_fps

[merger]
min_text_chars  = 3
min_box_w       = 20
min_box_h       = 10
min_ocr_conf    = 65.0
merge_y_delta   = 8
merge_x_gap     = 25

[som]
default_scale        = 0.4      # 40% від оригінального розміру
default_max_elements = 80
border_width_px      = 3
fill_alpha           = 0.28

[python]
executable = "python"           # або абсолютний шлях

[profiles_dir]
path = "profiles"               # відносно виконуваного файлу
```

---

## 9. Health Check при старті

При запуску сервер перевіряє всі залежності і виводить чіткі інструкції якщо щось відсутнє:

```
[udesktop-mcp] Starting health check...
  ✓ GPU: AMD Radeon RX 6600 (Vulkan)
  ✓ Tesseract 5.3.3: rus+eng loaded
  ✓ Python 3.11.9: mph=1.3.0, pywinauto=0.6.8
  ✓ Profiles loaded: google_ads, solidworks, comsol, autocad, generic
  ✓ Windows UI Automation: available
  ✓ Java Access Bridge: enabled
  ✓ DXGI capture: Windows 10 Build 17134 ✓

[udesktop-mcp] All checks passed. MCP server ready on stdio.
```

Якщо Tesseract відсутній:
```
  ✗ Tesseract not found at C:\Program Files\Tesseract-OCR\tesseract.exe
    Fix: winget install tesseract-ocr.tesseract
         Add to PATH або вкажи TESSERACT_PATH в config.toml
```

> #### 🔧 main.rs — порядок ініціалізації має значення
> При кодуванні `main.rs` виявилось що порядок init компонентів критичний:
> `GpuContext::new()` — async, потрібен tokio runtime.
> `OcrEngine::new()` — sync, але займає ~500ms (Tesseract init).
> `KnowledgeMap::new()` — відкриває SQLite, потрібна наявність директорії.
> `rmcp server` — стартує stdio loop, блокує main task.
>
> **Правильний порядок ініціалізації:**
> ```rust
> #[tokio::main]
> async fn main() -> Result<()> {
>     // 1. Логування — першим (щоб всі наступні кроки логувались)
>     init_tracing();
>
>     // 2. Config — до всього (GPU, OCR, profiles залежать від шляхів)
>     let config = Config::load("config.toml")?;
>
>     // 3. Health check — паралельно де можливо
>     let (gpu, ocr_ok, python_ok) = tokio::join!(
>         GpuContext::new(&config.gpu),
>         check_tesseract(&config.tesseract),
>         check_python(&config.python),
>     );
>     let gpu = gpu?;
>     // Виводимо health check summary
>     print_health_summary(&gpu, ocr_ok, python_ok, &config);
>
>     // 4. Синхронні ресурси — після health check
>     let ocr      = Arc::new(tokio::sync::Mutex::new(OcrEngine::new(&config.tesseract)?));
>     let km       = Arc::new(KnowledgeMap::new(&config.data_dir.join("knowledge.db"))?);
>     let bug_mem  = Arc::new(BugMemory::new(&config.data_dir.join("bugs.db"))?);
>     let profiles = ProfileRouter::load(&config.profiles_dir)?;
>     let dom_mgr  = Arc::new(DomManager::new());
>     let ctrl     = Arc::new(Controller);
>
>     // 5. AppState — збираємо все разом
>     let state = Arc::new(AppState {
>         gpu: Arc::new(gpu), ocr, knowledge_map: km,
>         bug_memory: bug_mem, profiles, dom_manager: dom_mgr,
>         controller: ctrl, scanner_started: AtomicBool::new(false),
>     });
>
>     // 6. MCP server — останнім, займає event loop назавжди
>     let server = UDesktopServer { state };
>     server.serve(stdio()).await?;
>     Ok(())
> }
> ```

> #### 🔧 Graceful shutdown: Ctrl+C під час активного сканування
> Якщо сервер отримує SIGINT під час GPU render — wgpu може залишити незвільнені ресурси.
> Windows не крешиться, але при наступному запуску GPU device може бути в dirty state.
>
> **Рішення — `tokio::signal` + CancellationToken:**
> ```rust
> use tokio_util::sync::CancellationToken;
>
> let shutdown = CancellationToken::new();
>
> // В main: слухаємо Ctrl+C
> let shutdown_clone = shutdown.clone();
> tokio::spawn(async move {
>     tokio::signal::ctrl_c().await.unwrap();
>     tracing::info!("Shutdown signal received, stopping scanner...");
>     shutdown_clone.cancel();
> });
>
> // В DomManager scanner loop:
> loop {
>     tokio::select! {
>         _ = shutdown.cancelled() => {
>             tracing::info!("Scanner stopped.");
>             break;
>         }
>         _ = tokio::time::sleep(frame_interval) => {
>             // ... звичайний scan
>         }
>     }
> }
>
> // wgpu device Drop відбувається коректно після виходу з scope
> ```
> `CancellationToken` з `tokio-util` — стандартний патерн для graceful shutdown в tokio.
> `cargo add tokio-util --features sync`

---

## 10. Порядок розробки (з оцінками часу)

### Тиждень 1 — Фундамент (все без GPU)

| # | Модуль | Що робить | Дні | Ключові розвилки |
|---|--------|-----------|-----|-----------------|
| 1 | `Cargo.toml` + `config.toml` | toolchain, структура | 0.5 | — |
| 2 | `capture/dxgi.rs` | DXGI через windows-capture + mpsc channel | 1 | §5.1 Варіант A vs B |
| 3 | `controller/mod.rs` | click/type/scroll Win32 | 1 | §5.11 sync→async, WM_CHAR vs SendInput |
| 4 | `detection/ocr.rs` | Tesseract: leptess або subprocess | 1 | §2.1 Варіант A vs B |
| 5 | `detection/merger.rs` | noise filter + merge + whitelist + adaptive Y-delta | 1.5 | §5.6 три варіанти |
| 6 | `registry/mod.rs` | ElementRegistry з monotonic frame_id | 1 | §5.11 frame_id collision |
| 7 | `bug_memory/mod.rs` | SQLite bugs + FTS5 + spawn_blocking | 1 | §12.3 Варіант A/B/C |
| 8 | `server.rs` (заглушки) | rmcp ServerHandler trait | 0.5 | §5.11 Варіант A vs B |
| 9 | `main.rs` | init order + graceful shutdown CancellationToken | 0.5 | §9 shutdown |

**Результат тижня 1:** Claude Desktop підключається, `get_ui_tree()`, `search_and_click()`, `report_bug()` вже працюють без GPU. OCR через subprocess fallback.

### Тиждень 2 — GPU Pipeline

| # | Модуль | Що робить | Дні | Ключові розвилки |
|---|--------|-----------|-----|-----------------|
| 10 | `gpu/pipeline.rs` | wgpu + enumerate adapters (AMD explicit) | 1 | §5.2 multi-GPU select |
| 11 | `gpu/preprocess.rs` | BGRA→gray WGSL + calibrated OCR conf | 1 | §5.11 OCR кирилиця |
| 12 | `gpu/motion.rs` | frame diff шейдер + force_scan flag | 1 | §7.3 wait_for_element |
| 13 | `visual_dom/mod.rs` | scanner + Notify first_frame + dom_updated | 2 | §5.10 перший кадр |

**Результат тижня 2:** фоновий скан, GPU preprocessing, `wait_for_element` без polling overhead.

### Тиждень 3 — SoM карта

| # | Модуль | Що робить | Дні | Ключові розвилки |
|---|--------|-----------|-----|-----------------|
| 14 | `gpu/overlay.rs` | render pipeline, кольорові рамки WGSL | 2 | — |
| 15 | `gpu/resize.rs` | bilinear downscale шейдер | 1 | — |
| 16 | `registry/som.rs` | PNG + multi-digit bitmaps scale=2 + min_size filter | 1.5 | §5.9 Варіант A/B/C |
| 17 | `server.rs` | `get_annotated_map` + wait_ready=true | 1 | §5.10 Варіант A/C |

**Результат тижня 3:** `get_annotated_map()` повертає PNG, числа до 99, дрібні елементи приховані з лічильником.

### Тиждень 4 — App Profiles + UIA + Native API

| # | Модуль | Що робить | Дні | Ключові розвилки |
|---|--------|-----------|-----|-----------------|
| 18 | `profile/` | JSON schema + validator + DPI warning | 1 | §6.2 DPI regions |
| 19 | `detection/uia.rs` | UIA + screen→window coords + max_depth + timeout | 2 | §5.10b всі варіанти |
| 20 | `adapters/solidworks.rs` | COM IDispatch | 1.5 | — |
| 21 | `bridges/comsol_bridge.py` | mph API | 1 | — |
| 22 | `bind_to_window` | regex + process_name + retry timeout | 0.5 | §7.1 Варіант A/B/C |

**Результат тижня 4:** `sw_open_document()`, `comsol_solve()`, UIA+OCR злиття в одному просторі координат.

### Тиждень 5 — Knowledge Map + Полірування

| # | Задача | Дні | Ключові розвилки |
|---|--------|-----|-----------------|
| 23 | `knowledge_map/mod.rs` + SQLite cache + WAL | 2 | §13.6 N+1 → batch + cache |
| 24 | `find_playbook` з goal normalizer + FTS5 fallback | 1 | §13.5 Варіант A+C |
| 25 | `get_context_cascade` MCP tool | 0.5 | §13.6 |
| 26 | `wait_for_element` + `wait_for_disappear` | 0.5 | §7.3 Варіант A |
| 27 | JAB bridge для COMSOL діалогів | 1 | — |
| 28 | `screenshot_region()` AI Vision fallback | 0.5 | — |
| 29 | Тести на реальних застосунках (Google Ads + SolidWorks) | 2 | — |

**Загальний час:** ~5 тижнів до повного MVP. Після тижня 1 — вже корисно для Google Ads.

---

## 11. Відомі обмеження і плани обходу

| Обмеження | Причина | Обхід |
|-----------|---------|-------|
| SolidWorks 3D вьюпорт — тільки AI Vision | OpenGL рендер, OCR не читає геометрію | `screenshot_region("viewport_3d")` → агент дивиться очима |
| COMSOL Java діалоги — JAB, не UIA | Java Swing не підтримує UIA | `jab_bridge.py` через pywinauto |
| Chrome Hardware Acceleration + PrintWindow = чорний екран | OpenGL/GPU rendering | DXGI вирішує повністю |
| Плашки що зсувають UI (досвід v2) | Динамічний layout | frame_id + mark_stale після кліку |
| OCR фрагментація слів | Tesseract розбиває | merger.rs (злиття по Y+X) |
| Одиночні символи-шум | Tesseract хибні спрацювання | noise filter (< 3 chars) |
| WM_MOUSEWHEEL потребує screen coords | Win32 API специфіка | ClientToScreen (з v2) |

---

## 12. Bug Memory System — контекстна база знань про помилки

### 12.1 Концепція

LLM-агент при роботі зустрічає баги: плашки що зсувають UI, елементи що зникають, OCR що читає неправильно, кліки що не спрацьовують. Замість того щоб кожен раз починати з нуля — агент **записує** баг у базу знань з прив'язкою до конкретного місця в UI-дереві, і **отримує попередження** перед повторним виконанням тієї ж дії в тому ж місці.

**Ключова ідея:** локація зберігається не як пікселі, а як **ієрархічний шлях** (аналог breadcrumb/dropdown дерева):

```
["google_ads", "Кампанії", "Групи оголошень", "btn:Редагувати"]
["solidworks", "Part1.sldprt", "FeatureManager", "Sketch1 > Smart Dimension"]
["comsol", "Model Builder", "Geometry 1", "Rectangle 1"]
["chrome", "elektronom.com.ua", "/catalog/dreli/", "filter:Бренд", "option:Bosch"]
```

### 12.2 Структури даних

```rust
// src/bug_memory/mod.rs

use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
#[serde(rename_all = "snake_case")]
pub enum BugSeverity {
    /// LLM знає, але дія не блокується
    Ignore,
    /// LLM отримує попередження перед дією — "відомо що тут є проблема"
    Warn,
    /// LLM зобов'язаний застосувати resolution або не виконувати дію
    Block,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct BugEntry {
    pub id:          String,              // UUID
    /// Ієрархічний шлях: ["app", "вікно", "панель", "елемент"]
    pub path:        Vec<String>,
    /// Нормалізований шлях для full-text search (lowercase, без спецсимволів)
    pub path_search: String,
    /// Дія що спричинила баг: "click", "type", "scroll", "navigate", "wait"
    pub action:      String,
    /// Опис що пішло не так
    pub description: String,
    pub severity:    BugSeverity,
    /// Як вирішити: "scroll_first", "retry_after_500ms", "use_keyboard", ...
    pub resolution:  Option<String>,
    /// Скільки разів зустрічали (автоінкремент)
    pub hit_count:   u32,
    pub first_seen:  DateTime<Utc>,
    pub last_seen:   DateTime<Utc>,
    pub resolved:    bool,
}

impl BugEntry {
    pub fn severity_label(&self) -> &'static str {
        match self.severity {
            BugSeverity::Ignore => "ℹ️",
            BugSeverity::Warn   => "⚠️",
            BugSeverity::Block  => "🚫",
        }
    }

    /// Коротке попередження для LLM
    pub fn to_warning(&self) -> String {
        let res = self.resolution.as_deref()
            .map(|r| format!(" → {r}"))
            .unwrap_or_default();
        format!(
            "{} [known issue x{}] {}{res}",
            self.severity_label(), self.hit_count, self.description
        )
    }
}
```

### 12.3 Зберігання: SQLite + FTS5

SQLite-файл `bugs.db` поряд з виконуваним файлом. Без зовнішніх сервісів.

```sql
-- Основна таблиця
CREATE TABLE IF NOT EXISTS bugs (
    id           TEXT PRIMARY KEY,
    path_json    TEXT NOT NULL,        -- JSON масив: ["google_ads","Кампанії","btn:Edit"]
    path_search  TEXT NOT NULL,        -- "google_ads кампанії btn edit" (lowercase FTS)
    action       TEXT NOT NULL,        -- "click" | "type" | "scroll" | "navigate"
    description  TEXT NOT NULL,
    severity     TEXT NOT NULL DEFAULT 'warn',
    resolution   TEXT,
    hit_count    INTEGER DEFAULT 1,
    first_seen   TEXT NOT NULL,
    last_seen    TEXT NOT NULL,
    resolved     INTEGER DEFAULT 0
);

-- Full-text search по шляху і опису
CREATE VIRTUAL TABLE IF NOT EXISTS bugs_fts USING fts5(
    path_search,
    description,
    action,
    content = bugs,
    content_rowid = rowid
);

-- Тригери для синхронізації FTS
CREATE TRIGGER bugs_ai AFTER INSERT ON bugs BEGIN
    INSERT INTO bugs_fts(rowid, path_search, description, action)
    VALUES (new.rowid, new.path_search, new.description, new.action);
END;
CREATE TRIGGER bugs_au AFTER UPDATE ON bugs BEGIN
    INSERT INTO bugs_fts(bugs_fts, rowid, path_search, description, action)
    VALUES ('delete', old.rowid, old.path_search, old.description, old.action);
    INSERT INTO bugs_fts(rowid, path_search, description, action)
    VALUES (new.rowid, new.path_search, new.description, new.action);
END;
```

**Пошук:** точний match по `path_json` для відомих шляхів + FTS5 `MATCH` для нечіткого (кирилиця, опечатки, частковий шлях).

```rust
impl BugMemory {
    /// Запит за точним шляхом (або частковим через FTS)
    pub fn query(&self, path: &[String], action: Option<&str>) -> Vec<BugEntry> {
        let path_json = serde_json::to_string(path).unwrap();
        let path_search = normalize_path(path);

        // 1. Точний match
        let exact = self.db.query_exact(&path_json, action);

        // 2. Якщо точних нема — FTS fallback
        let fts = if exact.is_empty() {
            self.db.query_fts(&path_search, action)
        } else {
            vec![]
        };

        let mut results = [exact, fts].concat();
        results.retain(|b| !b.resolved);
        results.sort_by(|a, b| b.hit_count.cmp(&a.hit_count));
        results
    }

    /// Нормалізація шляху для FTS (lowercase, кирилиця збережена)
    fn normalize_path(path: &[String]) -> String {
        path.iter()
            .map(|s| s.to_lowercase()
                .replace([':', '/', '\\', '.', '-'], " ")
                .split_whitespace()
                .collect::<Vec<_>>()
                .join(" "))
            .collect::<Vec<_>>()
            .join(" ")
    }
}
```

> #### 🐛 Проблема: rusqlite sync в async tokio context
> `rusqlite::Connection` не є `Send + Sync` і не можна використовувати напряму
> в `async fn` tokio хендлерів. `connection.query_row()` блокує tokio-потік.
>
> **Варіант A — `tokio::task::spawn_blocking` (обрано, без нових crates):**
> ```rust
> // BugMemory зберігає Connection в Arc<Mutex<Connection>> (parking_lot)
> pub struct BugMemory { conn: Arc<parking_lot::Mutex<rusqlite::Connection>> }
>
> impl BugMemory {
>     pub async fn query(&self, path: &[String], action: Option<&str>) -> Vec<BugEntry> {
>         let conn = Arc::clone(&self.conn);
>         let path = path.to_vec();
>         let action = action.map(String::from);
>         tokio::task::spawn_blocking(move || {
>             let c = conn.lock();
>             // синхронний код rusqlite тут безпечно
>             do_query_sync(&c, &path, action.as_deref())
>         }).await.unwrap_or_default()
>     }
> }
> ```
> Один `spawn_blocking` = один thread pool worker. SQLite запит < 1мс → overhead мінімальний.
>
> **Варіант B — `tokio-rusqlite` crate (async wrapper):**
> ```toml
> tokio-rusqlite = "0.5"
> ```
> ```rust
> let conn = tokio_rusqlite::Connection::open("bugs.db").await?;
> conn.call(|c| { /* sync code */ Ok(result) }).await?
> ```
> Чистіше, але додатковий crate. Вибрати якщо `spawn_blocking` повторюється > 5 разів.
>
> **Варіант C — окремий async task для SQLite (actor pattern):**
> Один task з `mpsc::Receiver<DbRequest>` + sync rusqlite всередині.
> Максимальна ізоляція, але складніше — виправдано тільки при > 50 queries/sec.
>
> **Висновок:** Варіант A для старту. Якщо spawn_blocking стає шаблоном → мігрувати на B.

### 12.4 Auto-query перед кожною дією

В `server.rs`, перед виконанням `click_element`, `type_in_element`, `window_click`:

```rust
// Збираємо поточний шлях з контексту: [app_profile, window_title, element_text]
let path = context.build_action_path(element_text);
let known_bugs = state.bug_memory.query(&path, Some("click"));

let warnings: Vec<String> = known_bugs.iter()
    .map(|b| b.to_warning())
    .collect();

// Якщо є Block-баги — повертаємо помилку з resolution
if known_bugs.iter().any(|b| b.severity == BugSeverity::Block && b.resolution.is_some()) {
    return Err(format!(
        "Action blocked by known bug. Resolution: {}",
        known_bugs[0].resolution.as_deref().unwrap()
    ));
}

// Виконуємо дію, warnings додаємо до відповіді
let result = perform_click(...)?;
Ok(json!({ "status": "ok", "warnings": warnings, ...result }))
```

LLM бачить у відповіді:
```json
{
  "status": "ok",
  "clicked": "btn:Зберегти",
  "coordinates": [842, 354],
  "warnings": [
    "⚠️ [known issue x3] Плашка 'Встановіть додаток' зсуває елементи → scroll_to_element first"
  ]
}
```

### 12.5 MCP інструменти

```
report_bug(
  path:        [str],   // ["google_ads","Кампанії","btn:Зберегти"]
  action:      str,     // "click" | "type" | "scroll" | "navigate"
  description: str,     // опис що пішло не так
  severity?:   str,     // "ignore"|"warn"|"block" (default: "warn")
  resolution?: str      // як вирішувати: "scroll_first", "retry_500ms", ...
) → { bug_id: str, message: str }
  Записати нову проблему. Якщо такий path+action вже є — інкрементує hit_count.

query_bugs(
  path:    [str],
  action?: str
) → [ { id, path, action, description, severity, resolution, hit_count, resolved } ]
  Всі відомі проблеми в цьому місці UI. Використовується агентом перед складними діями.

mark_bug_resolved(
  bug_id:      str,
  resolution?: str    // фінальне рішення що спрацювало
) → { status }
  Позначити баг як вирішений. Більше не показується в попередженнях.

list_bugs(
  app_profile?: str,    // фільтр по першому рівню шляху: "google_ads"
  severity?:    str,    // "warn" | "block"
  resolved?:    bool    // default: false
) → [ BugEntry ]
  Переглянути всю базу. Корисно для дебагу або звіту.

get_bug_summary() → {
  total: u32,
  unresolved: u32,
  top_locations: [ { path: [str], hit_count: u32, last_bug: str } ]
}
  Топ проблемних місць по hit_count. Показує де найбільше болить.
```

### 12.6 Приклад реального сценарію (Google Ads)

**Перший прохід — агент натикається на баг:**
```
→ click_element(12, frame_id=881)
← { status: "ok", warnings: [] }

→ get_annotated_map()  ← елементи зсунулись, нічого не збіглось

→ report_bug(
    path: ["google_ads", "Кампанії", "ad_groups_table", "btn:Редагувати групу"],
    action: "click",
    description: "Після кліку з'являється плашка 'Встановіть додаток Google Ads' яка зсуває всі елементи на 60px вниз",
    severity: "warn",
    resolution: "dismiss_banner_first"
  )
← { bug_id: "a3f2...", message: "Bug recorded." }
```

**Наступний прохід — агент отримує попередження автоматично:**
```
→ click_element(8, frame_id=1024)   ← той самий "btn:Редагувати групу"
← {
    "status": "ok",
    "warnings": ["⚠️ [known issue x1] Плашка зсуває елементи → dismiss_banner_first"]
  }
```

Агент бачить warning і спочатку відхиляє плашку — баг не відтворюється.

### 12.7 Cargo.toml — нові залежності

```toml
# Bug Memory + Knowledge Map — SQLite
# ВАРІАНТ A (обрано): rusqlite sync + tokio::task::spawn_blocking для async контексту
rusqlite    = { version = "0.31", features = ["bundled"] }  # SQLite вбудований
# ВАРІАНТ B (альтернатива): tokio-rusqlite — async wrapper, але додатковий crate
# tokio-rusqlite = "0.5"   # якщо spawn_blocking стає шаблонним кодом скрізь
uuid        = { version = "1", features = ["v4"] }
chrono      = { version = "0.4", features = ["serde"] }
```

`bundled` feature компілює SQLite разом з проектом — не потрібен зовнішній sqlite3.dll.

### 12.8 Порядок розробки — Bug Memory (Тиждень 1, День 7)

| # | Задача | ~час |
|---|--------|------|
| 1 | `src/bug_memory/mod.rs` — структури + rusqlite схема | 2 год |
| 2 | `BugMemory::query()` — точний + FTS пошук | 1 год |
| 3 | Інтеграція в `server.rs` — auto-query перед кліком | 1 год |
| 4 | MCP tools: `report_bug`, `query_bugs`, `mark_bug_resolved`, `list_bugs` | 2 год |

Разом: ~6 годин. Модуль самодостатній, не залежить від GPU pipeline.

---

## 13. UI Knowledge Map — LiDAR-подібна карта UI з двома режимами агента

### 13.1 Концепція: два режими замість одного

Система принципово змінює підхід агента залежно від того, чи знайомий маршрут:

```
╔══════════════════════════════════════════════════════════════════╗
║  EXPLORE MODE (перший прохід)          EXECUTE MODE (повторний) ║
║  ────────────────────────────          ────────────────────────  ║
║  get_annotated_map() → 80 ел.          get_playbook(path, goal)  ║
║  LLM досліджує, думає, пробує          LLM читає готовий план    ║
║  record_node() при кожному кроці       виконує команди по списку ║
║  ~400 токенів на скан                  ~40 токенів на виконання  ║
║  Результат: PathNode в базі            Результат: задача зроблена║
╚══════════════════════════════════════════════════════════════════╝
```

**Аналогія:** LIDAR-сканер будує 3D-карту при першому проїзді → автопілот використовує готову карту при кожному наступному проїзді тим самим маршрутом.

### 13.2 PathNode — вузол карти

```rust
// src/knowledge_map/mod.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PathNode {
    /// Повний шлях до цього вузла
    pub path: Vec<String>,
    /// Дата першого і останнього дослідження
    pub first_explored: DateTime<Utc>,
    pub last_visited:   DateTime<Utc>,
    pub visit_count:    u32,

    /// Елементи що стабільно присутні в цьому місці
    pub stable_elements: Vec<KnownElement>,

    /// Відомі баги і кочки (з §12 BugMemory — cross-ref)
    pub bug_ids: Vec<String>,

    /// Готові плейбуки для конкретних цілей
    pub playbooks: Vec<ActionPlaybook>,

    /// Що MCP сервер надсилає в цьому місці (очікувані відповіді)
    pub expected_responses: Vec<ExpectedMcpResponse>,

    /// Чи потребує оновлення (сторінка змінилась з останнього візиту)
    pub stale: bool,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct KnownElement {
    pub label:    String,    // "btn:Зберегти", "input:Ставка", "dropdown:Стратегія"
    pub el_type:  String,    // button, input, dropdown, checkbox, link
    pub stable:   bool,      // завжди присутній vs умовний
    pub notes:    Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ActionPlaybook {
    /// Мета: "змінити ставку", "додати мінус-слово", "відхилити плашку"
    pub goal:            String,
    /// Послідовність MCP команд з параметрами
    pub commands:        Vec<PlaybookCommand>,
    /// Що очікуємо побачити після виконання (для верифікації)
    pub expected_result: String,
    /// Скільки разів успішно виконано
    pub success_count:   u32,
    pub last_used:       DateTime<Utc>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PlaybookCommand {
    pub tool:   String,                            // "click_element", "type_in_element", "press_key"
    pub params: serde_json::Value,                 // { "query": "btn:Зберегти" }
    pub wait_ms: Option<u32>,                      // затримка після команди
    pub verify:  Option<String>,                   // що перевірити після виконання
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ExpectedMcpResponse {
    /// При якій дії цей паттерн відповіді
    pub trigger_action: String,
    /// Що сервер надішле (ключові поля відповіді)
    pub response_shape: serde_json::Value,
    pub notes: Option<String>,
}
```

### 13.3 Схема SQLite для Knowledge Map

```sql
-- PathNode — вузли карти
CREATE TABLE IF NOT EXISTS path_nodes (
    id           TEXT PRIMARY KEY,
    path_json    TEXT NOT NULL UNIQUE,    -- ["google_ads","Кампанії","ad_groups_table"]
    path_search  TEXT NOT NULL,           -- для FTS
    first_explored TEXT NOT NULL,
    last_visited   TEXT NOT NULL,
    visit_count  INTEGER DEFAULT 1,
    stale        INTEGER DEFAULT 0
);

-- Відомі елементи вузла
CREATE TABLE IF NOT EXISTS node_elements (
    id        TEXT PRIMARY KEY,
    node_id   TEXT REFERENCES path_nodes(id),
    label     TEXT NOT NULL,
    el_type   TEXT NOT NULL,
    stable    INTEGER DEFAULT 1,
    notes     TEXT
);

-- Плейбуки
CREATE TABLE IF NOT EXISTS playbooks (
    id              TEXT PRIMARY KEY,
    node_id         TEXT REFERENCES path_nodes(id),
    goal            TEXT NOT NULL,
    commands_json   TEXT NOT NULL,    -- JSON масив PlaybookCommand
    expected_result TEXT NOT NULL,
    success_count   INTEGER DEFAULT 0,
    last_used       TEXT
);

-- FTS по шляху і цілях плейбуків
CREATE VIRTUAL TABLE IF NOT EXISTS knowledge_fts USING fts5(
    path_search, goal,
    content = path_nodes, content_rowid = rowid
);
```

### 13.4 MCP інструменти Knowledge Map

**Запис під час Explore Mode:**

```
record_node(
  path:     [str],          // поточний маршрут
  elements: [{label, type, stable?, notes?}],  // що бачимо
  notes?:   str             // довільний коментар
) → { node_id, is_new: bool }
  Зберегти знання про це місце. Якщо вузол вже є — оновити last_visited.

record_playbook(
  path:            [str],
  goal:            str,     // "change_bid", "dismiss_banner", "add_negative_keyword"
  commands:        [{tool, params, wait_ms?, verify?}],
  expected_result: str      // "Toast 'Зміни збережено' з'явився"
) → { playbook_id }
  Зберегти успішну послідовність команд для повторного використання.
```

**Читання в Execute Mode:**

```
get_node(
  path: [str]
) → {
  known: bool,
  node?: {
    stable_elements: [...],
    playbooks: [{ goal, commands, expected_result, success_count }],
    bugs: [{ description, severity, resolution }],
    visit_count: u32,
    last_visited: str
  }
}
  Основний інструмент Execute Mode. LLM дізнається: чи знайоме місце,
  які елементи очікувати, які плейбуки доступні, які баги обходити.

find_playbook(
  path:   [str],
  goal:   str         // "change bid" → fuzzy match по goal
) → {
  found:   bool,
  playbook?: ActionPlaybook,
  confidence: f32     // 0.0–1.0 наскільки близький match
}
  Пошук плейбуку за метою. Fuzzy match: "змінити ставку" знайде "change_bid".

> #### 🔧 Розвилка: як реалізувати fuzzy match для goal (кирилиця + англ.)
> Проблема: "змінити ставку" (UA) і "change_bid" (EN) — різні мови, fuzzy-matcher
> (SkimMatcherV2) шукає по символах, не по смислу. Крос-мовний match не дасть результату.
>
> **Варіант A — нормалізований словник синонімів (обрано):**
> ```rust
> // src/knowledge_map/goal_normalizer.rs
> const GOAL_SYNONYMS: &[(&str, &[&str])] = &[
>     ("change_bid",      &["змінити ставку", "change bid", "ставка", "bid", "ставку"]),
>     ("dismiss_banner",  &["відхилити плашку", "закрити банер", "dismiss banner", "close popup"]),
>     ("add_negative_kw", &["мінус-слово", "negative keyword", "мінус слово", "мінус"]),
>     ("save_changes",    &["зберегти", "save", "зберегти зміни", "save changes"]),
>     ("navigate_to",     &["перейти", "navigate", "відкрити", "open", "перейти до"]),
> ];
>
> pub fn normalize_goal(input: &str) -> Option<&'static str> {
>     let lower = input.to_lowercase();
>     for (canonical, synonyms) in GOAL_SYNONYMS {
>         if synonyms.iter().any(|s| lower.contains(s)) {
>             return Some(canonical);
>         }
>     }
>     None
> }
> ```
> При `record_playbook` goal нормалізується перед збереженням.
> При `find_playbook` вхідний goal теж нормалізується → точний match.
> Словник розширюється при записі нових плейбуків.
>
> **Варіант B — SkimMatcherV2 напряму (тільки для однієї мови):**
> ```rust
> let matcher = SkimMatcherV2::default();
> playbooks.iter()
>     .filter_map(|p| matcher.fuzzy_match(&p.goal, query).map(|score| (score, p)))
>     .max_by_key(|(s, _)| *s)
>     .filter(|(score, _)| *score > 50)
>     .map(|(score, p)| (p, score as f32 / 100.0))
> ```
> Працює якщо goal і query в одній мові. Якщо база записана EN а запит UA — не знайде.
>
> **Варіант C — FTS5 по goal полю в SQLite:**
> SQLite FTS5 підтримує кирилицю. `SELECT * FROM playbooks WHERE goal MATCH 'ставк*'`.
> Дає prefix-search ("ставк" знайде "ставку", "ставкою"). Але не cross-language.
>
> **Рекомендація:** Варіант A (словник) + Варіант C (FTS5) як fallback:
> нормалізований canonical → точний match; якщо не знайдено → FTS5 по оригінальному goal.
> Словник синонімів зберігати в `goals_vocab.json` (редагується без перекомпіляції).

mark_playbook_success(playbook_id: str) → { success_count }
  Після успішного виконання — інкрементує success_count.
  Плейбуки з вищим success_count мають пріоритет при пошуку.

mark_node_stale(path: [str]) → { status }
  Позначити що вузол потребує переогляду (після оновлення інтерфейсу).
```

### 13.5 Логіка вибору режиму агентом

Агент САМ вирішує режим на початку задачі на основі `get_node()`:

```
Агент отримує задачу: "змінити ставку для групи 'Дрилі Bosch' на 15 грн"

→ get_node(["google_ads", "Кампанії", "Групи оголошень"])
← { known: true, visit_count: 7, playbooks: [{ goal: "change_bid", commands: [...] }] }

✓ EXECUTE MODE: знайомий маршрут + є плейбук для цієї цілі
  → find_playbook(path, goal="change bid")  
  → виконати commands[0..n] по списку
  → перевірити expected_result
  → mark_playbook_success()
  Токени: ~40 (запит плейбуку) + ~60 (виконання 4 команд) = ~100 токенів

vs.

→ get_node(["google_ads", "Кампанії", "Групи оголошень"])
← { known: false }

✗ EXPLORE MODE: нове місце
  → get_annotated_map()  ← 400 токенів
  → досліджуємо, пробуємо, записуємо record_node() + record_playbook()
  Токени: ~400 (карта) + ~200 (міркування) + ~100 (записи) = ~700 токенів
  Але наступного разу це місце коштує лише ~100 токенів
```

### 13.6 Каскадне розкриття дерева (dropdown логіка)

Перед виконанням задачі агент розкриває дерево **зверху вниз**, читаючи баги і плейбуки на кожному рівні:

```
get_node(["google_ads"])                          → глобальні баги Google Ads
get_node(["google_ads", "Кампанії"])              → баги на рівні кампаній  
get_node(["google_ads", "Кампанії", "ad_groups"]) → баги таблиці груп
get_node([..., "ad_groups", "btn:Редагувати"])    → баги кнопки редагування
```

Агент акумулює всі баги і плейбуки з усіх рівнів ієрархії — як розкриття dropdown-меню до потрібного пункту.

**Реалізація в `get_node_cascade()`:**
```rust
pub fn get_node_cascade(&self, path: &[String]) -> Vec<PathNode> {
    // Повертає вузли для кожного префіксу шляху
    (1..=path.len())
        .filter_map(|depth| self.get_node(&path[..depth]))
        .collect()
}
```

> #### 🐛 Проблема: cascade = N SQLite запитів (N = глибина шляху)
> Шлях з 4 рівнів → 4 окремих `SELECT * WHERE path_json = ?`.
> Кожен через `spawn_blocking` → 4 thread-pool dispatches.
> При глибині 6-7 (сайт з URL-деревом) → 7 запитів на кожен `get_context_cascade`.
>
> **Варіант A — один запит з `path_json LIKE` prefix (обрано):**
> ```rust
> pub fn get_node_cascade_batch(&self, path: &[String]) -> Vec<PathNode> {
>     // Генеруємо всі префікси одним запитом через SQL IN або LIKE
>     let prefixes: Vec<String> = (1..=path.len())
>         .map(|d| serde_json::to_string(&path[..d]).unwrap())
>         .collect();
>
>     // Один запит: WHERE path_json IN (?, ?, ?, ?)
>     let placeholders = prefixes.iter().map(|_| "?").collect::<Vec<_>>().join(",");
>     let sql = format!("SELECT * FROM path_nodes WHERE path_json IN ({}) AND NOT stale", placeholders);
>     // ... rusqlite query з params_from_iter(&prefixes)
> }
> ```
> Один DB round-trip замість N. На практиці N=4, різниця ~0.5ms — але принципово чистіше.
>
> **Варіант B — кеш вузлів в пам'яті (`HashMap<String, PathNode>`):**
> ```rust
> pub struct KnowledgeMap {
>     db:    SqliteDb,
>     cache: parking_lot::RwLock<HashMap<String, PathNode>>,  // path_json → node
> }
> // При старті: прогріваємо кеш з БД (всі non-stale вузли)
> // При read: cache.read() → O(1)
> // При write (record_node): оновлюємо і кеш і БД
> ```
> Cascade стає N HashMap lookup'ів — мікросекунди. Але пам'ять: 1000 вузлів × ~2KB = 2MB.
> Прийнятно. При restart кеш прогрівається за ~10ms.
>
> **Висновок:** Варіант B для production — кеш в пам'яті, SQLite для persistence.
> Варіант A як intermediate step (без кешу, але 1 запит).

> #### 🐛 Проблема: concurrent `record_node` під час Explore Mode
> LLM може викликати `record_node` двічі за швидку послідовність
> (explore кілька елементів підряд). Обидва виклики читають той самий шлях —
> перший не ще не записаний, другий теж вирішує "новий вузол" → duplicate INSERT → SQL error.
>
> **Рішення — upsert з `INSERT OR REPLACE` + merge логіка:**
> ```rust
> pub fn upsert_node(&self, path: &[String], new_elements: &[KnownElement]) -> Result<()> {
>     let path_json = serde_json::to_string(path)?;
>     let conn = self.conn.lock();
>
>     // Atomic upsert: якщо вузол є — merge елементи, якщо нема — insert
>     conn.execute("
>         INSERT INTO path_nodes (id, path_json, path_search, first_explored, last_visited, visit_count)
>         VALUES (?1, ?2, ?3, datetime('now'), datetime('now'), 1)
>         ON CONFLICT(path_json) DO UPDATE SET
>             last_visited = datetime('now'),
>             visit_count = visit_count + 1
>     ", params![Uuid::new_v4().to_string(), &path_json, normalize_path(path)])?;
>
>     // Елементи — insert with ignore (не дублювати однакові label+type)
>     for el in new_elements {
>         conn.execute("
>             INSERT OR IGNORE INTO node_elements (id, node_id, label, el_type, stable)
>             SELECT ?1, id, ?2, ?3, ?4 FROM path_nodes WHERE path_json = ?5
>         ", params![Uuid::new_v4().to_string(), &el.label, &el.el_type, el.stable, &path_json])?;
>     }
>     Ok(())
> }
> ```
> SQLite `ON CONFLICT` — атомарна операція, concurrent виклики безпечні без додаткових lock'ів
> (SQLite WAL mode забезпечує serialization записів).
> Додати: `PRAGMA journal_mode = WAL;` при відкритті DB.

MCP tool `get_context_cascade(path)` повертає все одним запитом:
```json
{
  "path": ["google_ads", "Кампанії", "ad_groups", "btn:Редагувати"],
  "cascade": [
    { "level": "google_ads",  "bugs": [...], "playbooks": [] },
    { "level": "Кампанії",    "bugs": [...], "playbooks": [] },
    { "level": "ad_groups",   "bugs": [{ "description": "Плашка зсуває елементи", "resolution": "dismiss_banner_first" }], "playbooks": [{ "goal": "change_bid", ... }] },
    { "level": "btn:Редагувати", "bugs": [], "playbooks": [] }
  ],
  "known_depth": 4,
  "recommended_mode": "execute"
}
```

Один виклик — і агент знає все про весь маршрут.

### 13.7 Зниження токенів: порівняльна таблиця

| Сценарій | Explore (перший раз) | Execute (відомий шлях) | Економія |
|----------|---------------------|----------------------|---------|
| Змінити ставку в Google Ads | ~700 токенів | ~100 токенів | 85% |
| Відкрити документ SolidWorks | ~400 токенів | ~60 токенів | 85% |
| Запустити симуляцію COMSOL | ~600 токенів | ~80 токенів | 87% |
| Навігація по сайту (5 кроків) | ~800 токенів | ~120 токенів | 85% |

**Ключовий ефект:** після 3-5 проходів по типових маршрутах база набита — більшість повсякденних задач виконується в Execute Mode за 1/10 токенів.

### 13.8 Порядок розробки (Тиждень 6 — нова)

| # | Задача | ~час |
|---|--------|------|
| 1 | `src/knowledge_map/mod.rs` — структури PathNode, ActionPlaybook | 2 год |
| 2 | SQLite схема + CRUD операції | 2 год |
| 3 | `get_node_cascade()` + `find_playbook()` з fuzzy match | 2 год |
| 4 | MCP tools: `record_node`, `record_playbook`, `get_node`, `find_playbook`, `get_context_cascade` | 3 год |
| 5 | Auto-detect режиму в `server.rs` (перевірка `get_node` перед `get_annotated_map`) | 1 год |

Разом: ~10 годин. Залежить від §12 BugMemory (bug_ids — cross-reference).

> **Архітектурна нотатка:** Knowledge Map + Bug Memory разом утворюють **Persistent UI Intelligence** — систему що розумніє з кожним сеансом роботи. Перші 5-10 сесій з новим застосунком — навчання. Далі — автопілот на знайомих маршрутах.

# omnidesk-mcp

Universal Windows Desktop Automation MCP Server.

Локальний MCP-сервер що дозволяє LLM-агенту керувати **будь-яким** Windows-застосунком —
від браузера до SolidWorks і COMSOL — через єдиний уніфікований інтерфейс.

## Що це

```
LLM агент
  → get_annotated_map()   ← PNG з підсвіченими елементами (Set-of-Marks)
  → click_element(7)      ← фоновий клік без захоплення миші
  → sw_open_document(path)← SolidWorks COM API напряму
```

Сервер сам вирішує: як захопити екран, де шукати елементи, як відправити клік.

## Ключові можливості

- **DXGI Desktop Duplication** — захоплює будь-який рендерер (OpenGL, DirectX, Java Swing)
- **Set-of-Marks (SoM)** — кольорові підсвічування елементів на PNG, ~400 токенів замість 2000
- **AMD Radeon GPU** — preprocessing і overlay рендеринг через wgpu/Vulkan (WGSL шейдери)
- **4 рівні стратегій** — Native API → UIA/JAB → Visual OCR → AI Vision fallback
- **Bug Memory** — SQLite база знань про баги прив'язана до ієрархічного UI-шляху
- **Knowledge Map** — Explore/Execute режими: перший прохід будує карту, повторний виконує по плейбуку (85% економія токенів)
- **Фоновий режим** — PostMessage Win32, користувач продовжує працювати за ПК

## Підтримувані застосунки

| Застосунок | Стратегія | Статус |
|------------|-----------|--------|
| Google Ads (Chrome) | DXGI + OCR + CDP input | Тиждень 1 |
| SolidWorks 2025 | COM API (ISldWorks) | Тиждень 4 |
| COMSOL Multiphysics | mph Python bridge | Тиждень 4 |
| AutoCAD | UIA + OCR | Тиждень 4 |
| Будь-який Win32/WPF | UIA + OCR | Тиждень 1 |

## Стек

- **Rust** — ядро сервера (rmcp, windows-rs, wgpu, leptess, arc-swap)
- **WGSL шейдери** — preprocess, motion_diff, overlay, resize
- **Python** — COMSOL mph bridge, Java Access Bridge
- **SQLite** — Bug Memory + Knowledge Map (bundled, без зовнішніх сервісів)

## Документація

- [`TZ_UNIVERSAL_MCP_v1.md`](TZ_UNIVERSAL_MCP_v1.md) — повне технічне завдання (2970 рядків)
  - §1–8: Архітектура, модулі, GPU шейдери, App Profiles
  - §9: Health check
  - §10: План розробки (5 тижнів)
  - §11: Відомі обмеження
  - §12: Bug Memory System
  - §13: UI Knowledge Map (Explore/Execute режими)
  - Вбудовані `> #### 🐛` / `> #### 🔧` — варіанти рішень з симуляції розробки

## Швидкий старт (після реалізації)

```toml
# claude_desktop_config.json
{
  "mcpServers": {
    "omnidesk": {
      "command": "D:\\omnidesk-mcp\\target\\release\\omnidesk-mcp.exe",
      "args": []
    }
  }
}
```

```
# Перший запуск
omnidesk-mcp.exe
→ [omnidesk] Starting health check...
→   ✓ GPU: AMD Radeon RX 6600 (Vulkan)
→   ✓ Tesseract 5.3.3: rus+eng
→   ✓ Profiles loaded: google_ads, solidworks, comsol
→ [omnidesk] Ready on stdio.
```

## Встановлення залежностей

```powershell
# Tesseract OCR
winget install tesseract-ocr.tesseract

# tessdata (rus+eng)
# Скачати з github.com/tesseract-ocr/tessdata → C:\Program Files\Tesseract-OCR\tessdata\

# Python bridges (опціонально — для COMSOL/JAB)
pip install mph pywinauto pywin32

# Vulkan runtime — встановлюється автоматично з драйвером AMD
```

## Статус

🚧 **В розробці** — архітектурне ТЗ готове, розробка за 5-тижневим планом.

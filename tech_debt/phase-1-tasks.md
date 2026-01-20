# Фаза 1. MVP: вертикальный срез (tray + popup + базовые метрики + polling)

**Цель:** собрать минимально рабочий продукт end-to-end: .NET sidecar + Tauri v2 UI + tray, чтобы показать базовые метрики 5h/weekly (weekly = rolling 7 days) и живое обновление.

**Результат:** приложение запускается на Windows/Linux, есть tray-иконка и popup; UI показывает базовые метрики (даже если из тестовых/упрощённых источников), есть автообновление 30–300s и ручной refresh с debounce 10s; sidecar сохраняет последние снимки в SQLite; реализован fallback для Linux DE (меню **Open** и `usagebar --show` из .NET CLI).

**Риски/зависимости:** lifecycle sidecar (spawn/kill/restart), стабильность IPC/HTTP; ограничения tray клика в Linux DE.

---

## Зависимости между задачами

```
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 1: Task 1, 2, 3 (каркас, контракты, БД)    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 2: Task 4, 5 (провайдер, rolling окна)     │
│  Зависит от: Task 2 (DTO)                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 3: Task 6, 7 (polling, HTTP API)           │
│  Зависит от: Task 3, 4                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          ▼                                       ▼
┌──────────────────────┐              ┌──────────────────────────┐
│  Task 8 (CLI)        │              │  Task 9, 10 (Tauri+tray) │
│  Зависит от: 6, 7    │              │  Зависит от: Task 1      │
└──────────────────────┘              └──────────────────────────┘
                                                  │
                                                  ▼
                              ┌─────────────────────────────────────┐
                              │  Task 11 (Vue UI)                   │
                              │  Зависит от: Task 7, 9, 10          │
                              └─────────────────────────────────────┘
                                                  │
                                                  ▼
                              ┌─────────────────────────────────────┐
                              │  Task 12 (Smoke-проверки)           │
                              │  Зависит от: все предыдущие         │
                              └─────────────────────────────────────┘
```

---

## Список задач

### [ ] Task 1 — Каркас проекта под архитектуру (backend + frontend)

Описание: разложить структуру по `docs/ARCHITECTURE.md`, чтобы сразу не ломать будущие фазы.

- [ ] Subtask 1.1: Создать solution и Web API проект в `src/backend/UsageBar.Api`
- [ ] Subtask 1.2: Создать Tauri v2 + Vue в `src/frontend`
- [ ] Subtask 1.3: Зафиксировать имена артефактов (usagebar CLI, usagebar-sidecar sidecar, UsageBar GUI) в README/конфигах
- [ ] Subtask 1.4: Создать `Directory.Build.props` с версией 1.0.0, Authors, Product, Company
- [ ] Subtask 1.5: Базовое логирование NLog (консоль + файл) для отладки MVP

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path src/backend, src/frontend
```

```bash
# Linux/macOS
mkdir -p src/backend src/frontend
```

```bash
# Общие команды .NET
dotnet new sln -n UsageBar
dotnet new web -n UsageBar.Api -o src/backend/UsageBar.Api
dotnet sln UsageBar.sln add src/backend/UsageBar.Api/UsageBar.Api.csproj
dotnet add src/backend/UsageBar.Api package NLog
dotnet add src/backend/UsageBar.Api package NLog.Web.AspNetCore
```

```xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Version>1.0.0</Version>
    <Authors>UsageBar Team</Authors>
    <Company>UsageBar</Company>
    <Product>UsageBar</Product>
    <Copyright>Copyright © 2025</Copyright>
  </PropertyGroup>
</Project>
```

```xml
<!-- nlog.config (минимальный для MVP) -->
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <variable name="logDir" value="${specialfolder:folder=ApplicationData}/UsageBar/logs" />
  <targets>
    <target name="console" xsi:type="ColoredConsole"
            layout="${longdate} | ${level:uppercase=true} | ${message} ${exception:format=tostring}" />
    <target name="file" xsi:type="File"
            fileName="${logDir}/${shortdate}.log"
            createDirs="true"
            layout="${longdate} | ${level:uppercase=true} | ${message} ${exception:format=tostring}" />
  </targets>
  <rules>
    <logger name="Microsoft.*" maxlevel="Info" final="true" />
    <logger name="*" minlevel="Info" writeTo="file" />
    <logger name="*" minlevel="Debug" writeTo="console" />
  </rules>
</nlog>
```

---

### [ ] Task 2 — Контракт данных и конфиг MVP

Описание: единые DTO и минимум конфигурации для polling/debounce.

- [ ] Subtask 2.1: Определить DTO для 5h/7d окон и статуса
- [ ] Subtask 2.2: Ввести конфиг с интервалами polling и debounce (JSON)
- [ ] Subtask 2.3: Зафиксировать статус-модель ошибок (ok/error + message)

```csharp
public record UsageWindow(string Name, int Used, int Limit, DateTimeOffset ResetAt);
public record ModelUsage(string Provider, string Model, UsageWindow Window5h, UsageWindow WindowWeek);
public record StatusResponse(DateTimeOffset UpdatedAt, string Status, IReadOnlyList<ModelUsage> Models);
```

```json
{
  "polling": { "minSeconds": 30, "maxSeconds": 300 },
  "refreshDebounceSeconds": 10
}
```

---

### [ ] Task 3 — SQLite: путь, схема, репозиторий

Описание: заложить SQLite сразу, хранить последний снимок и "сырые" окна. История (append-only) добавляется в Фазе 3 через отдельную таблицу.

- [ ] Subtask 3.1: Определить путь БД по ОС (`~/.config/usagebar/usagebar.db`, `%APPDATA%\UsageBar\usagebar.db`)
- [ ] Subtask 3.2: Создать схему таблиц `usage_snapshot` (минимум для MVP)
- [ ] Subtask 3.3: Репозиторий записи/чтения последнего статуса
- [ ] Subtask 3.4: Автосоздание директории при первом запуске

```csharp
// Определение пути данных по ОС
public static class AppPaths
{
    public static string GetDataDirectory() =>
        Environment.OSVersion.Platform == PlatformID.Win32NT
            ? Path.Combine(Environment.GetFolderPath(
                Environment.SpecialFolder.ApplicationData), "UsageBar")
            : Path.Combine(Environment.GetFolderPath(
                Environment.SpecialFolder.UserProfile), ".config", "usagebar");

    public static string GetDatabasePath()
    {
        var dir = GetDataDirectory();
        Directory.CreateDirectory(dir); // создаём если не существует
        return Path.Combine(dir, "usagebar.db");
    }
}
```

```sql
-- Широкая таблица (согласовано с ARCHITECTURE.md)
CREATE TABLE IF NOT EXISTS usage_snapshot (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,

  -- Session window (5h)
  session_used_pct REAL,
  session_used_tokens INTEGER,
  session_limit_tokens INTEGER,
  session_reset_at TEXT,

  -- Weekly window (7d)
  weekly_used_pct REAL,
  weekly_used_tokens INTEGER,
  weekly_limit_tokens INTEGER,
  weekly_reset_at TEXT,

  updated_at TEXT NOT NULL,

  UNIQUE(provider, model)
);
CREATE INDEX IF NOT EXISTS idx_usage_snapshot_time ON usage_snapshot(updated_at);
```

```csharp
var dbPath = AppPaths.GetDatabasePath();
using var conn = new SqliteConnection($"Data Source={dbPath}");
conn.Open();
using var cmd = conn.CreateCommand();
cmd.CommandText = "INSERT INTO usage_snapshot (...) VALUES (...)";
cmd.ExecuteNonQuery();
```

---

### [ ] Task 4 — Интерфейс провайдера и мок-реализация

Описание: единая точка расширения провайдеров, пока с фейковыми данными.

- [ ] Subtask 4.1: Ввести `IUsageProvider`
- [ ] Subtask 4.2: Реализовать `FakeProvider` (стабильные данные для UI)

```csharp
public interface IUsageProvider {
    Task<IReadOnlyList<ModelUsage>> GetUsageAsync(CancellationToken ct);
}

public sealed class FakeProvider : IUsageProvider {
    public Task<IReadOnlyList<ModelUsage>> GetUsageAsync(CancellationToken ct) {
        var now = DateTimeOffset.UtcNow;
        return Task.FromResult<IReadOnlyList<ModelUsage>>(new[] {
            new ModelUsage("ClaudeCode", "claude-3.5",
                new UsageWindow("5h", 120, 500, now.AddHours(5)),
                new UsageWindow("week", 800, 3500, now.AddDays(7)))
        });
    }
}
```

---

### [ ] Task 5 — Расчёт rolling окон 5h и 7d

Описание: базовая логика расчёта reset-таймеров для rolling окон.

- [ ] Subtask 5.1: Зафиксировать, что reset — "окно начинается сейчас, длится 5h/7d" для MVP
- [ ] Subtask 5.2: Подготовить интерфейс для будущего расчёта по реальным событиям

```csharp
static UsageWindow RollingWindow(string name, int used, int limit, TimeSpan span) {
    var now = DateTimeOffset.UtcNow;
    return new UsageWindow(name, used, limit, now.Add(span));
}
```

---

### [ ] Task 6 — Polling + manual refresh с debounce

Описание: фоновый сбор данных, ручной refresh без спама.

- [ ] Subtask 6.1: BackgroundService с адаптивным интервалом 30–300s
- [ ] Subtask 6.2: Debounce 10s для `POST /api/refresh`

```csharp
public sealed class PollingService : BackgroundService {
    private readonly SemaphoreSlim _gate = new(1, 1);
    private readonly TimeSpan _interval = TimeSpan.FromSeconds(60);

    protected override async Task ExecuteAsync(CancellationToken ct) {
        using var timer = new PeriodicTimer(_interval);
        while (await timer.WaitForNextTickAsync(ct)) {
            await RefreshAsync(ct);
        }
    }

    public async Task RefreshAsync(CancellationToken ct) {
        if (!await _gate.WaitAsync(0, ct)) return; // debounce
        try { /* fetch provider, write SQLite */ }
        finally { _gate.Release(); }
    }
}
```

---

### [ ] Task 7 — HTTP API sidecar с токеном

Описание: минимальные эндпоинты + печать порта/токена в stdout.

- [ ] Subtask 7.1: `/health` — ok (без авторизации)
- [ ] Subtask 7.2: `/api/status` — читает последний снимок из SQLite
- [ ] Subtask 7.3: `/api/refresh` — триггерит обновление с debounce
- [ ] Subtask 7.4: Регистрация всех сервисов в DI-контейнере

> **Примечание:** Токен генерируется при каждом запуске `serve` и передаётся в stdout. Это одноразовый токен сессии — Tauri парсит его при spawn и использует для всех запросов. Для persistence (nice-to-have в будущем) — сохранение в конфиге.

```csharp
// Program.cs — регистрация DI
var builder = WebApplication.CreateBuilder(args);

// Конфигурация
builder.Services.Configure<PollingOptions>(
    builder.Configuration.GetSection("Polling"));

// Сервисы
builder.Services.AddSingleton<IUsageRepository, SqliteUsageRepository>();
builder.Services.AddSingleton<IUsageProvider, FakeProvider>();
builder.Services.AddHostedService<PollingService>();

// NLog
builder.Host.UseNLog();

var app = builder.Build();
```

```csharp
// Middleware авторизации по токену (Authorization: Bearer)
var token = Guid.NewGuid().ToString("N");
app.Use(async (ctx, next) => {
    if (ctx.Request.Path.StartsWithSegments("/health")) { await next(); return; }
    var authHeader = ctx.Request.Headers.Authorization.FirstOrDefault();
    if (authHeader == null || !authHeader.StartsWith("Bearer ") || authHeader["Bearer ".Length..] != token)
    {
        ctx.Response.StatusCode = 401;
        return;
    }
    await next();
});

app.MapGet("/health", () => Results.Ok(new { status = "ok" }));
app.MapGet("/api/status", async (IUsageRepository repo) => Results.Ok(await repo.GetLatestAsync()));
app.MapPost("/api/refresh", async (PollingService svc, CancellationToken ct) => {
    await svc.RefreshAsync(ct);
    return Results.Ok(new { status = "refreshed" });
});

// Печать порта и токена для Tauri (JSON формат)
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(new { port = int.Parse(app.Urls.First().Split(':').Last()), token }));
```

---

### [ ] Task 8 — CLI usagebar (serve/status/refresh/--show)

Описание: один .NET-бинарник с двумя режимами: daemon и CLI. Для Tauri создаётся копия/alias с именем `usagebar-sidecar`, указывающая на тот же бинарник.

- [ ] Subtask 8.1: `serve` — стартует API и печатает PORT/TOKEN
- [ ] Subtask 8.2: `status`/`refresh` — используют те же сервисы и SQLite
- [ ] Subtask 8.3: `--show` — запускает GUI (Tauri app) через `Process.Start`
- [ ] Subtask 8.4: Проверка single instance для `--show` (не запускать дубль, если UI уже открыт)
- [ ] Subtask 8.5: Создать `usagebar-sidecar` alias/copy для Tauri (Windows: copy, Linux: symlink)

> **Логика определения пути UI:**
> - **Dev:** переменная окружения `USAGEBAR_UI_PATH` или относительный путь `./UsageBar`
> - **Prod (Windows):** рядом с CLI в директории установки (например `C:\Program Files\UsageBar\UsageBar.exe`)
> - **Prod (Linux):** `/usr/bin/usagebar-ui` или `~/.local/bin/usagebar-ui`

```csharp
if (args.Contains("--show"))
{
    // Проверка single instance по имени процесса
    var uiProcessName = "UsageBar";
    var existing = Process.GetProcessesByName(uiProcessName);
    if (existing.Length > 0)
    {
        Console.WriteLine($"UI already running (PID: {existing[0].Id})");
        return 0;
    }

    // Определение пути к UI
    var uiPath = Environment.GetEnvironmentVariable("USAGEBAR_UI_PATH")
        ?? (Environment.OSVersion.Platform == PlatformID.Win32NT
            ? Path.Combine(AppContext.BaseDirectory, "UsageBar.exe")
            : Path.Combine(AppContext.BaseDirectory, "usagebar-ui"));

    if (!File.Exists(uiPath))
    {
        Console.Error.WriteLine($"UI not found at: {uiPath}");
        return 1;
    }

    Process.Start(new ProcessStartInfo
    {
        FileName = uiPath,
        UseShellExecute = true,
        WorkingDirectory = Path.GetDirectoryName(uiPath)
    });
}
```

---

### [ ] Task 9 — Tauri v2: tray + popup + blur

Описание: клики по tray открывают/закрывают окно, контекстное меню с пунктами для открытия UI и выхода.

**🎨 Использовать:** `frontend-design` skill

- [ ] Subtask 9.0: Инициализация Tauri v2 проекта с Vue + TypeScript
- [ ] Subtask 9.1: Настройка `tauri.conf.json` (окно, tray, sidecar, permissions)
- [ ] Subtask 9.2: Трей-иконка с обработчиком клика (toggle)
- [ ] Subtask 9.3: Контекстное меню с "Open" и "Quit"
- [ ] Subtask 9.4: Auto-close on blur (WindowEvent::Focused(false))

> **Примечание о меню:** В MVP (Фазы 1-3) пункт меню называется **"Open"** и открывает popup окно. В Фазе 4 появится отдельное Dashboard window, и тогда меню будет расширено: "Open Popup" + "Open Dashboard". Текущее название "Open" выбрано для простоты MVP.

```bash
# Инициализация Tauri v2 + Vue
npm create tauri-app@latest src/frontend -- --template vue-ts
cd src/frontend
npm install
```

```json
// tauri.conf.json (ключевые настройки)
{
  "productName": "UsageBar",
  "identifier": "com.usagebar.app",
  "build": {
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [{
      "title": "UsageBar",
      "width": 380,
      "height": 500,
      "visible": false,
      "decorations": false,
      "skipTaskbar": true,
      "alwaysOnTop": true
    }],
    "trayIcon": {
      "iconPath": "icons/tray.png",
      "iconAsTemplate": true
    }
  },
  "bundle": {
    "externalBin": ["sidecar/usagebar-sidecar"]
  }
}
```

```rust
// src-tauri/src/main.rs
use tauri::{
    Manager,
    tray::{TrayIconBuilder, TrayIconEvent},
    menu::{Menu, MenuItem},
};

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            // Контекстное меню (в MVP: "Open" = popup, в Фазе 4 добавится "Open Dashboard")
            let open = MenuItem::with_id(app, "open", "Open", true, None::<&str>)?;
            let quit = MenuItem::with_id(app, "quit", "Quit", true, None::<&str>)?;
            let menu = Menu::with_items(app, &[&open, &quit])?;

            // Tray иконка
            let _tray = TrayIconBuilder::new()
                .menu(&menu)
                .on_tray_icon_event(|tray, event| {
                    if let TrayIconEvent::Click { button: tauri::tray::MouseButton::Left, .. } = event {
                        if let Some(window) = tray.app_handle().get_webview_window("main") {
                            if window.is_visible().unwrap_or(false) {
                                let _ = window.hide();
                            } else {
                                let _ = window.show();
                                let _ = window.set_focus();
                            }
                        }
                    }
                })
                .on_menu_event(|app, event| match event.id.as_ref() {
                    "open" => {
                        if let Some(window) = app.get_webview_window("main") {
                            let _ = window.show();
                            let _ = window.set_focus();
                        }
                    }
                    "quit" => app.exit(0),
                    _ => {}
                })
                .build(app)?;

            // Auto-close on blur
            if let Some(window) = app.get_webview_window("main") {
                let w = window.clone();
                window.on_window_event(move |event| {
                    if let tauri::WindowEvent::Focused(false) = event {
                        let _ = w.hide();
                    }
                });
            }

            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

---

### [ ] Task 10 — Lifecycle sidecar в Tauri

Описание: Tauri запускает sidecar, читает stdout, перезапускает при падении.

- [ ] Subtask 10.1: Spawn sidecar с `serve`
- [ ] Subtask 10.2: Парсинг JSON из stdout (`{"port":..., "token":...}`)
- [ ] Subtask 10.3: Мониторинг процесса и auto-restart с exponential backoff
- [ ] Subtask 10.4: Tauri command для передачи port/token в Vue

```rust
use std::sync::Mutex;
use std::time::Duration;
use tauri::State;

// Состояние sidecar
struct SidecarState {
    port: Mutex<Option<u16>>,
    token: Mutex<Option<String>>,
}

// Tauri command для Vue
#[tauri::command]
fn get_sidecar_config(state: State<SidecarState>) -> Result<(u16, String), String> {
    let port = state.port.lock().unwrap().ok_or("Sidecar not ready")?;
    let token = state.token.lock().unwrap().clone().ok_or("Sidecar not ready")?;
    Ok((port, token))
}

// Spawn и парсинг stdout
async fn spawn_sidecar(state: &SidecarState) -> Result<Child, String> {
    let (mut rx, child) = Command::new_sidecar("usagebar-sidecar")
        .map_err(|e| e.to_string())?
        .args(["serve"])
        .spawn()
        .map_err(|e| e.to_string())?;

    // Парсинг PORT/TOKEN из stdout (JSON формат: {"port":12345,"token":"abc123"})
    while let Some(event) = rx.recv().await {
        if let CommandEvent::Stdout(line) = event {
            // Парсинг JSON формата
            if let Ok(config) = serde_json::from_str::<serde_json::Value>(&line) {
                if let (Some(port), Some(token)) = (
                    config.get("port").and_then(|v| v.as_u64()),
                    config.get("token").and_then(|v| v.as_str())
                ) {
                    *state.port.lock().unwrap() = Some(port as u16);
                    *state.token.lock().unwrap() = Some(token.to_string());
                    break;
                }
            }
        }
    }

    Ok(child)
}

// Auto-restart с exponential backoff
async fn sidecar_supervisor(state: SidecarState) {
    let mut backoff = Duration::from_secs(1);
    let max_backoff = Duration::from_secs(30);
    let max_retries = 5;
    let mut retries = 0;

    loop {
        match spawn_sidecar(&state).await {
            Ok(mut child) => {
                retries = 0;
                backoff = Duration::from_secs(1);
                // Ждём завершения процесса
                let _ = child.wait();
            }
            Err(e) => {
                eprintln!("Sidecar spawn error: {}", e);
            }
        }

        retries += 1;
        if retries >= max_retries {
            eprintln!("Sidecar failed {} times, giving up", max_retries);
            break;
        }

        tokio::time::sleep(backoff).await;
        backoff = (backoff * 2).min(max_backoff);
    }
}
```

---

### [ ] Task 11 — Vue UI: метрики с табами провайдеров + glassmorphism

Описание: UI с табами провайдеров, glassmorphism стилем, progress bars для метрик и поддержкой тем.

**🎨 Использовать:** `frontend-design` skill

📐 **Дизайн-референс:** [UI/UX Спецификация](../docs/UI-SPECIFICATION.md) — см. секции "Popover Window" и "Design Tokens".

✅ **UI Implementation:** [ui-implementation-tasks.md](ui-implementation-tasks.md) — Компоненты 1-3 (Tray базовая, Popover базовая, Design System)

**Subtasks: Core API**
- [ ] Subtask 11.1: Получение port/token из Tauri через invoke
- [ ] Subtask 11.2: API клиент с токеном авторизации
- [ ] Subtask 11.3: Polling (30–300s), ручной refresh

**Subtasks: Glassmorphism стиль**
- [ ] Subtask 11.4: Базовый glassmorphism контейнер
  - `backdrop-filter: blur(20px)`
  - Полупрозрачный фон (`rgba(30, 30, 46, 0.85)` для dark theme)
  - `border-radius: 12px`
  - Тонкая граница (`border: 1px solid rgba(255, 255, 255, 0.1)`)
- [ ] Subtask 11.5: CSS-переменные для glassmorphism эффектов

**Subtasks: Provider Tabs**
- [ ] Subtask 11.6: Компонент `ProviderTabs`
  - Табы Claude + Codex вверху окна
  - Активный таб с подсветкой (accent color)
  - Неактивные табы с приглушённым стилем
- [ ] Subtask 11.7: Status indicator под каждым табом
  - Зелёный dot — OK
  - Жёлтый dot — Warning (>70%)
  - Красный dot — Critical (>90%)
  - Серый dot — Offline/Error

**Subtasks: Theme switching**
- [ ] Subtask 11.8: Dark theme (default)
  - Тёмный фон с glassmorphism
  - Светлый текст
  - Accent colors для метрик
- [ ] Subtask 11.9: Light theme
  - Светлый фон с glassmorphism (`rgba(255, 255, 255, 0.85)`)
  - Тёмный текст
  - Адаптированные accent colors
- [ ] Subtask 11.10: Theme toggle в Header popup
  - Иконка sun/moon в header (рядом с Language switcher)
  - Сохранение preference в localStorage
  - **Примечание:** Settings скрыты в MVP, переключатель темы размещается только в Header

**Subtasks: UI Components**
- [ ] Subtask 11.11: Компонент `ProviderHeader` (email + plan badge)
- [ ] Subtask 11.12: Компонент `UsageMetrics` (Session + Weekly progress bars)
- [ ] Subtask 11.13: Состояния UI: loading, error, empty, success

**Subtasks: Локализация (i18n)**
- [ ] Subtask 11.14: Настройка vue-i18n и структура файлов переводов
  - Установка `vue-i18n`
  - Создание директории `src/locales/` с файлами `en.json`, `ru.json`
  - Конфигурация плагина в `main.ts`
- [ ] Subtask 11.15: Извлечение всех строк UI в файлы переводов
  - Заголовки, метки, кнопки
  - Сообщения состояний (loading, error, empty)
  - Микротексты (countdown форматы, даты)
- [ ] Subtask 11.16: Language switcher в Settings/Header
  - Dropdown или toggle EN/RU
  - Сохранение preference в localStorage
  - Автоопределение языка по системным настройкам (fallback: English)

**Примечание:** `CostSection` и `UsageChart` реализуются в **Фазе 3** (см. `tech_debt/phase-3-tasks.md`).

```ts
// composables/useSidecar.ts
import { invoke } from '@tauri-apps/api/core';

interface SidecarConfig {
  port: number;
  token: string;
}

export async function getSidecarConfig(): Promise<SidecarConfig> {
  const [port, token] = await invoke<[number, string]>('get_sidecar_config');
  return { port, token };
}
```

```ts
// composables/useApi.ts
import { ref, computed } from 'vue';
import { getSidecarConfig } from './useSidecar';

interface StatusResponse {
  updatedAt: string;
  status: 'ok' | 'error';
  message?: string;
  models: ModelUsage[];
}

interface ModelUsage {
  provider: string;
  model: string;
  window5h: UsageWindow;
  windowWeek: UsageWindow;
}

interface UsageWindow {
  name: string;
  used: number;
  limit: number;
  resetAt: string;
}

// Состояния UI
type UiState = 'loading' | 'error' | 'empty' | 'success';

export function useUsageApi() {
  const status = ref<StatusResponse | null>(null);
  const error = ref<string | null>(null);
  const uiState = ref<UiState>('loading');

  let apiBaseUrl = '';
  let apiToken = '';

  // Инициализация API клиента
  async function init() {
    try {
      const config = await getSidecarConfig();
      apiBaseUrl = `http://127.0.0.1:${config.port}`;
      apiToken = config.token;
      await fetchStatus();
    } catch (e) {
      error.value = 'Sidecar not ready';
      uiState.value = 'error';
    }
  }

  async function fetchStatus() {
    try {
      const response = await fetch(`${apiBaseUrl}/api/status`, {
        headers: { 'Authorization': `Bearer ${apiToken}` }
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
      }

      status.value = await response.json();
      error.value = null;

      // Определение состояния UI
      if (!status.value?.models?.length) {
        uiState.value = 'empty';
      } else {
        uiState.value = 'success';
      }
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Unknown error';
      uiState.value = 'error';
    }
  }

  async function refresh() {
    await fetch(`${apiBaseUrl}/api/refresh`, {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${apiToken}` }
    });
    await fetchStatus();
  }

  return { status, error, uiState, init, fetchStatus, refresh };
}
```

```vue
<!-- components/AppPopover.vue — главный контейнер с glassmorphism -->
<template>
  <div class="popover-container" :class="theme">
    <!-- Header с theme toggle -->
    <header class="popover-header">
      <h1 class="app-title">UsageBar</h1>
      <button class="theme-toggle" @click="toggleTheme">
        <SunIcon v-if="theme === 'dark'" />
        <MoonIcon v-else />
      </button>
    </header>

    <!-- Provider Tabs -->
    <ProviderTabs
      :providers="providers"
      :active-provider="activeProvider"
      @select="activeProvider = $event"
    />

    <!-- Loading state -->
    <div v-if="uiState === 'loading'" class="state-loading">
      <span class="spinner"></span>
      <span>Loading...</span>
    </div>

    <!-- Error state -->
    <div v-else-if="uiState === 'error'" class="state-error">
      <p>{{ error }}</p>
      <button class="btn-retry" @click="refresh">Retry</button>
    </div>

    <!-- Empty state -->
    <div v-else-if="uiState === 'empty'" class="state-empty">
      <p>No usage data yet</p>
      <p class="hint">Usage will appear after first API calls</p>
    </div>

    <!-- Success state: Provider content -->
    <div v-else class="provider-content">
      <ProviderHeader
        :email="currentProviderData?.email"
        :plan="currentProviderData?.plan"
      />

      <UsageMetrics
        :session="currentProviderData?.session"
        :weekly="currentProviderData?.weekly"
      />

      <!-- CostSection и UsageChart добавляются в Фазе 3 -->
    </div>

    <!-- Footer -->
    <footer class="popover-footer">
      <span class="last-update">Updated {{ lastUpdateFormatted }}</span>
      <button class="btn-refresh" @click="refresh" :disabled="isRefreshing">
        <RefreshIcon :class="{ spinning: isRefreshing }" />
      </button>
    </footer>
  </div>
</template>

<style>
/* CSS Variables for theming */
:root {
  /* Dark theme (default) */
  --glass-bg: rgba(30, 30, 46, 0.85);
  --glass-border: rgba(255, 255, 255, 0.1);
  --glass-blur: 20px;
  --border-radius: 12px;
  --text-primary: #cdd6f4;
  --text-secondary: #a6adc8;
  --accent-primary: #89b4fa;
  --accent-success: #a6e3a1;
  --accent-warning: #f9e2af;
  --accent-error: #f38ba8;
}

.light {
  --glass-bg: rgba(255, 255, 255, 0.85);
  --glass-border: rgba(0, 0, 0, 0.1);
  --text-primary: #1e1e2e;
  --text-secondary: #585b70;
  --accent-primary: #1e66f5;
  --accent-success: #40a02b;
  --accent-warning: #df8e1d;
  --accent-error: #d20f39;
}

/* Glassmorphism container */
.popover-container {
  backdrop-filter: blur(var(--glass-blur));
  -webkit-backdrop-filter: blur(var(--glass-blur));
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: var(--border-radius);
  color: var(--text-primary);
  padding: 16px;
  width: 360px;
}
</style>
```

```vue
<!-- components/ProviderTabs.vue -->
<template>
  <div class="provider-tabs">
    <button
      v-for="provider in providers"
      :key="provider.id"
      class="tab"
      :class="{ active: activeProvider === provider.id }"
      @click="$emit('select', provider.id)"
    >
      <span class="tab-name">{{ provider.name }}</span>
      <span
        class="status-dot"
        :class="getStatusClass(provider.status)"
      ></span>
    </button>
  </div>
</template>

<script setup lang="ts">
type ProviderStatus = 'ok' | 'warning' | 'critical' | 'offline';

interface Provider {
  id: string;
  name: string;
  status: ProviderStatus;
}

defineProps<{
  providers: Provider[];
  activeProvider: string;
}>();

defineEmits<{
  select: [providerId: string];
}>();

function getStatusClass(status: ProviderStatus): string {
  return {
    ok: 'status-ok',
    warning: 'status-warning',
    critical: 'status-critical',
    offline: 'status-offline',
  }[status];
}
</script>

<style scoped>
.provider-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.tab {
  flex: 1;
  padding: 8px 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid transparent;
  border-radius: 8px;
  color: var(--text-secondary);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: all 0.2s ease;
}

.tab.active {
  background: rgba(137, 180, 250, 0.15);
  border-color: var(--accent-primary);
  color: var(--text-primary);
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.status-ok { background: var(--accent-success); }
.status-warning { background: var(--accent-warning); }
.status-critical { background: var(--accent-error); }
.status-offline { background: var(--text-secondary); }
</style>
```

```vue
<!-- components/UsageMetrics.vue -->
<template>
  <div class="usage-metrics">
    <!-- Session (5h) progress -->
    <div class="metric">
      <div class="metric-header">
        <span class="metric-label">Session (5h)</span>
        <span class="metric-value">{{ session.usedPct }}%</span>
      </div>
      <div class="progress-bar">
        <div
          class="progress-fill"
          :class="getProgressClass(session.usedPct)"
          :style="{ width: `${session.usedPct}%` }"
        ></div>
      </div>
      <div class="metric-details">
        <span>{{ formatTokens(session.used) }} / {{ formatTokens(session.limit) }}</span>
        <span class="reset-time">Resets in {{ formatDuration(session.resetAt) }}</span>
      </div>
    </div>

    <!-- Weekly progress -->
    <div class="metric">
      <div class="metric-header">
        <span class="metric-label">Weekly</span>
        <span class="metric-value">{{ weekly.usedPct }}%</span>
      </div>
      <div class="progress-bar">
        <div
          class="progress-fill"
          :class="getProgressClass(weekly.usedPct)"
          :style="{ width: `${weekly.usedPct}%` }"
        ></div>
      </div>
      <div class="metric-details">
        <span>{{ formatTokens(weekly.used) }} / {{ formatTokens(weekly.limit) }}</span>
        <span class="reset-time">Resets in {{ formatDuration(weekly.resetAt) }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface UsageWindow {
  usedPct: number;
  used: number;
  limit: number;
  resetAt: string;
}

defineProps<{
  session: UsageWindow;
  weekly: UsageWindow;
}>();

function getProgressClass(pct: number): string {
  if (pct >= 90) return 'progress-critical';
  if (pct >= 70) return 'progress-warning';
  return 'progress-ok';
}

function formatTokens(n: number): string {
  if (n >= 1_000_000) return `${(n / 1_000_000).toFixed(1)}M`;
  if (n >= 1_000) return `${(n / 1_000).toFixed(0)}K`;
  return n.toString();
}

function formatDuration(resetAt: string): string {
  const ms = new Date(resetAt).getTime() - Date.now();
  const hours = Math.floor(ms / 3600000);
  const minutes = Math.floor((ms % 3600000) / 60000);
  if (hours > 0) return `${hours}h ${minutes}m`;
  return `${minutes}m`;
}
</script>

<style scoped>
.usage-metrics {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 16px;
}

.metric-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 4px;
}

.metric-label {
  font-size: 12px;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.metric-value {
  font-size: 14px;
  font-weight: 600;
}

.progress-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  border-radius: 4px;
  transition: width 0.3s ease;
}

.progress-ok { background: var(--accent-success); }
.progress-warning { background: var(--accent-warning); }
.progress-critical { background: var(--accent-error); }

.metric-details {
  display: flex;
  justify-content: space-between;
  margin-top: 4px;
  font-size: 11px;
  color: var(--text-secondary);
}
</style>
```

---

### [ ] Task 12 — Smoke-проверки MVP

Описание: расширенный чек-лист ручных проверок на Windows/Linux.

**Subtasks:**
- [ ] Subtask 12.1: Backend проверки (serve, health, status, auth)
- [ ] Subtask 12.2: Tauri app проверки (tray, popup, blur, menu)
- [ ] Subtask 12.3: UI проверки (таблица, состояния, refresh)
- [ ] Subtask 12.4: CLI проверки (`--show`, single instance)
- [ ] Subtask 12.5: Lifecycle проверки (sidecar restart, логи)

**Чек-лист проверок:**

| # | Проверка | Ожидаемый результат |
|---|----------|---------------------|
| 1 | `usagebar serve` | Запускается, печатает `{"port":12345,"token":"abc123"}` |
| 2 | `curl http://127.0.0.1:<port>/health` | Возвращает `{"status":"ok"}` (без токена) |
| 3 | `curl -H "Authorization: Bearer <token>" http://127.0.0.1:<port>/api/status` | Возвращает JSON со статусом |
| 4 | `curl http://127.0.0.1:<port>/api/status` (без токена) | Возвращает 401 Unauthorized |
| 5 | Tauri app запускается | Появляется иконка в tray, окно скрыто |
| 6 | Клик по tray | Popup открывается рядом с иконкой |
| 7 | Повторный клик по tray | Popup закрывается |
| 8 | Клик вне popup | Popup закрывается (auto-close on blur) |
| 9 | Контекстное меню → "Open" | Popup открывается |
| 10 | Контекстное меню → "Quit" | Приложение закрывается, sidecar останавливается |
| 11 | Таблица в popup | Показывает mock-данные (provider/model/5h/week) |
| 12 | Состояние Loading | Spinner при первой загрузке |
| 13 | Состояние Error | Сообщение об ошибке + кнопка Retry |
| 14 | Кнопка Refresh | Данные обновляются (с debounce) |
| 15 | `usagebar --show` | Открывает GUI (если закрыт) |
| 16 | `usagebar --show` (повторно) | Сообщение "UI already running", не создаёт дубль |
| 17 | Sidecar падает | Tauri перезапускает с backoff |
| 18 | Логи NLog | Создаётся файл в `logs/`, пишутся события |

```bash
# Backend проверки
usagebar serve &
sleep 2
# Парсим PORT и TOKEN из stdout (JSON формат)
curl http://127.0.0.1:$PORT/health
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:$PORT/api/status
curl http://127.0.0.1:$PORT/api/status  # должен вернуть 401

# CLI проверки
usagebar --show
usagebar --show  # повторный вызов

# Проверка логов
ls -la ~/.config/usagebar/logs/  # Linux
dir %APPDATA%\UsageBar\logs\     # Windows
```

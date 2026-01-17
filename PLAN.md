# Roadmap — UsageBar

Ниже — план разработки в виде фаз/итераций. Он следует требованию: **сначала MVP (tray + popup + базовые метрики + уведомления + polling), затем история/графики, затем мульти‑провайдерность, затем полировка и пакеты, затем Nice‑to‑have**.

## [ ] Фаза 1. MVP: вертикальный срез (tray + popup + базовые метрики + polling)
**Цель:** собрать минимально рабочий продукт end‑to‑end: .NET sidecar + Tauri v2 UI + tray, чтобы показать базовые метрики 5h/weekly (weekly = rolling 7 days) и живое обновление.
**Результат:** приложение запускается на Windows/Linux, есть tray‑иконка и popup; UI показывает базовые метрики (даже если из тестовых/упрощённых источников), есть автообновление 30–300s и ручной refresh с debounce 10s; sidecar сохраняет последние снимки в SQLite; реализован fallback для Linux DE (меню **Open Dashboard** и `usagebar --show` из .NET CLI).
**Риски/зависимости:** lifecycle sidecar (spawn/kill/restart), стабильность IPC/HTTP; ограничения tray клика в Linux DE.

### Зависимости между задачами Фазы 1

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

### Список задач Фазы 1 (детально, с примерами)
**Task 1 — Каркас проекта под архитектуру (backend + frontend)**
Описание: разложить структуру по `docs/ARCHITECTURE.md`, чтобы сразу не ломать будущие фазы.
- Subtask 1.1: Создать solution и Web API проект в `src/backend/UsageBar.Api`.
- Subtask 1.2: Создать Tauri v2 + Vue в `src/frontend`.
- Subtask 1.3: Зафиксировать имена артефактов (usagebar CLI, usagebar-sidecar sidecar, UsageBar GUI) в README/конфигах.
- Subtask 1.4: Создать `Directory.Build.props` с версией 1.0.0, Authors, Product, Company.
- Subtask 1.5: Базовое логирование NLog (консоль + файл) для отладки MVP.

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
  <targets>
    <target name="console" xsi:type="ColoredConsole"
            layout="${longdate} | ${level:uppercase=true} | ${message} ${exception:format=tostring}" />
    <target name="file" xsi:type="File"
            fileName="${basedir}/logs/${shortdate}.log"
            layout="${longdate} | ${level:uppercase=true} | ${message} ${exception:format=tostring}" />
  </targets>
  <rules>
    <logger name="Microsoft.*" maxlevel="Info" final="true" />
    <logger name="*" minlevel="Info" writeTo="file" />
    <logger name="*" minlevel="Debug" writeTo="console" />
  </rules>
</nlog>
```

**Task 2 — Контракт данных и конфиг MVP**  
Описание: единые DTO и минимум конфигурации для polling/debounce.
- Subtask 2.1: Определить DTO для 5h/7d окон и статуса.
- Subtask 2.2: Ввести конфиг с интервалами polling и debounce (JSON).
- Subtask 2.3: Зафиксировать статус‑модель ошибок (ok/error + message).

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

**Task 3 — SQLite: путь, схема, репозиторий**
Описание: заложить SQLite сразу, хранить последний снимок и "сырые" окна.
- Subtask 3.1: Определить путь БД по ОС (`~/.config/usagebar/usagebar.db`, `%APPDATA%\UsageBar\usagebar.db`).
- Subtask 3.2: Создать схему таблиц `usage_snapshot` (минимум для MVP).
- Subtask 3.3: Репозиторий записи/чтения последнего статуса.
- Subtask 3.4: Автосоздание директории при первом запуске.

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
CREATE TABLE IF NOT EXISTS usage_snapshot (
  id INTEGER PRIMARY KEY,
  captured_at TEXT NOT NULL,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  window TEXT NOT NULL,          -- "5h" | "week"
  used INTEGER NOT NULL,
  limit INTEGER NOT NULL,
  reset_at TEXT NOT NULL
);
CREATE INDEX IF NOT EXISTS idx_usage_snapshot_time ON usage_snapshot(captured_at);
```

```csharp
var dbPath = AppPaths.GetDatabasePath();
using var conn = new SqliteConnection($"Data Source={dbPath}");
conn.Open();
using var cmd = conn.CreateCommand();
cmd.CommandText = "INSERT INTO usage_snapshot (...) VALUES (...)";
cmd.ExecuteNonQuery();
```

**Task 4 — Интерфейс провайдера и мок‑реализация**  
Описание: единая точка расширения провайдеров, пока с фейковыми данными.
- Subtask 4.1: Ввести `IUsageProvider`.
- Subtask 4.2: Реализовать `FakeProvider` (стабильные данные для UI).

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

**Task 5 — Расчёт rolling окон 5h и 7d**  
Описание: базовая логика расчёта reset‑таймеров для rolling окон.
- Subtask 5.1: Зафиксировать, что reset — “окно начинается сейчас, длится 5h/7d” для MVP.
- Subtask 5.2: Подготовить интерфейс для будущего расчёта по реальным событиям.

```csharp
static UsageWindow RollingWindow(string name, int used, int limit, TimeSpan span) {
    var now = DateTimeOffset.UtcNow;
    return new UsageWindow(name, used, limit, now.Add(span));
}
```

**Task 6 — Polling + manual refresh с debounce**  
Описание: фоновый сбор данных, ручной refresh без спама.
- Subtask 6.1: BackgroundService с адаптивным интервалом 30–300s.
- Subtask 6.2: Debounce 10s для `POST /refresh`.

```csharp
public sealed class RefreshService : BackgroundService {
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

**Task 7 — HTTP API sidecar с токеном**
Описание: минимальные эндпоинты + печать порта/токена в stdout.
- Subtask 7.1: `/health` — ok (без авторизации).
- Subtask 7.2: `/status` — читает последний снимок из SQLite.
- Subtask 7.3: `/refresh` — триггерит обновление с debounce.
- Subtask 7.4: Регистрация всех сервисов в DI-контейнере.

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
builder.Services.AddHostedService<RefreshService>();

// NLog
builder.Host.UseNLog();

var app = builder.Build();
```

```csharp
// Middleware авторизации по токену
var token = Guid.NewGuid().ToString("N");
app.Use(async (ctx, next) => {
    if (ctx.Request.Path.StartsWithSegments("/health")) { await next(); return; }
    if (ctx.Request.Headers["X-Usagebar-Token"] != token) { ctx.Response.StatusCode = 401; return; }
    await next();
});

app.MapGet("/health", () => Results.Ok(new { status = "ok" }));
app.MapGet("/status", async (IUsageRepository repo) => Results.Ok(await repo.GetLatestAsync()));
app.MapPost("/refresh", async (RefreshService svc, CancellationToken ct) => {
    await svc.RefreshAsync(ct);
    return Results.Ok(new { status = "refreshed" });
});

// Печать порта и токена для Tauri
Console.WriteLine($"USAGEBAR_PORT={app.Urls.First().Split(':').Last()};TOKEN={token}");
```

**Task 8 — CLI usagebar (serve/status/refresh/--show)**
Описание: один .NET-бинарник с двумя режимами: daemon и CLI.
- Subtask 8.1: `serve` — стартует API и печатает PORT/TOKEN.
- Subtask 8.2: `status`/`refresh` — используют те же сервисы и SQLite.
- Subtask 8.3: `--show` — запускает GUI (Tauri app) через `Process.Start`.
- Subtask 8.4: Проверка single instance для `--show` (не запускать дубль, если UI уже открыт).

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

**Task 9 — Tauri v2: tray + popup + blur**
Описание: клики по tray открывают/закрывают окно, меню "Open Dashboard".
- Subtask 9.0: Инициализация Tauri v2 проекта с Vue + TypeScript.
- Subtask 9.1: Настройка `tauri.conf.json` (окно, tray, sidecar, permissions).
- Subtask 9.2: Трей-иконка с обработчиком клика (toggle).
- Subtask 9.3: Контекстное меню с "Open Dashboard" и "Quit".
- Subtask 9.4: Auto-close on blur (WindowEvent::Focused(false)).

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
            // Контекстное меню
            let open = MenuItem::with_id(app, "open", "Open Dashboard", true, None::<&str>)?;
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

**Task 10 — Lifecycle sidecar в Tauri**
Описание: Tauri запускает sidecar, читает stdout, перезапускает при падении.
- Subtask 10.1: Spawn sidecar с `serve`.
- Subtask 10.2: Парсинг `USAGEBAR_PORT/TOKEN` из stdout.
- Subtask 10.3: Мониторинг процесса и auto-restart с exponential backoff.
- Subtask 10.4: Tauri command для передачи port/token в Vue.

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

    // Парсинг PORT/TOKEN из stdout
    while let Some(event) = rx.recv().await {
        if let CommandEvent::Stdout(line) = event {
            // Формат: USAGEBAR_PORT=12345;TOKEN=abc123
            if line.contains("USAGEBAR_PORT=") {
                let parts: Vec<&str> = line.split(';').collect();
                for part in parts {
                    if let Some(port) = part.strip_prefix("USAGEBAR_PORT=") {
                        *state.port.lock().unwrap() = port.parse().ok();
                    }
                    if let Some(token) = part.strip_prefix("TOKEN=") {
                        *state.token.lock().unwrap() = Some(token.to_string());
                    }
                }
                break;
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

**Task 11 — Vue UI: таблица метрик + polling**
Описание: минимальный UI с таблицей, last update, refresh.
- Subtask 11.1: Получение port/token из Tauri через invoke.
- Subtask 11.2: API клиент с токеном авторизации.
- Subtask 11.3: Polling (30–300s), ручной refresh.
- Subtask 11.4: Таблица provider/model + 5h/week.
- Subtask 11.5: Состояния UI: loading, error, empty, success.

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
      const response = await fetch(`${apiBaseUrl}/status`, {
        headers: { 'X-Usagebar-Token': apiToken }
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
    await fetch(`${apiBaseUrl}/refresh`, {
      method: 'POST',
      headers: { 'X-Usagebar-Token': apiToken }
    });
    await fetchStatus();
  }

  return { status, error, uiState, init, fetchStatus, refresh };
}
```

```vue
<!-- components/UsageTable.vue -->
<template>
  <!-- Loading state -->
  <div v-if="uiState === 'loading'" class="loading">
    <span class="spinner"></span>
    Loading...
  </div>

  <!-- Error state -->
  <div v-else-if="uiState === 'error'" class="error">
    <p>{{ error }}</p>
    <button @click="refresh">Retry</button>
  </div>

  <!-- Empty state -->
  <div v-else-if="uiState === 'empty'" class="empty">
    <p>No usage data yet</p>
    <p class="hint">Usage will appear after first API calls</p>
  </div>

  <!-- Success state -->
  <table v-else class="usage-table">
    <thead>
      <tr>
        <th>Provider / Model</th>
        <th>5h Usage</th>
        <th>Week Usage</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="model in status?.models" :key="`${model.provider}-${model.model}`">
        <td>{{ model.provider }} / {{ model.model }}</td>
        <td>{{ model.window5h.used }} / {{ model.window5h.limit }}</td>
        <td>{{ model.windowWeek.used }} / {{ model.windowWeek.limit }}</td>
      </tr>
    </tbody>
  </table>
</template>
```

**Task 12 — Smoke-проверки MVP**
Описание: расширенный чек-лист ручных проверок на Windows/Linux.

**Чек-лист проверок:**

| # | Проверка | Ожидаемый результат |
|---|----------|---------------------|
| 1 | `usagebar serve` | Запускается, печатает `USAGEBAR_PORT=...;TOKEN=...` |
| 2 | `curl http://127.0.0.1:<port>/health` | Возвращает `{"status":"ok"}` (без токена) |
| 3 | `curl -H "X-Usagebar-Token: <token>" http://127.0.0.1:<port>/status` | Возвращает JSON со статусом |
| 4 | `curl http://127.0.0.1:<port>/status` (без токена) | Возвращает 401 Unauthorized |
| 5 | Tauri app запускается | Появляется иконка в tray, окно скрыто |
| 6 | Клик по tray | Popup открывается рядом с иконкой |
| 7 | Повторный клик по tray | Popup закрывается |
| 8 | Клик вне popup | Popup закрывается (auto-close on blur) |
| 9 | Контекстное меню → "Open Dashboard" | Popup открывается |
| 10 | Контекстное меню → "Quit" | Приложение закрывается, sidecar останавливается |
| 11 | Таблица в popup | Показывает mock-данные (provider/model/5h/week) |
| 12 | Состояние Loading | Spinner при первой загрузке |
| 13 | Состояние Error | Сообщение об ошибке + кнопка Retry |
| 14 | Кнопка Refresh | Данные обновляются (с debounce) |
| 15 | `usagebar --show` | Открывает GUI (если закрыт) |
| 16 | `usagebar --show` (повторно) | Сообщение "UI already running", не создаёт дубль |
| 17 | Sidecar падает | Tauri перезапускает с backoff |
| 18 | Логи NLog | Создаётся файл в `logs/`, пишутся события |

**Subtasks:**
- Subtask 12.1: Backend проверки (serve, health, status, auth).
- Subtask 12.2: Tauri app проверки (tray, popup, blur, menu).
- Subtask 12.3: UI проверки (таблица, состояния, refresh).
- Subtask 12.4: CLI проверки (`--show`, single instance).
- Subtask 12.5: Lifecycle проверки (sidecar restart, логи).

```bash
# Backend проверки
usagebar serve &
sleep 2
# Парсим PORT и TOKEN из stdout
curl http://127.0.0.1:$PORT/health
curl -H "X-Usagebar-Token: $TOKEN" http://127.0.0.1:$PORT/status
curl http://127.0.0.1:$PORT/status  # должен вернуть 401

# CLI проверки
usagebar --show
usagebar --show  # повторный вызов

# Проверка логов
ls -la ~/.config/usagebar/logs/  # Linux
dir %APPDATA%\UsageBar\logs\     # Windows
```

## [ ] Фаза 2. MVP: реальные источники данных (Claude Code + Codex CLI)
**Цель:** подключить два MVP‑провайдера из локальных логов и обеспечить корректные окна 5h/weekly.
**Результат:** корректный статус по Claude Code и Codex CLI, отображение usage/лимитов и reset‑таймеров; **базовые CLI команды MVP** (`usagebar status`, `usagebar refresh`, `usagebar serve`, `usagebar --show`) работают и используют те же расчёты, что и UI; поддержан формат вывода `--json`.
**Риски/зависимости:** вариативность форматов JSONL логов, доступ к путям в разных ОС, производительность парсинга.

### Список задач Фазы 2 (детально, с примерами)
**Task 13 — Нормализованная модель событий usage + таблицы для сырых событий и курсоров**  
Описание: завести единый формат события для разных провайдеров и таблицы SQLite для хранения событий и позиции чтения файлов.
- Subtask 13.1: Определить `UsageEvent` (provider/model/timestamp/units/requestId/source).
- Subtask 13.2: Добавить таблицы `usage_event` и `log_cursor` с индексами и uniq‑ограничениями.
- Subtask 13.3: Миграция БД при старте (если таблиц нет).

```csharp
public sealed record UsageEvent(
    string Provider,
    string Model,
    DateTimeOffset Timestamp,
    int Units,
    string? RequestId,
    string SourceFile,
    int SourceLine
);
```

```sql
CREATE TABLE IF NOT EXISTS usage_event (
  id INTEGER PRIMARY KEY,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  ts TEXT NOT NULL,
  units INTEGER NOT NULL,
  request_id TEXT,
  source_file TEXT NOT NULL,
  source_line INTEGER NOT NULL,
  UNIQUE(provider, source_file, source_line)
);
CREATE INDEX IF NOT EXISTS idx_usage_event_ts ON usage_event(ts);

CREATE TABLE IF NOT EXISTS log_cursor (
  source_file TEXT PRIMARY KEY,
  last_line INTEGER NOT NULL,
  last_seen_at TEXT NOT NULL
);
```

**Task 14 — Базовый JSONL‑парсер с устойчивостью к ошибкам**  
Описание: единый парсер, который читает файлы построчно, терпит битые строки, ведет счетчик line‑offset.
- Subtask 14.1: Реализовать `JsonlReader` (StreamReader, lineNumber).
- Subtask 14.2: Логировать и пропускать невалидные строки.
- Subtask 14.3: Поддержать partial‑line в конце файла (без падения).

```csharp
public async IAsyncEnumerable<(int line, JsonDocument json)> ReadJsonlAsync(
    string path, int startLine, [EnumeratorCancellation] CancellationToken ct)
{
    using var fs = File.OpenRead(path);
    using var sr = new StreamReader(fs);
    var lineNo = 0;
    while (!sr.EndOfStream) {
        var line = await sr.ReadLineAsync(ct);
        lineNo++;
        if (lineNo <= startLine || string.IsNullOrWhiteSpace(line)) continue;
        try { yield return (lineNo, JsonDocument.Parse(line)); }
        catch (JsonException) { /* log + skip */ }
    }
}
```

**Task 15 — Провайдер Claude Code: discovery + парсинг JSONL**  
Описание: уточнить фактический формат логов Claude Code по референсам и спарсить события в `usage_event`.
- Subtask 15.1: Свериться с референсными проектами, зафиксировать реальные JSONL‑поля (model, timestamp, usage).
- Subtask 15.2: Реализовать discovery путей (recursive glob) для Linux и подготовить расширение на Windows после уточнения.
- Subtask 15.3: Написать `ClaudeCodeParser` на основе реального формата.
- Subtask 15.4: Инкрементальный импорт по `log_cursor`.

```csharp
var root = Path.Combine(home, ".claude", "projects");
foreach (var file in Directory.EnumerateFiles(root, "*.jsonl", SearchOption.AllDirectories)) {
    // filter only .../claude_logs/*.jsonl
    if (!file.Contains(Path.Combine("claude_logs", ""))) continue;
    await ImportFileAsync(file, provider: "ClaudeCode", ct);
}
```

**Task 16 — Провайдер Codex CLI: discovery + парсинг JSONL**  
Описание: уточнить формат логов Codex CLI по референсам и записать события.
- Subtask 16.1: Свериться с референсными проектами, зафиксировать реальные JSONL‑поля (model, timestamp, usage).
- Subtask 16.2: Реализовать поиск файлов сессий для Linux и подготовить расширение на Windows после уточнения.
- Subtask 16.3: Написать `CodexCliParser` (устойчивый к вариативному формату).
- Subtask 16.4: Инкрементальный импорт по `log_cursor`.

```csharp
var root = Path.Combine(home, ".codex", "sessions");
foreach (var file in Directory.EnumerateFiles(root, "*.jsonl", SearchOption.TopDirectoryOnly)) {
    await ImportFileAsync(file, provider: "CodexCli", ct);
}
```

**Task 17 — Нормализация usage‑единиц и лимитов**  
Описание: определить, что считать “usage” и откуда брать лимиты по модели.
- Subtask 17.1: По референсам решить единицу измерения (input+output tokens или иной показатель).
- Subtask 17.2: Определить источник лимитов (лог/конфиг/жестко задано) и правила приоритетов.
- Subtask 17.3: Добавить конфиг лимитов (по умолчанию + переопределения) и фоллбек для неизвестных моделей.

```json
{
  "limits": {
    "ClaudeCode": { "default": 3500, "models": { "claude-3.5": 3500 } },
    "CodexCli": { "default": 5000, "models": { "gpt-4.1": 5000 } }
  }
}
```

**Task 18 — Расчет rolling окон 5h и 7d на основании событий**  
Описание: суммировать usage по событиям за окно и корректно вычислять reset‑таймер.
- Subtask 18.1: SQL/репозиторий для выборки событий по окну и модели.
- Subtask 18.2: ResetAt = oldestEventInWindow + span (если окно пустое, now + span).
- Subtask 18.3: Сформировать `UsageWindow` для 5h и week (rolling 7 days).

```csharp
static UsageWindow BuildWindow(
    string name, IReadOnlyList<UsageEvent> events, int limit, TimeSpan span, DateTimeOffset now)
{
    var used = events.Sum(e => e.Units);
    var resetAt = events.Count == 0 ? now.Add(span) : events.Min(e => e.Timestamp).Add(span);
    return new UsageWindow(name, used, limit, resetAt);
}
```

```sql
SELECT provider, model, ts, units, request_id
FROM usage_event
WHERE ts >= @from AND provider = @provider AND model = @model;
```

**Task 19 — Интеграция провайдеров в RefreshService и API**  
Описание: подключить реальные провайдеры в общий пайплайн `IUsageProvider`.
- Subtask 19.1: Реализовать `ClaudeCodeProvider` и `CodexCliProvider` (парсинг + импорт + агрегация).
- Subtask 19.2: Добавить провайдеры в DI/конфиг включения.
- Subtask 19.3: Стабильная обработка ошибок (status = error, message).

```csharp
services.AddSingleton<IUsageProvider, ClaudeCodeProvider>();
services.AddSingleton<IUsageProvider, CodexCliProvider>();
```

**Task 20 — CLI: формат `--json` + единые DTO**  
Описание: все CLI‑команды MVP должны поддерживать JSON‑вывод и совпадать с API/GUI.
- Subtask 20.1: Для `status` добавить `--json` (строгий JSON без лишнего текста).
- Subtask 20.2: Для `refresh` вернуть JSON со статусом выполнения.
- Subtask 20.3: Тестировать, что CLI и `/status` совпадают по структуре.

```bash
usagebar status --json
```

```json
{
  "updatedAt": "2026-01-17T12:00:00Z",
  "status": "ok",
  "models": [
    { "provider": "ClaudeCode", "model": "claude-3.5",
      "window5h": { "used": 120, "limit": 500, "resetAt": "2026-01-17T16:00:00Z" },
      "windowWeek": { "used": 800, "limit": 3500, "resetAt": "2026-01-24T12:00:00Z" } }
  ]
}
```

**Task 21 — Тесты парсеров и агрегации**  
Описание: минимальные unit‑тесты на корректность извлечения и окон.
- Subtask 21.1: Фикстуры JSONL (реальные примеры + обрезанные строки).
- Subtask 21.2: Тесты `ClaudeCodeParser`/`CodexCliParser` (валидные и битые строки).
- Subtask 21.3: Тесты окон 5h/7d и reset‑таймеров.

```csharp
[Fact]
public void RollingReset_UsesOldestEvent() {
    var now = DateTimeOffset.Parse("2026-01-17T12:00:00Z");
    var events = new[] {
        new UsageEvent("ClaudeCode", "claude-3.5", now.AddHours(-4), 10, null, "f", 1),
        new UsageEvent("ClaudeCode", "claude-3.5", now.AddHours(-1), 20, null, "f", 2),
    };
    var w = BuildWindow("5h", events, 500, TimeSpan.FromHours(5), now);
    Assert.Equal(now.AddHours(1), w.ResetAt);
}
```

**Task 22 — Документация источников и диагностика**  
Описание: зафиксировать пути логов (Linux/Windows) и основные причины ошибок.
- Subtask 22.1: Обновить README с путями Claude/Codex для Linux и Windows после уточнения в референсах.
- Subtask 22.2: Минимальные сообщения об ошибках (нет доступа, нет файлов, формат неизвестен).

```text
Claude Code logs: ~/.claude/projects/**/claude_logs/*.jsonl
Codex CLI logs:   ~/.codex/sessions/*.jsonl
```

## [ ] Фаза 3. MVP: уведомления, tooltip, countdown и дебаунс
**Цель:** довести UX MVP до требований: rich tooltip, countdown, пороговые уведомления и защита от спама.
**Результат:** уведомления на порогах с cooldown; tooltip с used/limit, % и таймерами; ручной refresh с debouncing.
**Риски/зависимости:** различия нотификаций по ОС; корректность расчёта таймеров; UX‑поведение popup (auto‑close on blur).

## [ ] Фаза 4. История и графики (day/week/month)
**Цель:** добавить хранение истории и визуализацию по периодам в UI.
**Результат:** график line chart с переключателем суток/недели/месяца; история агрегируется и отдаётся API.
**Риски/зависимости:** корректность агрегации по временным зонам; производительность при росте истории.

## [ ] Фаза 5. Мульти‑провайдерность v1.1 (Cursor)
**Цель:** расширить список источников и поддержать провайдера с cookies‑авторизацией.
**Результат:** Cursor отображается в общей таблице, есть базовые состояния авторизации и понятные ошибки для пользователя.
**Риски/зависимости:** извлечение/валидность cookies, ограничения по rate‑limit, изменяемость API провайдера.

## [ ] Фаза 6. Мульти‑провайдерность v1.2+ (Gemini CLI, Claude Web/API)
**Цель:** подключить OAuth‑провайдеры и покрыть основные сценарии авторизации.
**Результат:** Gemini CLI и Claude Web/API дают usage в UI/CLI; есть стабильная обработка токенов и ошибок.
**Риски/зависимости:** сложность OAuth, срок жизни токенов, возможные изменения в механиках провайдеров.

## [ ] Фаза 7. Полировка и упаковка (сборки, логирование, CI/CD)
**Цель:** довести релизную готовность: кроссплатформенные артефакты, версионирование, логи.
**Результат:** сборки win‑x64 и linux‑x64, self‑contained sidecar; настроены версии через теги; логирование NLog; базовый CI/CD; обновлённые **README/инструкция по установке/troubleshooting для Linux DE**.
**Риски/зависимости:** стабильность сборочных окружений; особенности Tauri‑бандлинга на Windows/Linux.

## [ ] Фаза 8. Nice‑to‑have и качество продукта
**Цель:** улучшить опыт пользователя и расширить CLI/статус‑интеграции.
**Результат:** стили иконки в трее, daemon‑кэш, расширенные CLI‑команды и форматы; автообновление приложения.
**Риски/зависимости:** совместимость с разными DE, UX‑конфликты с автозапуском/обновлениями.

## [ ] Тестирование (сквозная фаза качества)
**Цель:** обеспечить покрытие критичной логики и стабильность IPC/sidecar lifecycle.
**Результат:** unit‑тесты для парсинга логов, агрегации и расчёта окон 5h/weekly; интеграционные тесты для lifecycle sidecar и IPC между Tauri и .NET.
**Риски/зависимости:** стабильность тестовых данных, флейки интеграционных сценариев на разных ОС.

---

## Референсы (аналогичные проекты)
- ClaudeBar — macOS menubar usage tracker
- CodexBar — macOS menubar multi‑provider usage tracker
- CCSeva — menu bar usage для Claude Code
- CCSeva Windows build/fork — tray usage для Claude
- Claude Usage Widget — Windows widget/tray для Claude usage
- usage-indicator — Tauri tray для Claude Pro usage
- claude-o-meter — CLI → JSON для панелей
- ccusage — CLI анализатор usage Claude Code
- cc-monitor-rs — Rust монитор usage + история
- Eyes on Claude Code — hooks + menubar/tray + dashboard
- claude-monitor — Tauri 2 + SvelteKit, Win/Mac/Linux
- opcode / Claudia GUI — Tauri 2, полный GUI
- Usage4Claude — macOS, 5 типов лимитов

---

## Вне scope
- Мобильное приложение
- Web‑версия / SaaS
- Синхронизация между устройствами
- Интеграция с IDE (VS Code extension)
- Прокси/перехват API запросов
- Редактирование/управление лимитами (только мониторинг)

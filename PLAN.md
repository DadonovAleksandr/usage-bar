# Roadmap — UsageBar

Ниже — план разработки в виде фаз/итераций. Он следует требованию: **сначала MVP (tray + popup + базовые метрики + уведомления + polling), затем история/графики, затем мульти‑провайдерность, затем полировка и пакеты, затем Nice‑to‑have**.

## [ ] Фаза 1. MVP: вертикальный срез (tray + popup + базовые метрики + polling)
**Цель:** собрать минимально рабочий продукт end‑to‑end: .NET sidecar + Tauri v2 UI + tray, чтобы показать базовые метрики 5h/weekly (weekly = rolling 7 days) и живое обновление.
**Результат:** приложение запускается на Windows/Linux, есть tray‑иконка и popup; UI показывает базовые метрики (даже если из тестовых/упрощённых источников), есть автообновление 30–300s и ручной refresh с debounce 10s; sidecar сохраняет последние снимки в SQLite; реализован fallback для Linux DE (меню **Open Dashboard** и `usagebar --show` из .NET CLI).
**Риски/зависимости:** lifecycle sidecar (spawn/kill/restart), стабильность IPC/HTTP; ограничения tray клика в Linux DE.

### Список задач Фазы 1 (детально, с примерами)
**Task 1 — Каркас проекта под архитектуру (backend + frontend)**  
Описание: разложить структуру по `docs/ARCHITECTURE.md`, чтобы сразу не ломать будущие фазы.
- Subtask 1.1: Создать solution и Web API проект в `src/backend/UsageBar.Api`.
- Subtask 1.2: Создать Tauri v2 + Vue в `src/frontend`.
- Subtask 1.3: Зафиксировать имена артефактов (usagebar CLI, usagebar-sidecar sidecar, UsageBar GUI) в README/конфигах.

```bash
mkdir -p src/backend src/frontend
dotnet new sln -n UsageBar
dotnet new web -n UsageBar.Api -o src/backend/UsageBar.Api
dotnet sln UsageBar.sln add src/backend/UsageBar.Api/UsageBar.Api.csproj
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
Описание: заложить SQLite сразу, хранить последний снимок и “сырые” окна.
- Subtask 3.1: Определить путь БД по ОС (`~/.config/usagebar/usagebar.db`, `%APPDATA%\\UsageBar\\usagebar.db`).
- Subtask 3.2: Создать схему таблиц `usage_snapshot` (минимум для MVP).
- Subtask 3.3: Репозиторий записи/чтения последнего статуса.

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
- Subtask 7.1: `/health` — ok.
- Subtask 7.2: `/status` — читает последний снимок из SQLite.
- Subtask 7.3: `/refresh` — триггерит обновление с debounce.

```csharp
var token = Guid.NewGuid().ToString("N");
app.Use(async (ctx, next) => {
    if (ctx.Request.Path.StartsWithSegments("/health")) { await next(); return; }
    if (ctx.Request.Headers["X-Usagebar-Token"] != token) { ctx.Response.StatusCode = 401; return; }
    await next();
});

app.MapGet("/status", async () => Results.Ok(await repo.GetLatestAsync()));
Console.WriteLine($"USAGEBAR_PORT={port};TOKEN={token}");
```

**Task 8 — CLI usagebar (serve/status/refresh/--show)**  
Описание: один .NET‑бинарник с двумя режимами: daemon и CLI.
- Subtask 8.1: `serve` — стартует API и печатает PORT/TOKEN.
- Subtask 8.2: `status`/`refresh` — используют те же сервисы и SQLite.
- Subtask 8.3: `--show` — запускает GUI (Tauri app) через `Process.Start`.

```csharp
if (args.Contains("--show")) {
    // В dev можно читать путь из USAGEBAR_UI_PATH, в prod — из install location.
    var uiPath = Environment.GetEnvironmentVariable("USAGEBAR_UI_PATH") ?? "UsageBar";
    Process.Start(new ProcessStartInfo { FileName = uiPath, UseShellExecute = true });
}
```

**Task 9 — Tauri v2: tray + popup + blur**  
Описание: клики по tray открывают/закрывают окно, меню “Open Dashboard”.
- Subtask 9.1: Трей‑иконка с обработчиком клика (toggle).
- Subtask 9.2: Контекстное меню с “Open Dashboard”.
- Subtask 9.3: Auto‑close on blur (WindowEvent::Focused(false)).

```rust
let tray = tauri::tray::TrayIconBuilder::new()
    .menu(&tray_menu)
    .on_tray_icon_event(|app, event| {
        if let tauri::tray::TrayIconEvent::Click { .. } = event {
            toggle_window(app);
        }
    })
    .build(&app_handle)?;

window.on_window_event(|event| {
    if let tauri::WindowEvent::Focused(false) = event {
        let _ = window.hide();
    }
});
```

**Task 10 — Lifecycle sidecar в Tauri**  
Описание: Tauri запускает sidecar, читает stdout, перезапускает при падении.
- Subtask 10.1: Spawn sidecar с `serve`.
- Subtask 10.2: Парсинг `USAGEBAR_PORT/TOKEN` из stdout.

```rust
let line = line?;
if line.contains("USAGEBAR_PORT=") { /* parse and store */ break; }
```

**Task 11 — Vue UI: таблица метрик + polling**  
Описание: минимальный UI с таблицей, last update, refresh.
- Subtask 11.1: API клиент с токеном.
- Subtask 11.2: Polling (30–300s), ручной refresh.
- Subtask 11.3: Таблица provider/model + 5h/week.

```ts
const status = ref<StatusResponse | null>(null);

async function fetchStatus() {
  status.value = await api.get("/status").json();
}

setInterval(fetchStatus, ms);
```

**Task 12 — Smoke‑проверки MVP**  
Описание: минимум ручных проверок на Windows/Linux.
- Subtask 12.1: `usagebar serve` + `curl /status`.
- Subtask 12.2: Tauri app: tray toggle, auto‑close on blur.
- Subtask 12.3: `usagebar --show` открывает GUI.

```bash
usagebar serve
curl -H "X-Usagebar-Token: <token>" http://127.0.0.1:<port>/status
usagebar --show
```

## [ ] Фаза 2. MVP: реальные источники данных (Claude Code + Codex CLI)
**Цель:** подключить два MVP‑провайдера из локальных логов и обеспечить корректные окна 5h/weekly.
**Результат:** корректный статус по Claude Code и Codex CLI, отображение usage/лимитов и reset‑таймеров; **базовые CLI команды MVP** (`usagebar status`, `usagebar refresh`, `usagebar serve`, `usagebar --show`) работают и используют те же расчёты, что и UI; поддержан формат вывода `--json`.
**Риски/зависимости:** вариативность форматов JSONL логов, доступ к путям в разных ОС, производительность парсинга.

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

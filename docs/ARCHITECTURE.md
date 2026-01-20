# Архитектура UsageBar

> **Версия:** 1.0
> **Последнее обновление:** 20 янв 2026 (синхронизировано с phase-1-tasks.md, CONTRIBUTING.md)
> **Статус:** Документ описывает полную архитектуру. Для MVP см. `tech_debt/phase-1-tasks.md`

## Обзор

UsageBar состоит из трёх основных компонентов:

```
┌────────────────────────────────────────────────────────────────┐
│                         Tauri Shell                             │
│  ┌─────────────┐                      ┌──────────────────┐     │
│  │   Vue UI    │◄────── IPC ─────────►│  Tauri Backend   │     │
│  │  (WebView)  │                      │    (Rust)        │     │
│  └─────────────┘                      └────────┬─────────┘     │
└────────────────────────────────────────────────┼───────────────┘
                                                 │
                                          spawn/manage
                                                 │
                                                 ▼
                              ┌──────────────────────────────────┐
                              │        .NET Sidecar              │
                              │                                  │
                              │  ┌────────────┐ ┌─────────────┐  │
                              │  │ HTTP API   │ │    CLI      │  │
                              │  │ (serve)    │ │ (status)    │  │
                              │  └─────┬──────┘ └──────┬──────┘  │
                              │        │               │         │
                              │        └───────┬───────┘         │
                              │                ▼                 │
                              │  ┌─────────────────────────────┐ │
                              │  │      Core Services          │ │
                              │  │  - UsageAggregator          │ │
                              │  │  - WindowCalculator         │ │
                              │  │  - NotificationService      │ │
                              │  └─────────────┬───────────────┘ │
                              │                ▼                 │
                              │  ┌─────────────────────────────┐ │
                              │  │     Provider Adapters       │ │
                              │  │  - ClaudeCodeProvider       │ │
                              │  │  - CodexCliProvider         │ │
                              │  │  - CursorProvider           │ │
                              │  └─────────────┬───────────────┘ │
                              │                ▼                 │
                              │  ┌─────────────────────────────┐ │
                              │  │        Storage              │ │
                              │  │  - SQLite (history)         │ │
                              │  │  - JSON (config/cache)      │ │
                              │  └─────────────────────────────┘ │
                              └──────────────────────────────────┘
```

## Компоненты

### 1. Tauri Shell

**Ответственность:**
- Tray-иконка и контекстное меню
- Popup-окно (WebView)
- Управление lifecycle sidecar
- Передача port/token от sidecar в UI

**Ключевые файлы:**
```
src/frontend/src-tauri/
├── src/
│   ├── main.rs           # Entry point
│   ├── tray.rs           # Tray icon и меню
│   ├── sidecar.rs        # Spawn/kill sidecar
│   └── commands.rs       # Tauri commands
├── Cargo.toml
└── tauri.conf.json
```

### 2. Vue UI

**Ответственность:**
- Отображение usage по моделям
- Графики (день/неделя/месяц)
- Настройки

**Ключевые файлы:**
```
src/frontend/src/
├── components/
│   ├── UsageTable.vue    # Таблица usage
│   ├── UsageChart.vue    # Графики
│   └── CountdownTimer.vue
├── stores/
│   └── usage.ts          # Pinia store
├── api/
│   └── sidecar.ts        # HTTP клиент
└── App.vue
```

### 3. .NET Sidecar

**Ответственность:**
- Сбор данных от провайдеров
- Агрегация и расчёт окон (5h/week)
- Хранение истории
- HTTP API для UI
- CLI интерфейс

**Архитектура (Clean Architecture):**
```
src/backend/
├── UsageBar.Api/              # Presentation Layer
│   ├── Controllers/
│   ├── Endpoints/             # Minimal API endpoints
│   └── Program.cs
├── UsageBar.Application/      # Application Layer
│   ├── Services/
│   │   ├── UsageAggregator.cs
│   │   └── NotificationService.cs
│   ├── DTOs/
│   └── Interfaces/
├── UsageBar.Domain/           # Domain Layer
│   ├── Entities/
│   │   ├── UsageRecord.cs
│   │   └── Provider.cs
│   ├── ValueObjects/
│   │   └── TimeWindow.cs
│   └── Interfaces/
│       └── IUsageProvider.cs
├── UsageBar.Infrastructure/   # Infrastructure Layer
│   ├── Providers/
│   │   ├── ClaudeCodeProvider.cs
│   │   ├── CodexCliProvider.cs
│   │   └── CursorProvider.cs
│   ├── Persistence/
│   │   ├── UsageDbContext.cs
│   │   └── Repositories/
│   └── Logging/
└── UsageBar.Tests/
```

## Потоки данных

### Polling Flow

```
┌─────────┐    poll     ┌───────────────┐   parse    ┌──────────────┐
│ Polling │───────────►│    Provider   │──────────►│   Aggregator │
│ Service │            │ (ClaudeCode)  │           │              │
└─────────┘            └───────────────┘           └──────┬───────┘
                                                          │
                       ┌───────────────┐                  │ store
                       │  Notification │◄─────────────────┤
                       │    Service    │   check          │
                       └───────────────┘   thresholds     ▼
                                                   ┌──────────────┐
                                                   │    SQLite    │
                                                   │   (history)  │
                                                   └──────────────┘
```

### UI Update Flow

```
┌─────────┐   HTTP GET    ┌─────────────┐   query    ┌──────────────┐
│  Vue UI │──────────────►│  HTTP API   │──────────►│  Aggregator  │
└────┬────┘  /api/status  └─────────────┘           └──────────────┘
     │                                                      │
     │                                                      │
     │◄─────────────────── JSON Response ──────────────────┘
     │
     ▼
┌─────────────────────────────────────────────┐
│ {                                           │
│   "providers": [{                           │
│     "name": "Claude Code",                  │
│     "models": [{                            │
│       "name": "claude-sonnet-4",            │
│       "usage5h": { "used": 150, "limit": 200 },
│       "usageWeek": { "used": 500, "limit": 1000 },
│       "resetIn5h": "PT2H30M",               │
│       "resetInWeek": "P3DT12H"              │
│     }]                                      │
│   }],                                       │
│   "lastUpdated": "2026-01-18T12:00:00Z"    │
│ }                                           │
└─────────────────────────────────────────────┘
```

## Провайдеры

### Интерфейс провайдера

```csharp
public interface IUsageProvider
{
    string Name { get; }
    bool IsAvailable { get; }
    ProviderAuthState AuthState { get; }

    Task<IReadOnlyList<UsageRecord>> FetchUsageAsync(
        CancellationToken ct = default);

    Task<bool> ValidateAsync(CancellationToken ct = default);
}
```

### Claude Code Provider (MVP)

**Источник:** CLI команды `claude usage` (с вариантами: `--json`, `/usage`)

**Метод получения:**
1. Binary Discovery: поиск `claude` в PATH
2. Feature Detection: пробуем команды по приоритету (JSON → text)
3. Парсинг: JSON parser (приоритет) → Text regex parser (fallback)
4. Нормализация к `UsageSnapshot`

**Примерный формат JSON вывода:**
```json
{
  "session": {
    "used_pct": 0.15,
    "limit_tokens": 500,
    "reset_at": "2026-01-19T15:00:00Z"
  },
  "weekly": {
    "used_pct": 0.45,
    "limit_tokens": 3500,
    "reset_at": "2026-01-24T00:00:00Z"
  }
}
```

### Codex CLI Provider (MVP)

**Источник:** CLI команды `codex usage` (с вариантами: `--json`, `/usage`)

**Метод получения:** аналогично Claude Code Provider

## Хранение данных

### SQLite Schema

**MVP: кеширование snapshots (не детальные события)**

```sql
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

CREATE INDEX IF NOT EXISTS idx_usage_snapshot_updated
ON usage_snapshot(updated_at);
```

**Примечание:** `usage_snapshot` хранит **последний** снимок (UPSERT по provider/model). Для истории (Фаза 3+) добавляется append-only таблица `usage_snapshot_history`, а для ускорения графиков (Фаза 4) — агрегаты по часам/дням.

### Конфигурация (JSON)

```
~/.config/usagebar/config.json   (Linux)
%APPDATA%\UsageBar\config.json   (Windows)
```

## IPC: Tauri ↔ Sidecar

### Startup Sequence

1. Tauri запускает sidecar: `usagebar-sidecar serve` (alias на основной бинарник `usagebar`)
2. Sidecar выводит в stdout: `{"port": 54321, "token": "abc123"}`
3. Tauri парсит и сохраняет port/token
4. Tauri передаёт в WebView через Tauri commands
5. Vue UI использует для HTTP запросов

### HTTP API Endpoints

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/api/status` | Текущий usage всех провайдеров |
| GET | `/api/status/{provider}` | Usage конкретного провайдера (опционально) |
| GET | `/api/history?period=day\|week\|month` | История для графиков |
| GET | `/api/snapshots?page=1&limit=50` | История снапшотов для Dashboard (v1.1) |
| GET | `/api/export?format=csv\|json&period=month` | Экспорт истории (v1.1) |
| POST | `/api/refresh` | Принудительное обновление |
| GET | `/api/config` | Текущая конфигурация |
| PUT | `/api/config` | Обновить конфигурацию |
| GET | `/health` | Health check |

### Авторизация

Все запросы требуют заголовок:
```
Authorization: Bearer <token>
```

Token генерируется sidecar при старте и передаётся только в Tauri UI.

## Расширяемость

### Добавление нового провайдера

1. Создать класс, реализующий `IUsageProvider`
2. Зарегистрировать в DI контейнере
3. Добавить конфигурацию в `config.json`

```csharp
// UsageBar.Infrastructure/Providers/NewProvider.cs
public class NewProvider : IUsageProvider
{
    public string Name => "New Provider";
    // ...
}

// Program.cs
services.AddSingleton<IUsageProvider, NewProvider>();
```

## Версионирование

Приложение использует **семантическое версионирование** ([SemVer](https://semver.org/)):

### Форматы версий

| Формат | Пример | Назначение |
|--------|--------|------------|
| `X.Y.Z` | `1.0.0` | Стабильные релизы |
| `X.Y.Z.W` | `1.2.3.1` | Hotfix/срочные исправления |

### Компоненты версии

- **X (Major)** — breaking changes, несовместимые изменения API
- **Y (Minor)** — новая функциональность (обратно совместимая)
- **Z (Patch)** — исправления ошибок
- **W (Hotfix)** — срочные исправления между patch-релизами

### Источник версии

Версия определяется из **git тегов**:

```bash
# Создание релиза
git tag -a v1.0.0 -m "Release 1.0.0"

# CI извлекает версию и передаёт в сборку
dotnet build /p:Version=1.0.0
```

### Интеграция компонентов

| Компонент | Источник версии |
|-----------|-----------------|
| .NET Sidecar | `Directory.Build.props` + CI |
| Tauri App | `tauri.conf.json` + CI |
| Vue UI | `package.json` (синхронизировано) |

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <Version>$(CI_VERSION)</Version>
</PropertyGroup>
```

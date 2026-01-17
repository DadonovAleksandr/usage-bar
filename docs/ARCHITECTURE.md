# Архитектура UsageBar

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
└────┬────┘  /api/usage   └─────────────┘           └──────────────┘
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

### Claude Code Provider

**Источник:** `~/.claude/projects/**/claude_logs/*.jsonl`

**Формат записи:**
```json
{
  "timestamp": "2026-01-18T10:30:00Z",
  "model": "claude-sonnet-4",
  "inputTokens": 1500,
  "outputTokens": 500,
  "cacheReadTokens": 200,
  "cacheWriteTokens": 100
}
```

### Codex CLI Provider

**Источник:** `~/.codex/sessions/*.jsonl`

## Хранение данных

### SQLite Schema

```sql
CREATE TABLE usage_records (
    id INTEGER PRIMARY KEY,
    provider TEXT NOT NULL,
    model TEXT NOT NULL,
    timestamp TEXT NOT NULL,
    input_tokens INTEGER,
    output_tokens INTEGER,
    cache_read_tokens INTEGER,
    cache_write_tokens INTEGER,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_usage_provider_timestamp
ON usage_records(provider, timestamp);

CREATE TABLE aggregated_usage (
    id INTEGER PRIMARY KEY,
    provider TEXT NOT NULL,
    model TEXT NOT NULL,
    bucket_type TEXT NOT NULL,  -- 'hour' | 'day'
    bucket_start TEXT NOT NULL,
    total_tokens INTEGER,
    UNIQUE(provider, model, bucket_type, bucket_start)
);
```

### Конфигурация (JSON)

```
~/.config/usagebar/config.json   (Linux)
%APPDATA%\UsageBar\config.json   (Windows)
```

## IPC: Tauri ↔ Sidecar

### Startup Sequence

1. Tauri запускает sidecar: `usagebar-sidecar serve`
2. Sidecar выводит в stdout: `{"port": 54321, "token": "abc123"}`
3. Tauri парсит и сохраняет port/token
4. Tauri передаёт в WebView через Tauri commands
5. Vue UI использует для HTTP запросов

### HTTP API Endpoints

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/api/usage` | Текущий usage всех провайдеров |
| GET | `/api/usage/{provider}` | Usage конкретного провайдера |
| GET | `/api/history?period=day\|week\|month` | История для графиков |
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

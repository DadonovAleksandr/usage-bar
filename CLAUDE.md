# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Обзор проекта

**UsageBar** — кроссплатформенный tray-monitor для отслеживания usage/лимитов AI-инструментов (Claude Code, Codex CLI, Cursor, Gemini) с графиками использования (день/неделя/месяц).

## Технологический стек

| Компонент | Технология |
|-----------|------------|
| Desktop shell | Tauri 2 (tray + popup) |
| Frontend UI | Vue.js + Vite |
| Backend sidecar | .NET 10 (self-contained single-file) |
| База данных | SQLite (история usage) |
| Конфигурация | JSON |
| Логирование | NLog |
| Графики | Vue charting library |

## Архитектура

```
┌─────────────┐     IPC/HTTP      ┌──────────────────┐
│  Tauri App  │ ◄───────────────► │  .NET Sidecar    │
│  (Vue UI)   │   localhost:port  │  (usagebar CLI)  │
└─────────────┘                   └──────────────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    ▼                     ▼                     ▼
            claude usage CLI      codex usage CLI       cursor.com/api
            (JSON/text parser)    (JSON/text parser)    (HTTP + cookies)
```

### Режимы .NET sidecar

- `usagebar serve` — HTTP API для Tauri UI (выводит JSON в stdout: `{"port":12345,"token":"abc123"}`)
- `usagebar status` — краткий статус по провайдерам (CLI)
- `usagebar status --json` — JSON вывод для скриптов
- `usagebar refresh` — принудительное обновление данных
- `usagebar --show` — открыть popup (fallback для Linux)

### HTTP API

API использует авторизацию через Bearer токен и `/api/` префикс:
- `GET /health` — проверка здоровья (без авторизации)
- `GET /api/status` — текущий статус всех провайдеров
- `POST /api/refresh` — принудительное обновление данных

Заголовок: `Authorization: Bearer <token>`

### Расположение данных

- **Linux**: `~/.config/usagebar/`
- **Windows**: `%APPDATA%\UsageBar\`

## Команды разработки

### .NET sidecar (когда будет создан)

```bash
# Сборка
dotnet build

# Запуск в режиме API
dotnet run -- serve

# Запуск CLI
dotnet run -- status

# Тесты
dotnet test

# Публикация self-contained
dotnet publish -c Release -r win-x64 --self-contained true /p:PublishSingleFile=true
dotnet publish -c Release -r linux-x64 --self-contained true /p:PublishSingleFile=true
```

### Tauri + Vue frontend (когда будет создан)

```bash
# Установка зависимостей
npm install

# Разработка
npm run tauri dev

# Сборка
npm run tauri build
```

## Провайдеры usage данных

### MVP: CLI-first подход (единственный способ)

**Критично:** для MVP используется ТОЛЬКО запуск CLI-команд. Никакого парсинга JSONL-логов или прямого обращения к Web API.

| Провайдер | Источник | Метод | Scope |
|-----------|----------|-------|-------|
| Claude Code | CLI `claude usage` | Binary Discovery + Feature Detection + JSON/Text Parser | **MVP** |
| Codex CLI | CLI `codex usage` | Binary Discovery + Feature Detection + JSON/Text Parser | **MVP** |
| Cursor | `cursor.com/api/usage` | HTTP API + Session cookies | v1.1 |
| Gemini CLI | CLI `gemini usage` | OAuth через gcloud | v1.2+ |

**Поток данных для MVP:**
1. **Binary Discovery**: поиск `claude`/`codex` в PATH
2. **Feature Detection**: цепочка попыток команд (JSON → text)
3. **CLI Execution**: запуск с таймаутом (PTY fallback если нужен)
4. **Парсинг**: JSON parser (приоритет) → Text regex parser (fallback)
5. **Нормализация**: к единой структуре `UsageSnapshot`
6. **Кеширование**: snapshots в SQLite

**Важно:** приложение НЕ хранит API keys и НЕ обращается к web API напрямую (для MVP). Предполагается, что пользователь уже авторизован в CLI.

## Ключевые концепции

### Метрики usage

- **5-часовое окно**: скользящий лимит за последние 5 часов
- **Недельное окно**: скользящий лимит за неделю
- Для каждой метрики: `использовано/лимит + таймер до ресета`

### Polling и уведомления

- Адаптивный polling с debouncing
- Пороговые уведомления (70%/90%) с anti-spam cooldown (5 мин)
- Ручной refresh с защитой от частых запросов

### Linux DE fallback

Для GNOME и проблемных DE без поддержки клика по tray:
1. Контекстное меню "Open Dashboard"
2. Глобальный хоткей
3. CLI команда `usagebar --show`

## Версионирование

- Версия определяется через git теги: `X.Y.Z` или `X.Y.Z.W`
- Метаданные в `Directory.Build.props`
- CI передаёт версию через `/p:Version /p:AssemblyVersion /p:FileVersion`

## Идентификаторы

- **Bundle ID**: `com.usagebar.app`
- **Продукт**: UsageBar
- **Sidecar**: `usagebar-sidecar`

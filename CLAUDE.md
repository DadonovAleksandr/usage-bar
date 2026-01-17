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
            ~/.claude/logs        ~/.codex/sessions      cursor.com/api
            (JSONL парсинг)       (JSONL парсинг)        (HTTP + cookies)
```

### Режимы .NET sidecar

- `usagebar serve` — HTTP API для Tauri UI (выводит port/token в stdout)
- `usagebar status` — краткий статус по провайдерам (CLI)
- `usagebar refresh` — принудительное обновление данных
- `usagebar --show` — открыть popup (fallback для Linux)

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

| Провайдер | Источник | Авторизация | Scope |
|-----------|----------|-------------|-------|
| Claude Code | `~/.claude/projects/**/claude_logs/*.jsonl` | Не требуется | MVP |
| Codex CLI | `~/.codex/sessions/*.jsonl` | Не требуется | MVP |
| Cursor | `cursor.com/api/usage` | Session cookies | v1.1 |
| Gemini CLI | gcloud credentials | OAuth | v1.2+ |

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

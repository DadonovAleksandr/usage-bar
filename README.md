# UsageBar

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue.svg)]()
[![.NET](https://img.shields.io/badge/.NET-10-purple.svg)]()
[![Tauri](https://img.shields.io/badge/Tauri-2-orange.svg)]()

Кроссплатформенный tray-monitor для отслеживания usage/лимитов AI-инструментов с графиками использования.

> **Примечание:** Проект находится в стадии разработки. UI скриншоты будут добавлены после реализации MVP.

## Возможности

- **Tray-иконка** с индикацией статуса (нормальный/предупреждение/критический)
- **Popup-окно** с детальной информацией по моделям
- **Две метрики** для каждой модели: 5-часовое и недельное окно
- **Countdown** до сброса лимитов
- **Графики** использования за сутки/неделю/месяц
- **Уведомления** при достижении пороговых значений (70%, 90%)
- **CLI-интерфейс** для скриптов и интеграций

## Поддерживаемые провайдеры

| Провайдер | Статус | Источник данных |
|-----------|--------|-----------------|
| Claude Code | MVP | CLI команды (`claude usage`) |
| Codex CLI | MVP | CLI команды (`codex usage`) |
| Cursor | v1.1 | API + cookies |
| Gemini CLI | v1.2+ | OAuth |

## Установка

### Windows

Скачайте последний релиз `UsageBar-x.x.x-win-x64.msi` со страницы [Releases](https://github.com/DadonovAleksandr/usage-bar/releases).

### Linux

```bash
# AppImage
chmod +x UsageBar-x.x.x-linux-x64.AppImage
./UsageBar-x.x.x-linux-x64.AppImage

# Или .deb (Debian/Ubuntu)
sudo dpkg -i UsageBar-x.x.x-linux-x64.deb
```

> **Примечание для GNOME**: Для работы tray-иконки установите расширение [AppIndicator](https://extensions.gnome.org/extension/615/appindicator-support/).

> **Проблемы на Linux?** См. [docs/LINUX-TROUBLESHOOTING.md](docs/LINUX-TROUBLESHOOTING.md).

## Использование

### GUI

После запуска приложение появится в системном трее. Кликните на иконку для открытия popup-окна с детальной информацией.

### CLI

```bash
# Показать текущий статус
usagebar status

# Принудительно обновить данные
usagebar refresh

# Запустить API-сервер (для Tauri UI)
usagebar serve

# Открыть popup (Linux fallback)
usagebar --show

# JSON вывод для скриптов
usagebar status --json

# Диагностика проблем
usagebar doctor
```

### HTTP API

API-сервер (запускается через `usagebar serve`) выводит JSON при старте:
```json
{"port":12345,"token":"abc123"}
```

**Эндпоинты:**
- `GET /health` — проверка здоровья (без авторизации)
- `GET /api/status` — текущий статус всех провайдеров
- `POST /api/refresh` — принудительное обновление данных

**Авторизация:** Bearer токен в заголовке `Authorization: Bearer <token>`

## Конфигурация

Файл конфигурации расположен:
- **Windows**: `%APPDATA%\UsageBar\config.json`
- **Linux**: `~/.config/usagebar/config.json`

```json
{
  "providers": {
    "claudeCode": { "enabled": true },
    "codexCli": { "enabled": true }
  },
  "notifications": {
    "thresholds": [70, 90],
    "cooldownMinutes": 5
  },
  "polling": {
    "intervalSeconds": 60,
    "adaptiveEnabled": true
  },
  "appearance": {
    "theme": "system",
    "trayStyle": "icon-percent"
  }
}
```

## Разработка

### Требования

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js 20+](https://nodejs.org/)
- [Rust](https://rustup.rs/) (для Tauri)

### Сборка

```bash
# Клонирование
git clone https://github.com/DadonovAleksandr/usage-bar.git
cd usage-bar

# Backend (.NET sidecar)
cd src/backend
dotnet build
dotnet test

# Frontend (Tauri + Vue)
cd src/frontend
npm install
npm run tauri dev
```

Подробнее см. [CONTRIBUTING.md](CONTRIBUTING.md).

### Документация для разработчиков

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — архитектура системы, компоненты, потоки данных
- [docs/UI-SPECIFICATION.md](docs/UI-SPECIFICATION.md) — детальная UI/UX спецификация в стиле CodexBar
- [tech_debt/ui-implementation-tasks.md](tech_debt/ui-implementation-tasks.md) — чек-лист UI компонентов (9 компонентов, 40+ subtasks)
- [docs/CONFIGURATION.md](docs/CONFIGURATION.md) — настройка и конфигурация
- [docs/LINUX-TROUBLESHOOTING.md](docs/LINUX-TROUBLESHOOTING.md) — решение проблем на Linux
- [tech_debt/PLAN.md](tech_debt/PLAN.md) — план разработки по фазам

## Архитектура

```
┌─────────────┐     HTTP/IPC      ┌──────────────────┐
│  Tauri App  │ ◄───────────────► │  .NET Sidecar    │
│  (Vue UI)   │   localhost:port  │  (usagebar CLI)  │
└─────────────┘                   └──────────────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    ▼                     ▼                     ▼
            claude usage CLI      codex usage CLI       cursor.com/api
```

## Roadmap

- [x] Спецификация и архитектура
- [ ] MVP: Tray + popup + базовые метрики
- [ ] История и графики
- [ ] Мульти-провайдерность
- [ ] CLI расширенные команды
- [ ] Автообновление

## Лицензия

[MIT](LICENSE) © 2026 DadonovAleksandr

## Благодарности

Проект вдохновлён:
- [ClaudeBar](https://github.com/tddworks/ClaudeBar)
- [CodexBar](https://github.com/steipete/CodexBar)
- [usage-indicator](https://github.com/Xevion/usage-indicator)
- [claude-monitor](https://github.com/xikxp1/claude-monitor)

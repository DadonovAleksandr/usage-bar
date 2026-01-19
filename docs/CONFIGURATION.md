# Конфигурация UsageBar

## Расположение файлов

| Платформа | Конфигурация | Данные | Логи |
|-----------|--------------|--------|------|
| Windows | `%APPDATA%\UsageBar\config.json` | `%APPDATA%\UsageBar\data.db` | `%APPDATA%\UsageBar\logs\` |
| Linux | `~/.config/usagebar/config.json` | `~/.config/usagebar/data.db` | `~/.config/usagebar/logs/` |

## Структура конфигурации

```json
{
  "version": 1,

  "providers": {
    "claudeCode": {
      "enabled": true,
      "binaryPath": ""
    },
    "codexCli": {
      "enabled": true,
      "binaryPath": ""
    },
    "cursor": {
      "enabled": false,
      "sessionToken": ""
    }
  },

  "polling": {
    "intervalSeconds": 60,
    "adaptiveEnabled": true,
    "minIntervalSeconds": 30,
    "maxIntervalSeconds": 300
  },

  "notifications": {
    "enabled": true,
    "thresholds": [70, 90],
    "cooldownMinutes": 5,
    "sound": false
  },

  "appearance": {
    "theme": "system",
    "trayStyle": "icon-percent",
    "language": "ru"
  },

  "system": {
    "autostart": false,
    "minimizeToTray": true,
    "hotkey": ""
  },

  "api": {
    "port": 0,
    "bindAddress": "127.0.0.1"
  }
}
```

## Параметры

### providers

#### claudeCode

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `enabled` | boolean | `true` | Включить провайдер |
| `binaryPath` | string | `""` | Путь к бинарнику (автоопределение через PATH по умолчанию) |

**CLI команды** (пробуются автоматически):
- `claude usage --json`
- `claude usage`
- `claude /usage`

#### codexCli

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `enabled` | boolean | `true` | Включить провайдер |
| `binaryPath` | string | `""` | Путь к бинарнику (автоопределение через PATH по умолчанию) |

**CLI команды** (пробуются автоматически):
- `codex usage --json`
- `codex usage`
- `codex /usage`

#### cursor

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `enabled` | boolean | `false` | Включить провайдер |
| `sessionToken` | string | `""` | Session token из cookies (см. ниже) |

### polling

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `intervalSeconds` | int | `60` | Базовый интервал опроса |
| `adaptiveEnabled` | boolean | `true` | Адаптивный polling |
| `minIntervalSeconds` | int | `30` | Минимальный интервал (при активности) |
| `maxIntervalSeconds` | int | `300` | Максимальный интервал (при простое) |

**Адаптивный polling:**
- При высоком usage (>70%) — интервал уменьшается
- При низком usage (<30%) — интервал увеличивается
- При изменениях — немедленное обновление

### notifications

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `enabled` | boolean | `true` | Показывать уведомления |
| `thresholds` | int[] | `[70, 90]` | Пороги срабатывания (%) |
| `cooldownMinutes` | int | `5` | Anti-spam интервал |
| `sound` | boolean | `false` | Звуковое уведомление |

### appearance

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `theme` | string | `"system"` | Тема: `light`, `dark`, `system` |
| `trayStyle` | string | `"icon-percent"` | Стиль иконки (см. ниже) |
| `language` | string | `"ru"` | Язык: `ru`, `en` |

**Стили tray-иконки:**
- `icon` — только иконка
- `percent` — только процент
- `icon-percent` — иконка + процент
- `monochrome` — монохромная иконка

### system

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `autostart` | boolean | `false` | Автозапуск при старте системы |
| `minimizeToTray` | boolean | `true` | Сворачивать в трей |
| `hotkey` | string | `""` | Глобальный хоткей (например `Ctrl+Shift+U`) |

### api

| Параметр | Тип | По умолчанию | Описание |
|----------|-----|--------------|----------|
| `port` | int | `0` | Порт API (0 = автовыбор) |
| `bindAddress` | string | `"127.0.0.1"` | Адрес привязки |

## Переменные окружения

| Переменная | Описание |
|------------|----------|
| `USAGEBAR_CONFIG_PATH` | Путь к файлу конфигурации |
| `USAGEBAR_DATA_PATH` | Путь к папке данных |
| `USAGEBAR_LOG_LEVEL` | Уровень логирования: `Debug`, `Info`, `Warning`, `Error` |

## Получение токенов

### Cursor Session Token

1. Откройте https://cursor.com в браузере
2. Войдите в аккаунт
3. Откройте DevTools (F12) → Application → Cookies
4. Скопируйте значение cookie `WorkosCursorSessionToken`
5. Вставьте в `config.json` → `providers.cursor.sessionToken`

## CLI управление конфигурацией

```bash
# Показать текущую конфигурацию
usagebar config show

# Установить значение
usagebar config set polling.intervalSeconds 120

# Сбросить к значениям по умолчанию
usagebar config reset

# Открыть файл конфигурации в редакторе
usagebar config edit
```

## Примеры

### Только Claude Code с частым polling

```json
{
  "providers": {
    "claudeCode": {
      "enabled": true,
      "binaryPath": ""
    },
    "codexCli": { "enabled": false },
    "cursor": { "enabled": false }
  },
  "polling": {
    "intervalSeconds": 30,
    "adaptiveEnabled": false
  }
}
```

### Минимальные уведомления

```json
{
  "notifications": {
    "enabled": true,
    "thresholds": [90],
    "cooldownMinutes": 15
  }
}
```

### Для статус-бара (waybar/polybar)

```bash
# Получить JSON для скриптов
usagebar status --json

# Формат для waybar
usagebar status --waybar
```

# Фаза 8 — Nice-to-have и качество продукта (детальные задачи)

Ниже — детальный план задач и подзадач для Фазы 8. Каждая подзадача содержит описание и пример (код/конфиг/команда), чтобы было понятно, что именно нужно реализовать.

**Количество задач:** 11

✅ **UI Implementation:** [ui-implementation-tasks.md](ui-implementation-tasks.md) — Компонент 9 (Advanced Features: темы, кастомизация, keyboard shortcuts)

---

## 1. Конфигурация и настройки для новых возможностей
**Цель:** добавить параметры для стилей иконки, daemon-кэша, расширенных форматов CLI и автообновлений.

### 1.1 Расширить модель конфигурации
**Описание:** добавить поля для `tray.iconStyle`, `cache.enabled`, `cache.ttlMinutes`, `updates.autoCheck`, `updates.channel`. URL канала обновлений пока плейсхолдер.

**Пример (`config.json`):**
```json
{
  "tray": { "iconStyle": "mono" },
  "cache": { "enabled": true, "ttlMinutes": 15 },
  "updates": { "autoCheck": true, "channel": "stable" }
}
```

### 1.2 Валидировать и нормализовать конфиг на старте
**Описание:** привести невалидные значения к дефолтам, логировать отклонения.

**Пример (C#):**
```csharp
public enum TrayIconStyle { Mono, Percent, IconPercent }

public sealed record AppConfig
{
    public TrayConfig Tray { get; init; } = new();
    public CacheConfig Cache { get; init; } = new();
    public UpdateConfig Updates { get; init; } = new();
}

public sealed record TrayConfig
{
    public TrayIconStyle IconStyle { get; init; } = TrayIconStyle.Mono;
}
```

### 1.3 Добавить UI-переключатели в настройках
**Описание:** UI должен сохранять значения в `config.json` через API и показывать текущий выбор.

**🎨 Использовать:** `frontend-design` skill

**Пример (Vue):**
```ts
await api.updateConfig({ tray: { iconStyle: "percent" } });
```

---

## 2. Стили иконки в трее (mono / percent / icon+percent)
**Цель:** предоставить пользователю несколько визуальных вариантов иконки.

**🎨 Использовать:** `frontend-design` skill

### 2.1 Ввести сервис рендера иконки
**Описание:** единая функция получает `style`, `percent`, `theme`, `dpi`, возвращает PNG/ICO.

**Пример (псевдокод):**
```ts
const pngBytes = await invoke("tray_render_icon", {
  style: "percent",
  percent: 72,
  theme: "light",
  scale: 2
});
```

### 2.2 Подготовить базовые SVG-ассеты
**Описание:** исходники в `src/frontend/assets/tray/` (монохром, цветной), из них собираются размеры 16/24/32/64.

**Пример (структура):**
```text
src/frontend/assets/tray/
  mono.svg
  icon.svg
```

### 2.3 Привязать стиль к состоянию usage
**Описание:** при `warning/critical` менять цвет/бейдж в соответствии с порогами.

**Пример (C#):**
```csharp
var status = percent >= 90 ? "critical" : percent >= 70 ? "warning" : "ok";
```

---

## 3. Daemon-кэш и устойчивость данных
**Цель:** UI показывает последние валидные данные даже при временной недоступности источников.

### 3.1 Ввести слой кэша снапшотов
**Описание:** при каждом обновлении сохранять `UsageSnapshot` в SQLite. JSON-файл используется только для быстрого холодного старта (читается до инициализации SQLite).

**Сценарии использования:**
- **SQLite** — основное хранилище, используется после инициализации
- **JSON** (`cache/latest.json`) — копия последнего снапшота для мгновенного отображения при старте UI до готовности SQLite

**Пример (C#):**
```csharp
public sealed record UsageSnapshot(DateTimeOffset CapturedAt, UsageSummary Summary);

// Сохранение в оба хранилища
await _sqliteStore.UpsertAsync(snapshot);
await _jsonCache.WriteLatestAsync(snapshot); // для быстрого старта
```

### 3.2 Добавить TTL/статус устаревания
**Описание:** если `CapturedAt` старше `ttlMinutes`, UI помечает данные как stale.

**Пример (C#):**
```csharp
var isStale = DateTimeOffset.UtcNow - snapshot.CapturedAt > ttl;
```

### 3.3 API для чтения кэша и статуса
**Описание:** эндпоинт `GET /cache/latest` возвращает snapshot + `isStale`.

**Пример (JSON ответа):**
```json
{ "isStale": false, "capturedAt": "2026-01-17T10:42:00Z", "summary": { "providers": [] } }
```

---

## 4. CLI: команда `history`
**Цель:** дать пользователю доступ к агрегированной истории day/week/month из CLI.

### 4.1 Реализовать команду и параметры
**Описание:** `usagebar history --period day|week|month [--provider X] [--model Y]` через `System.CommandLine`.

**Пример (C# System.CommandLine):**
```csharp
var periodOption = new Option<string>("--period", getDefaultValue: () => "day");
historyCommand.AddOption(periodOption);
```

### 4.2 Подключить агрегатор истории
**Описание:** переиспользовать логику из API, чтобы расчёты совпадали с UI.

**Пример (C#):**
```csharp
var points = await _historyService.GetAggregatedAsync(period, provider, model);
```

### 4.3 Поддержать вывод `--json`
**Описание:** сериализовать точки графика в массив.

**Пример (JSON):**
```json
[{ "ts": "2026-01-17", "value": 12345 }]
```

---

## 5. CLI: команда `export` (json/csv)
**Цель:** экспорт usage/истории в машиночитаемые форматы.

### 5.1 Опции формата и периода
**Описание:** `usagebar export --format json|csv --period day|week|month` через `System.CommandLine`.

**Пример (CLI):**
```bash
usagebar export --format csv --period week
```

### 5.2 CSV сериализация с заголовками
**Описание:** использовать стабильный порядок колонок и ISO-даты.

**Пример (CSV):**
```csv
date,provider,model,used,limit
2026-01-17,claude,claude-3-5,12000,25000
```

### 5.3 JSON экспорт для скриптов
**Описание:** аналогично CSV, но в массиве объектов.

**Пример (JSON):**
```json
[{ "date": "2026-01-17", "provider": "claude", "model": "claude-3-5", "used": 12000, "limit": 25000 }]
```

---

## 6. CLI: команда `doctor` (расширенная версия)
**Цель:** диагностика окружения (доступность CLI провайдеров, auth-состояния, tray/DE).

> **Связь с Фазой 2:** базовая версия команды `doctor` реализуется в Task 12 Фазы 2 и проверяет только CLI-провайдеры (claude, codex) и базовое окружение. Эта задача **расширяет** базовый doctor дополнительными проверками.

**Расширения относительно базовой версии (Фаза 2):**
- Проверка auth-состояний для провайдеров с токенами (Cursor, Gemini)
- Проверка tray/DE fallback (GNOME, KDE)
- Проверка secure storage доступности
- Рекомендации по настройке автозапуска

### 6.1 Проверка CLI провайдеров
**Описание:** проверить наличие бинарников в PATH и выполнение CLI команд (команда `doctor` через `System.CommandLine`). **Примечание:** базовая логика унаследована из Фазы 2.

**Пример (CLI вывод):**
```text
claude_cli: OK (found at /usr/local/bin/claude, `usage` command works)
codex_cli:  WARN (binary not found in PATH)
```

### 6.2 Проверка auth-состояний
**Описание:** показать текущий статус авторизации для провайдеров с токенами.

**Пример:**
```text
cursor_auth: OK (token valid)
gemini_auth: ERROR (no credentials)
```

### 6.3 Проверка tray/DE fallback
**Описание:** вывести подсказку для GNOME, если клик по tray не поддерживается.

**Пример:**
```text
tray_click: WARN (GNOME detected; use "Open Dashboard" menu or `usagebar --show`)
```

---

## 7. Статус-форматы для панелей (приоритетные → остальные)
**Цель:** упростить интеграцию с Linux панелями/баров, начиная с приоритетных форматов.

### 7.1 Добавить флаги вывода (приоритетные форматы)
**Описание:** начать с приоритетных (`--waybar` и/или `--polybar`), оставив `--i3blocks` как следующий шаг.

**Пример (waybar JSON):**
```json
{ "text": "72%", "tooltip": "Claude: 72% / 5h", "class": "warning" }
```

### 7.2 Стабильные короткие строки для polybar/i3blocks
**Описание:** минимальная строка + статусный код возврата.

**Пример (polybar):**
```text
Claude 72%
```

### 7.3 Документировать примеры конфигов
**Описание:** добавить фрагменты в README или docs.

**Пример (i3blocks):**
```ini
[usagebar]
command=usagebar status --i3blocks
interval=60
```

### 7.4 Exit code для цветовой индикации
**Описание:** возвращать exit code для интеграции с i3blocks/polybar: `0` = ok, `1` = warning, `33` = critical (urgent в i3blocks).

**Пример (C#):**
```csharp
var exitCode = maxPercent >= 90 ? 33 : maxPercent >= 70 ? 1 : 0;
Environment.Exit(exitCode);
```

**Пример использования (i3blocks):**
```ini
[usagebar]
command=usagebar status --i3blocks
interval=60
# i3blocks автоматически подсвечивает urgent при exit code 33
```

---

## 8. Структурные состояния авторизации в UI
**Цель:** единый UX для провайдеров с авторизацией.

**🎨 Использовать:** `frontend-design` skill

### 8.1 Использовать канонический `AuthState`
**Описание:** использовать **единый канонический `AuthState`**, определённый в Фазе 6. Состояния: `setup_required`, `not_logged_in`, `token_expired`, `token_refresh_failed`, `rate_limited`, `provider_unavailable`, `ok`.

> **Примечание:** Канонический `AuthState` определён в Фазе 6 (Task 1.4). Эта задача использует уже реализованную модель.

**Пример (C#):**
```csharp
public enum AuthState
{
    Ok, SetupRequired, NotLoggedIn, TokenExpired, TokenRefreshFailed, RateLimited, ProviderUnavailable
}
```

### 8.2 Маппинг ошибок провайдеров → AuthState
**Описание:** централизованная функция преобразует исключения/коды в состояние.

**Пример (C#):**
```csharp
return ex is TokenExpiredException ? AuthState.TokenExpired : AuthState.ProviderUnavailable;
```

### 8.3 UI-подсказки и CTA
**Описание:** UI показывает инструкции по логину/настройке в зависимости от состояния.

**Пример (Vue):**
```ts
const message = authState === "token_expired" ? "Re-login required" : "Check credentials";
```

### 8.4 Secure storage для токенов
**Описание:** использование secure storage для хранения токенов авторизации между сессиями.

> **Переиспользование из Фазы 5:** Используется `ISecureStorage` (реализован в Task 2 Фазы 5). Эта задача только расширяет функционал или добавляет UI-интеграцию, без повторной реализации.

**Платформы (реализованы в Фазе 5):**
- **Windows:** Windows Credential Manager (DPAPI) — `WindowsCredentialStorage`
- **Linux:** libsecret / GNOME Keyring / KWallet — `LinuxSecretStorage`

**Пример использования:**
```csharp
// Переиспользование ISecureStorage из Фазы 5
public class TokenManager
{
    private readonly ISecureStorage _storage; // из Фазы 5

    public async Task SaveTokenAsync(string provider, string token, CancellationToken ct)
    {
        await _storage.SetAsync($"token:{provider}", token, ct);
    }
}
```

---

## 9. Автообновление приложения (Tauri updater)
**Цель:** поддержать проверку обновлений и уведомление пользователя.

**🎨 Использовать:** `frontend-design` skill

### 9.1 Настроить updater в `tauri.conf.json`
**Описание:** включить updater и указать URL канала (пока плейсхолдер).

**Пример (`src/frontend/src-tauri/tauri.conf.json`):**
```json
{
  "tauri": {
    "updater": {
      "active": true,
      "endpoints": ["https://example.com/usagebar/releases/latest.json"]
    }
  }
}
```

### 9.2 Запуск проверки при старте
**Описание:** при старте UI выполнять `checkUpdate` (с учётом `updates.autoCheck`).

**Пример (TS):**
```ts
if (config.updates.autoCheck) {
  const { shouldUpdate, manifest } = await checkUpdate();
}
```

### 9.3 UX уведомления об апдейте
**Описание:** toast/диалог с кнопками "Update now" / "Later".

**Пример (псевдокод):**
```ts
if (shouldUpdate) showUpdateDialog(manifest.version);
```

### 9.4 Генерация ключей подписи и настройка CI
**Описание:** Tauri updater требует подпись обновлений. Необходимо сгенерировать ключи и настроить CI для автоматической подписи релизов.

**Шаги:**
1. Сгенерировать ключи: `npx @tauri-apps/cli signer generate -w ~/.tauri/usagebar.key`
2. Добавить публичный ключ в `tauri.conf.json`
3. Сохранить приватный ключ как CI secret (`TAURI_SIGNING_PRIVATE_KEY`)
4. Настроить CI workflow для подписи при релизе

**Пример (`tauri.conf.json`):**
```json
{
  "plugins": {
    "updater": {
      "pubkey": "dW50cnVzdGVkIGNvbW1lbnQ6IG1pbmlzaWduIHB1YmxpYyBrZXk..."
    }
  }
}
```

**Пример (CI workflow):**
```yaml
- name: Build and sign
  env:
    TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
  run: npm run tauri build
```

### 9.5 Документировать процесс публикации обновлений
**Описание:** создать инструкцию по публикации новых версий: формат `latest.json`, структура артефактов, хостинг.

**Пример (`latest.json`):**
```json
{
  "version": "1.2.0",
  "notes": "Bug fixes and performance improvements",
  "pub_date": "2026-01-18T12:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "...",
      "url": "https://releases.example.com/UsageBar-1.2.0-win-x64.msi.zip"
    },
    "linux-x86_64": {
      "signature": "...",
      "url": "https://releases.example.com/UsageBar-1.2.0-linux-x64.AppImage.tar.gz"
    }
  }
}
```

**Варианты хостинга:**
- GitHub Releases (рекомендуется для open-source)
- Self-hosted (S3, собственный сервер)

---

## 10. Локализация (i18n) — расширение
**Цель:** расширение поддержки локализации (дополнительные языки, lazy loading).

**🎨 Использовать:** `frontend-design` skill

> **Связь с Фазой 1:** базовая локализация (EN/RU) уже реализована в Task 11 (Subtasks 11.14-11.16) Фазы 1:
> - vue-i18n настроен
> - Файлы переводов `en.json`, `ru.json` созданы
> - Language switcher в Header popup работает
>
> **Эта задача расширяет** базовую локализацию: добавляет lazy loading локалей, дополнительные языки (при необходимости) и оптимизацию бандла.

### 10.1 Настроить lazy loading локалей (расширение)
**Описание:** оптимизировать загрузку локалей через динамический импорт для уменьшения начального бандла.

**Пример (установка):**
```bash
npm install vue-i18n
```

**Пример (`src/i18n/index.ts`):**
```ts
import { createI18n } from 'vue-i18n';
import en from './locales/en.json';

export const i18n = createI18n({
  legacy: false,
  locale: 'en',
  fallbackLocale: 'en',
  messages: { en }
});
```

### 10.2 Вынести строки UI в JSON файлы
**Описание:** создать файлы `en.json` и `ru.json` со всеми строками интерфейса.

**Пример (`src/i18n/locales/en.json`):**
```json
{
  "app": {
    "title": "UsageBar"
  },
  "status": {
    "used": "Used",
    "limit": "Limit",
    "resetIn": "Reset in {time}",
    "lastUpdate": "Last update: {time}"
  },
  "settings": {
    "title": "Settings",
    "language": "Language",
    "theme": "Theme",
    "autostart": "Start with system"
  },
  "notifications": {
    "warningThreshold": "Usage reached {percent}%",
    "criticalThreshold": "Usage critical: {percent}%"
  }
}
```

**Пример (`src/i18n/locales/ru.json`):**
```json
{
  "app": {
    "title": "UsageBar"
  },
  "status": {
    "used": "Использовано",
    "limit": "Лимит",
    "resetIn": "Сброс через {time}",
    "lastUpdate": "Обновлено: {time}"
  },
  "settings": {
    "title": "Настройки",
    "language": "Язык",
    "theme": "Тема",
    "autostart": "Запускать при старте системы"
  },
  "notifications": {
    "warningThreshold": "Использование достигло {percent}%",
    "criticalThreshold": "Критическое использование: {percent}%"
  }
}
```

### 10.3 Добавить переключатель языка в настройки
**Описание:** UI для выбора языка с сохранением в конфигурацию.

**Пример (Vue):**
```vue
<template>
  <select v-model="locale" @change="changeLocale">
    <option value="en">English</option>
    <option value="ru">Русский</option>
  </select>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n';

const { locale } = useI18n();

async function changeLocale(e: Event) {
  const newLocale = (e.target as HTMLSelectElement).value;
  await api.updateConfig({ ui: { language: newLocale } });
}
</script>
```

---

## 11. Автозапуск при старте системы
**Цель:** опциональный автоматический запуск приложения при входе пользователя.

### 11.1 Windows: реестр или Startup
**Описание:** добавить/убрать ключ автозапуска в `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

**Пример (C#):**
```csharp
using Microsoft.Win32;

public class AutoStartManager
{
    private const string AppName = "UsageBar";
    private const string RunKey = @"Software\Microsoft\Windows\CurrentVersion\Run";

    public void SetAutoStart(bool enable, string exePath)
    {
        using var key = Registry.CurrentUser.OpenSubKey(RunKey, writable: true);
        if (enable)
            key?.SetValue(AppName, $"\"{exePath}\" --minimized");
        else
            key?.DeleteValue(AppName, throwOnMissingValue: false);
    }

    public bool IsAutoStartEnabled()
    {
        using var key = Registry.CurrentUser.OpenSubKey(RunKey);
        return key?.GetValue(AppName) != null;
    }
}
```

### 11.2 Linux: XDG autostart
**Описание:** создать/удалить `.desktop` файл в `~/.config/autostart/`.

**Пример (C#):**
```csharp
public class LinuxAutoStartManager
{
    private readonly string _desktopFilePath;

    public LinuxAutoStartManager()
    {
        var configDir = Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData);
        _desktopFilePath = Path.Combine(configDir, "autostart", "usagebar.desktop");
    }

    public void SetAutoStart(bool enable, string exePath)
    {
        if (enable)
        {
            Directory.CreateDirectory(Path.GetDirectoryName(_desktopFilePath)!);
            File.WriteAllText(_desktopFilePath, $"""
                [Desktop Entry]
                Type=Application
                Name=UsageBar
                Exec={exePath} --minimized
                Hidden=false
                NoDisplay=false
                X-GNOME-Autostart-enabled=true
                """);
        }
        else
        {
            File.Delete(_desktopFilePath);
        }
    }
}
```

### 11.3 UI-переключатель в настройках
**Описание:** чекбокс в настройках с вызовом API для изменения автозапуска.

**🎨 Использовать:** `frontend-design` skill

**Пример (Vue):**
```vue
<template>
  <label>
    <input type="checkbox" v-model="autoStart" @change="toggleAutoStart" />
    {{ t('settings.autostart') }}
  </label>
</template>

<script setup lang="ts">
const autoStart = ref(false);

onMounted(async () => {
  autoStart.value = await api.getAutoStartEnabled();
});

async function toggleAutoStart() {
  await api.setAutoStart(autoStart.value);
}
</script>
```

### 11.4 API эндпоинты для автозапуска
**Описание:** добавить эндпоинты `GET /settings/autostart` и `POST /settings/autostart`.

**Пример (C# Minimal API):**
```csharp
app.MapGet("/settings/autostart", (IAutoStartManager manager) =>
    new { enabled = manager.IsAutoStartEnabled() });

app.MapPost("/settings/autostart", async (AutoStartRequest req, IAutoStartManager manager) =>
{
    manager.SetAutoStart(req.Enabled, Environment.ProcessPath!);
    return Results.Ok();
});

public record AutoStartRequest(bool Enabled);
```

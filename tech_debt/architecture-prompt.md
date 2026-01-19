Ты — технический продакт/архитектор. Нужен план разработки (**только фазы/итерации**, без детальных задач, без дизайна БД по таблицам, без кода) для desktop-утилиты.

# Название проекта
- **Название приложения**: UsageBar  
- **Короткое описание**: Tray-monitor usage/лимитов для AI-инструментов (5h + weekly) с графиками (day/week/month)  
- **CLI (если нужен)**: `usagebar`

---

## 1) Задание
Мы строим **UsageBar**:
- Кроссплатформенное приложение для **Windows** и **Linux**.
- Формат: **иконка в системном трее (tray)**.
- По клику на иконку открывается **popup-окно (popover)**, по потере фокуса закрывается (**toggle + auto-close on blur**).
- В popup показываем usage по нескольким AI-провайдерам/моделям (**Claude Code, Codex, Gemini и т.п.**).
- Для каждой модели выводим две метрики: **usage за 5-часовое окно** и **usage за недельное окно** (*использовано/лимит + таймер ресета*).
- Также нужен **график использования** с фиксированными периодами просмотра: **сутки / неделя / месяц**.
- **Стек**: **Tauri** (tray + оболочка) + **Vue.js** (UI + графики) + **.NET** (sidecar backend: провайдеры, сбор usage, хранение истории, агрегация).
- Backend должен уметь работать автономно (желательно **self-contained**), а UI общается с ним через **локальный HTTP/IPC**.
- На Linux предусмотреть **fallback**, если клик по tray не поддерживается в конкретном окружении: открыть popup через меню **“Open Dashboard”** и/или **хоткей**.

---

## 1.1) Источники данных по провайдерам

**ВАЖНО:** Для MVP используется ТОЛЬКО CLI-first подход — запуск команд и парсинг вывода. Никакого парсинга JSONL-логов или прямого обращения к Web API.

| Провайдер | Источник данных | Метод получения | Авторизация |
|-----------|-----------------|-----------------|-------------|
| **Claude Code** | CLI команды `claude usage` (с вариантами: `--json`, `/usage`) | Binary Discovery + Feature Detection + JSON/Text Parser | Через CLI (предполагается авторизован) |
| **Codex CLI** | CLI команды `codex usage` (с вариантами: `--json`, `/usage`) | Binary Discovery + Feature Detection + JSON/Text Parser | Через CLI (предполагается авторизован) |
| **Claude Web/API** | Session token из cookies или OAuth | HTTP API | Cookies браузера / OAuth |
| **Cursor** | API `cursor.com/api/usage` | HTTP API | Session token из cookies |
| **Gemini CLI** | CLI `gemini usage` | OAuth через gcloud | OAuth |

**Scope по фазам:**
- **MVP**: Claude Code + Codex CLI (CLI-команды, JSON/text парсинг)
- **v1.1**: + Cursor (HTTP API + cookies auth)
- **v1.2+**: + Gemini CLI, Claude Web (OAuth / HTTP API)

---

## 1.2) .NET Sidecar архитектура
- **Запуск**: Tauri spawns sidecar при старте, управляет lifecycle (**spawn/kill/restart при падении**)
- **Публикация**: **self-contained single-file** (без внешнего .NET runtime)
- **IPC**: локальный HTTP REST API на динамическом порту (sidecar печатает **порт/токен** в stdout; Tauri забирает и прокидывает в UI)
- **Хранение**: **SQLite** для истории usage, **JSON** для конфигурации и кэша (если включён daemon-режим)
- **Целевые платформы**: `win-x64`, `linux-x64`
- **Расположение данных**:
  - Linux: `~/.config/usagebar/`
  - Windows: `%APPDATA%\UsageBar\`

### 1.2.1) CLI утилита UsageBar (Вариант A — второй режим sidecar)
Цель: добавить CLI-интерфейс **без дублирования логики** провайдеров/парсинга/агрегации. CLI использует тот же .NET код и те же данные (SQLite/кэш), что и sidecar в режиме `serve`.

**Подход:**
- Один .NET бинарник (или один кодовый модуль) поддерживает два режима:
  - **Daemon/API режим**: `usagebar serve` — поднимает локальный HTTP API (как текущий sidecar).
  - **CLI режим**: команды `usagebar <cmd>` — выполняют действия и печатают результат в stdout.
- CLI и `serve` используют общую конфигурацию, общий storage (SQLite), общий кэш и единые расчёты окон **5h/week** и агрегацию history **day/week/month**.

**Минимальные CLI-команды (MVP):**
- `usagebar status` — краткий статус по провайдерам/моделям (usage 5h + weekly, reset countdown, last update).
- `usagebar refresh` — принудительное обновление данных (учитывает debouncing/cooldown).
- `usagebar serve` — запуск backend HTTP API для Tauri UI (порт динамический; печать port/token в stdout).
- `usagebar --show` — открыть UI/попап (используется как fallback для Linux DE, где нет клика по tray).

**Полезные команды (после MVP / v1.x):**
- `usagebar history --period day|week|month [--provider X] [--model Y]` — вывести агрегированную историю для графиков.
- `usagebar export --format json|csv --period day|week|month` — экспорт usage/истории.
- `usagebar doctor` — диагностика окружения и источников данных (пути логов, доступность, auth state, советы по Linux tray/DE).

**Форматы вывода (обязательно предусмотреть):**
- По умолчанию: человекочитаемый текст/таблица.
- Флаг `--json`: строгий JSON для скриптов и интеграций.
- Опционально (nice-to-have): `--waybar`/`--polybar`/`--i3blocks` формат для статус-баров Linux.

---

## 1.3) Linux Desktop Environment ограничения

| DE | Tray иконка | Клик → событие | Решение |
|----|-------------|----------------|---------|
| KDE Plasma | ✅ | ✅ | Работает штатно |
| XFCE | ✅ | ✅ | Работает штатно |
| Cinnamon | ✅ | ✅ | Работает штатно |
| MATE | ✅ | ✅ | Работает штатно |
| GNOME | ⚠️ Нужно расширение | ❌ Только меню | Fallback через меню |
| i3/Sway | ⚠️ Зависит от настройки | ⚠️ | Документировать |

**Fallback стратегия для GNOME и проблемных DE:**
1. Контекстное меню с пунктом **"Open Dashboard"**
2. Опциональный глобальный хоткей (настраиваемый)
3. CLI команда `usagebar --show`

---

## 1.4) Конфигурация и настройки
**Настраиваемые параметры:**
- Интервал автообновления / адаптивный polling (минимум/максимум интервалов)
- Пороги уведомлений (50%, 70%, 90% или настраиваемые)
- Anti-spam cooldown для уведомлений (например 5 минут) и ручного refresh (debounce)
- Включённые/отключённые провайдеры и модели
- Тема (light / dark / system)
- Автозапуск при старте системы
- Язык интерфейса (en, ru)
- Стиль иконки в трее (монохром / процент / иконка+процент)

---

## 1.5) UX спецификация popup
- **Размер**: ~380×500px (адаптивный)
- **Позиционирование**: рядом с tray иконкой (если возможно), иначе рядом с курсором/в правом верхнем углу активного монитора
- **Закрытие**: по клику вне / Escape / потеря фокуса
- **Автообновление**: данные обновляются в фоне (адаптивный polling), UI показывает “последнее обновление” и “следующая проверка”
- **Уведомления**: desktop notification при достижении порогов (опционально) + anti-spam cooldown
- **Индикация в иконке**: цвет/badge меняется при Warning (жёлтый) / Critical (красный)
- **Табличка по моделям**: для каждой модели показывать usage 5h и usage week + reset countdown
- **График**: line chart с фиксированными периодами просмотра (сутки / неделя / месяц)

---

## 1.6) Функции, которые ОБЯЗАТЕЛЬНО включить в план (MVP vs Nice-to-have)

### Must-have (MVP)
1) Tray-иконка с **двумя метриками** (5-часов / неделя) + **rich tooltip**  
   - tooltip содержит: used/limit, %, время до reset (5h и week), статус обновления (ok/error), время последнего обновления.
2) Popup: **таблица по моделям** + переключатель периода графика (**сутки/неделя/месяц**), минимум **line chart**.
3) **Countdown** до reset 5-часового окна (в popup и/или tooltip).
4) **Адаптивный polling** + ручной refresh с **debouncing** (защита от частых запросов/парсинга).
5) **Пороговые уведомления** (например 70%/90% или настраиваемые) + **anti-spam cooldown** (например 5 минут).

### Nice-to-have
6) Несколько **стилей иконки** (монохром/процент/иконка+процент), с учётом темы и DPI.
7) **Daemon-режим** (кэш-JSON/SQLite) + команда/кнопка “refresh now”:
   - sidecar периодически обновляет кэш;
   - UI читает кэш и показывает данные даже при временной недоступности источников.
8) **Структурные состояния авторизации** в UI (для провайдеров с auth):
   - setup_required / not_logged_in / token_expired / rate_limited / provider_unavailable
   - UI показывает понятные действия (что сделать пользователю).
9) **Автообновление приложения** (Tauri updater) с уведомлением о новой версии.

---

## 1.7) Дизайн и UI
- **Дизайн-система**: Material Design 3
- **Цветовая схема**: Blue-Grey (Primary `#546e7a`, Secondary `#78909c`)
- **Темы**: light / dark / system (автопереключение)
- **Иконки**: Material Icons или Lucide

---

## 1.8) Идентификаторы и упаковка (чтобы не было разночтений)
- **Tauri bundle identifier**: `com.usagebar.app` (или `com.<org>.usagebar` — если есть организация)
- **Название продукта (installer)**: UsageBar
- **Имена артефактов**: `UsageBar-<version>-win-x64.*`, `UsageBar-<version>-linux-x64.*`
- **Sidecar бинарник**: `usagebar-sidecar` (platform-specific suffix допускается)

---

## 1.9) Версионирование и CI/CD для .NET (sidecar/CLI)

### Версионирование
1. Создай файл `Directory.Build.props` в корне репозитория с общими метаданными:
   - `Version` по умолчанию: **1.0.0**
   - `Authors`, `Company`, `Product`, `Copyright`

2. Версия определяется через **git теги** в формате семантического версионирования:
   - Основной формат: `X.Y.Z` (например: `1.0.0`, `1.2.3`)
   - Расширенный формат: `X.Y.Z.W` (например: `1.2.3.1`) — для hotfix или срочных исправлений

3. При локальной сборке используется версия из `Directory.Build.props`.

4. При CI/CD сборке версия извлекается из git тега и передаётся через MSBuild свойства:
   - `/p:Version`
   - `/p:AssemblyVersion`
   - `/p:FileVersion`

### CI/CD (ожидаемое поведение)
- Pipeline должен уметь собирать **win-x64** и **linux-x64** артефакты .NET sidecar/CLI.
- Для tag-сборок использовать версию из тега и публиковать артефакты с этой версией в имени.
- Для не-tag сборок допускается использование версии по умолчанию из `Directory.Build.props`.

---

## 1.10) Логирование (.NET, NLog)

### 1) NLog конфигурация (`nlog.config`)
- **Формат лога**: `дата | уровень | сообщение | исключение | логгер | processid | threadid`
- **Targets**:
  - **File**: ежедневная ротация в `/logs/${shortdate}.log`
  - **Console**: вывод в консоль с **цветной подсветкой**
- **Rules**:
  - Логи приложения в файл: **Info+**
  - `Microsoft.*`: только **Warning+**
  - Всё (включая Microsoft.*): выводить в **консоль**

### 2) Инициализация в `Program.cs`
- Ранняя инициализация NLog **до** `WebApplication.CreateBuilder(...)`
- Очистка стандартных провайдеров логирования
- Регистрация NLog через `builder.Host.UseNLog()`
- В `finally` блоке вызвать `LogManager.Shutdown()`

### 3) Использование в коде
- Внедрение `ILogger<T>` через DI
- Structured logging с параметрами: `_logger.LogInformation("Event: {Param}", value)`
- Уровни:
  - **Debug** — отладка
  - **Info** — события
  - **Warning** — проблемы
  - **Error** — исключения (с `ex`)

### NuGet пакеты
- `NLog`
- `NLog.Web.AspNetCore`

---

## 2) Примеры похожих приложений/утилит (обязательно включи в план как референсы)
Перечисли коротким списком, что мы рассматривали и чем они похожи:
- ClaudeBar (macOS menubar usage tracker): https://github.com/tddworks/ClaudeBar
- CodexBar (macOS menubar multi-provider usage tracker): https://github.com/steipete/CodexBar
- CCSeva (menu bar usage для Claude Code): https://github.com/Iamshankhadeep/ccseva
- CCSeva Windows build/fork (tray usage для Claude): https://github.com/digitaladaption/ccseva-windows
- Claude Usage Widget (Windows widget/tray для Claude usage): https://github.com/SlavomirDurej/claude-usage-widget
- usage-indicator (Tauri tray для Claude Pro usage): https://github.com/Xevion/usage-indicator
- claude-o-meter (CLI → JSON для панелей, HyprPanel/waybar): https://github.com/MartinLoeper/claude-o-meter
- ccusage (CLI анализатор usage Claude Code): https://github.com/ryoppippi/ccusage
- cc-monitor-rs (Rust монитор usage + история): https://github.com/ZhangHanDong/cc-monitor-rs
- Eyes on Claude Code (hooks + menubar/tray + dashboard): https://github.com/joe-re/eyes-on-claude-code
- claude-monitor (Tauri 2 + SvelteKit, Win/Mac/Linux): https://github.com/xikxp1/claude-monitor
- opcode / Claudia GUI (Tauri 2, полный GUI): https://github.com/winfunc/opcode
- Usage4Claude (macOS, 5 типов лимитов): https://github.com/f-is-h/Usage4Claude

---

## 3) Критерии успеха

### Функциональные
- Стабильная фоновая работа с минимальной нагрузкой CPU/RAM
- Tray + popup UX (с fallback для GNOME через меню)
- Корректная индикация 5h/weekly usage с таймерами до ресета + countdown
- Графики day/week/month с переключателем периодов
- Адаптивный polling + ручной refresh с debouncing
- Пороговые уведомления + anti-spam cooldown
- Расширяемая архитектура провайдеров (интерфейс + плагины/адаптеры)
- Nice-to-have: стили иконки, daemon-кэш, auth states (как отдельные итерации), auto-update
- CLI (Variant A): `usagebar status/refresh/serve/--show`, далее `history/export/doctor`

### Технические
- Кроссплатформенная сборка: Windows installer (.msi или .exe) + Linux (.AppImage и/или .deb)
- .NET sidecar запускается как self-contained single-file (без установки runtime)
- Надёжное хранение истории в SQLite с агрегацией по временным бакетам (час/день)
- Автоматический запуск sidecar при старте Tauri и корректное завершение при выходе
- Поддержка деградации: при проблемах с источниками UI показывает кэш/статус и не “ломается”.
- Версионирование .NET через `Directory.Build.props` + git tags (`X.Y.Z` / `X.Y.Z.W`) и проброс версии в CI через `/p:Version /p:AssemblyVersion /p:FileVersion`
- Логирование .NET через NLog: файл (Info+), Microsoft.* (Warning+), консоль (всё), ранняя инициализация, `LogManager.Shutdown()` в finally

### Качество
- Покрытие unit-тестами критичной логики (парсинг CLI вывода, агрегация, расчёт окон 5h/week)
- Интеграционные тесты: sidecar lifecycle, IPC между Tauri и .NET
- E2E тесты (Nice-to-have): Playwright для UI smoke tests
- CI/CD pipeline для автоматической сборки на обеих платформах
- Документация: README, инструкция по установке, troubleshooting для Linux DE

---

## 4) Что нужно выдать
Составь roadmap из **6–10 фаз/итераций**.

Для каждой фазы укажи:
- **Название фазы**
- **Цель** (1–2 предложения)
- **Результат** (что готово и проверяемо на выходе)
- **Риски/зависимости** (1–2 пункта, особенно про Linux tray, .NET sidecar lifecycle, парсинг CLI вывода, auth/cookies)

---

## ВАЖНО
- Не расписывай мелкие таски, не пиши технические детали реализации, не давай код.
- Пиши структурировано, чтобы roadmap можно было использовать как основу для спринтов.
- Учитывай, что сначала нужен MVP (tray + popup + базовые метрики + уведомления + polling), затем история/графики, затем мульти-провайдерность, затем полировка и пакеты, затем Nice-to-have.

---

## 5) Вне scope (явно НЕ делаем)
- Мобильное приложение
- Web-версия / SaaS
- Синхронизация между устройствами
- Интеграция с IDE (VS Code extension)
- Прокси/перехват API запросов
- Редактирование/управление лимитами (только мониторинг)

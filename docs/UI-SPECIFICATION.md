# UI/UX Спецификация — UsageBar

**Версия:** 1.0
**Дата:** 2026-01-19
**UI Референс:** [CodexBar by steipete](https://github.com/steipete/CodexBar)

---

## Введение

UsageBar — кроссплатформенный (Windows/Linux) tray-монитор для отслеживания usage/лимитов AI-инструментов. Интерфейс спроектирован по паттернам **CodexBar**: минимализм, читаемость "с одного взгляда", двухполосная метафора прогресса.

**Ключевые принципы:**
- **Информация с одного взгляда** — нет необходимости открывать окна для базового статуса
- **Минималистичный дизайн** — только необходимое, без визуального шума
- **Нативность** — следование гайдлайнам платформы (Windows/Linux)
- **Читаемость** — чёткая типографика, понятные числа, короткие микротексты

---

## 1. Tray/System Bar Icon

### 1.1 Визуальная структура

**Базовая концепция:** компактный двухэлементный прогресс-метр 18×18px (template image).

```
┌────────────────┐
│ ████████░░░░░░ │ ← Top bar: Session/5-hour window
│ ███░░░░░░░░░░░ │ ← Bottom bar: Weekly window (hairline)
└────────────────┘
```

#### Элементы иконки:

| Элемент | Назначение | Визуальное представление |
|---------|------------|--------------------------|
| **Top bar** | Сессионное окно (5 часов) | Основная полоска, высота 8px |
| **Bottom bar** | Недельное окно (rolling 7 days) | Тонкая полоска (hairline), высота 2px |
| **Fill** | Оставшийся % лимита | Заполненная часть полоски |

**Альтернативный режим (Advanced):** вместо полосок — брендовая иконка провайдера + процентная метка.

### 1.2 Режимы отображения

#### Mode 1: Single Provider (один провайдер)
- Одна иконка в tray
- Двухполосный индикатор для выбранного провайдера

#### Mode 2: Merge Icons (объединённый статус)
- Одна иконка агрегирует всех провайдеров
- Двухполосный индикатор показывает "худший" статус
- В popover — switcher для переключения между провайдерами

#### Mode 3: Icon Per Provider (иконка на провайдера)
- Отдельная иконка для каждого активного провайдера
- Каждая показывает свой двухполосный индикатор

### 1.3 Состояния иконки

| Состояние | Визуальное представление | Tooltip |
|-----------|--------------------------|---------|
| **OK** | Яркие полоски, полная насыщенность | "Claude Code: 72% / 89% remaining" |
| **Warning (70%)** | Жёлтый оттенок, умеренная яркость | "Claude Code: 28% remaining (session)" |
| **Critical (90%)** | Красный оттенок, высокая насыщенность | "Claude Code: 8% remaining (session)" |
| **Error** | Серая/приглушённая иконка | "Claude Code: Unable to fetch data" |
| **Loading** | Анимированный spinner overlay | "Refreshing..." |
| **Stale** | Dim (приглушено), opacity 50% | "Data is 15m old" |

### 1.4 Динамика и анимации

- **Обновление данных:** плавный fade transition (200ms), без мерцания
- **Hover эффект:** лёгкое осветление (10% brightness)
- **Loading:** минимальный spinner (не отвлекающий)
- **Пороговые переходы:** плавная смена цвета (300ms ease-in-out)

### 1.5 Tooltip (всплывающая подсказка)

**Формат (короткий):**
```
Claude Code
Session: 1.2K / 5K tokens (76%)
Weekly: 18K / 50K tokens (64%)
Resets in 2h 14m / 3d 5h
```

**Формат (развёрнутый при ошибке):**
```
Claude Code
Unable to read usage
Last updated: 5m ago
Click to refresh
```

**Требования:**
- Максимум 4 строки
- Числа: K/M форматирование (1.2K, не 1200)
- Проценты: округление до целых
- Таймеры: человекочитаемый формат (2h 14m, не 02:14:00)

---

## 2. Popover Window (главное окно)

### 2.1 Общая структура

**Размеры:**
- Ширина: 320px (fixed)
- Высота: динамическая (min 240px, max 600px)
- Corner radius: 8px
- Padding: 16px

**Секции:**
1. Header (фиксированный)
2. Content (scrollable)
3. Footer actions (фиксированный)

### 2.2 Header

```
┌──────────────────────────────────────┐
│ 📊 UsageBar          [⟳] Updated now │
│                                      │
│ [All Providers ▼]                    │
└──────────────────────────────────────┘
```

**Компоненты:**
- **App name + icon** (левый угол, 14px font, semibold)
- **Update indicator** (правый угол, 11px, secondary color)
  - "Updated just now"
  - "Updated 2m ago"
  - "Updating..." (+ spinner)
- **Provider selector** (dropdown/segmented control)
  - "All Providers"
  - Список активных провайдеров с иконками

**Spacing:**
- Padding: 12px horizontal, 10px vertical
- Gap между элементами: 8px

### 2.3 Content — Single Provider View

```
┌──────────────────────────────────────┐
│ Claude Code                    [•OK] │
├──────────────────────────────────────┤
│ SESSION (5-hour window)              │
│ ████████████░░░░░░░░░░░░ 3.8K / 5K  │
│ Resets in 1h 24m                     │
│                                      │
│ WEEKLY (rolling 7 days)              │
│ ███████████████████░░░░░ 42K / 50K  │
│ Resets in 3d 12h                     │
└──────────────────────────────────────┘
```

**Структура карточки провайдера:**

1. **Provider header**
   - Имя провайдера (14px, medium)
   - Статус badge (•OK / •WARN / •CRIT / •ERR)

2. **Session block**
   - Заголовок: "SESSION (5-hour window)" (11px, uppercase, secondary)
   - Progress bar: высота 8px, corner radius 4px
   - Метрика: "3.8K / 5K" (13px, medium, right-aligned)
   - Timer: "Resets in 1h 24m" (11px, secondary, italic)

3. **Weekly block** (аналогично)
   - Заголовок: "WEEKLY (rolling 7 days)"
   - Progress bar: высота 6px (тоньше session)
   - Метрика + Timer

**Spacing:**
- Между блоками: 16px
- Internal block padding: 12px
- Progress bar margin: 8px vertical

### 2.4 Content — All Providers View (компактный список)

```
┌──────────────────────────────────────┐
│ Claude Code               [•OK] 76%  │
│ ██████████████░░░░░░░░░░             │
│                                      │
│ Codex CLI                 [•OK] 64%  │
│ ████████████░░░░░░░░░░░░             │
│                                      │
│ Cursor                    [•WARN] 28%│
│ ██████░░░░░░░░░░░░░░░░░░             │
└──────────────────────────────────────┘
```

**Компактная карточка:**
- Одна строка: имя + статус + % remaining
- Мини progress bar (4px высота)
- Кликабельно → открывает детальный view провайдера

### 2.5 Footer Actions

```
┌──────────────────────────────────────┐
│ [⟳ Refresh] [⚙ Settings] [📊 History]│
│                             [Quit]    │
└──────────────────────────────────────┘
```

**Действия:**
- **Refresh** — ручное обновление (debounce 10s)
- **Settings** — открыть окно настроек
- **History** — открыть dashboard с графиками
- **Quit** — выход из приложения

**Дизайн кнопок:**
- Размер: 28px высота, auto ширина
- Padding: 8px horizontal
- Font: 12px, medium
- Border radius: 4px
- Hover: background +10% brightness

---

## 3. Settings Window

### 3.1 Структура

**Размеры:**
- Ширина: 500px
- Высота: 600px
- Resizable: да (min 400×500)

**Навигация:** табы/секции (левый sidebar или top tabs)

### 3.2 Секции настроек

#### Section 1: Providers

```
┌──────────────────────────────────────┐
│ ACTIVE PROVIDERS                     │
│                                      │
│ □ Claude Code                        │
│   Order: 1  [↑] [↓]                  │
│                                      │
│ ☑ Codex CLI                          │
│   Order: 2  [↑] [↓]                  │
│                                      │
│ ☑ Cursor (requires auth)             │
│   Order: 3  [↑] [↓]                  │
│   [Configure Cookies...]             │
└──────────────────────────────────────┘
```

**Функции:**
- Enable/disable переключатели
- Drag-and-drop для изменения порядка (или ↑↓ кнопки)
- Статус авторизации (если требуется)
- Кнопка настройки (для Cursor, Gemini и др.)

#### Section 2: Display

```
┌──────────────────────────────────────┐
│ TRAY ICON MODE                       │
│ ○ Single Provider                    │
│ ● Merge Icons (combined status)      │
│ ○ Icon Per Provider                  │
│                                      │
│ PROGRESS BARS                        │
│ ☑ Show Session window                │
│ ☑ Show Weekly window                 │
│                                      │
│ NUMBER FORMAT                        │
│ ● Remaining (e.g., 3.8K / 5K)        │
│ ○ Used (e.g., 1.2K / 5K)             │
│ ○ Percentage only (e.g., 76%)        │
└──────────────────────────────────────┘
```

#### Section 3: Refresh Intervals

```
┌──────────────────────────────────────┐
│ AUTO-REFRESH INTERVAL                │
│ [Dropdown: 30s / 1m / 2m / 5m / Off] │
│                                      │
│ ☑ Respect provider rate limits       │
│ ☑ Pause when usage is stable         │
│                                      │
│ MANUAL REFRESH                       │
│ Debounce: [10] seconds               │
└──────────────────────────────────────┘
```

#### Section 4: Notifications

```
┌──────────────────────────────────────┐
│ THRESHOLD ALERTS                     │
│ ☑ Notify at 70% usage                │
│ ☑ Notify at 90% usage                │
│                                      │
│ COOLDOWN                             │
│ Anti-spam: [5] minutes               │
│                                      │
│ ☑ Show desktop notifications         │
│ ☑ Play sound on critical threshold   │
└──────────────────────────────────────┘
```

#### Section 5: Diagnostics

```
┌──────────────────────────────────────┐
│ DATA SOURCES STATUS                  │
│                                      │
│ Claude Code CLI                 [•OK]│
│ └─ Binary: /usr/local/bin/claude     │
│ └─ Version: 0.8.1                    │
│                                      │
│ Codex CLI                       [•OK]│
│ └─ Binary: ~/.local/bin/codex        │
│ └─ Version: 1.2.0                    │
│                                      │
│ Cursor API                     [•FAIL]│
│ └─ Reason: Invalid cookies           │
│                                      │
│ [Copy Debug Info]                    │
└──────────────────────────────────────┘
```

---

## 4. History/Dashboard Window

### 4.1 Структура

**Размеры:**
- Ширина: 800px
- Высота: 600px
- Resizable: да

**Компоненты:**
1. Filters toolbar (top)
2. Chart area (main, 70% высоты)
3. Data table (bottom, 30% высоты)

### 4.2 Filters Toolbar

```
┌──────────────────────────────────────────────────────┐
│ Provider: [All ▼]  Period: [Day|Week|Month]  Model: […│
│ Date Range: [2026-01-12] to [2026-01-19]  [Export]  │
└──────────────────────────────────────────────────────┘
```

### 4.3 Chart Area

**Тип графика:** Line chart (многосерийный)

**Оси:**
- X: временная шкала (час/день в зависимости от периода)
- Y: usage (tokens или %, автомасштабирование)

**Серии:**
- Разные провайдеры = разные цвета
- Легенда с toggle (клик скрывает/показывает)

**Интерактивность:**
- Hover: tooltip с точными значениями
- Zoom: mouse wheel / pinch
- Pan: drag

### 4.4 Data Table

| Timestamp | Provider | Model | Session Used | Weekly Used | Status |
|-----------|----------|-------|--------------|-------------|--------|
| 14:32 | Claude Code | sonnet | 1.2K / 5K | 18K / 50K | OK |
| 14:15 | Codex CLI | gpt-4 | 3.8K / 10K | 42K / 100K | OK |

**Функции:**
- Сортировка по колонкам
- Фильтрация (inline search)
- Экспорт: CSV / JSON

---

## 5. Дизайн-токены

### 5.1 Colors (Light Theme)

```css
/* Primary */
--primary: #2563eb;          /* Accent, links */
--primary-hover: #1d4ed8;

/* Status colors */
--status-ok: #10b981;        /* Green */
--status-warning: #f59e0b;   /* Amber */
--status-critical: #ef4444;  /* Red */
--status-error: #6b7280;     /* Gray */

/* Text */
--text-primary: #111827;
--text-secondary: #6b7280;
--text-tertiary: #9ca3af;

/* Backgrounds */
--bg-primary: #ffffff;
--bg-secondary: #f9fafb;
--bg-tertiary: #f3f4f6;

/* Borders */
--border-color: #e5e7eb;
--border-radius: 8px;
--border-radius-sm: 4px;
```

### 5.2 Typography

```css
/* Font Family */
--font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI",
             "Roboto", "Helvetica Neue", sans-serif;
--font-mono: "SF Mono", "Consolas", "Monaco", monospace;

/* Font Sizes */
--text-xs: 11px;   /* Captions, helper text */
--text-sm: 12px;   /* Secondary text */
--text-base: 13px; /* Body text */
--text-lg: 14px;   /* Headers in cards */
--text-xl: 16px;   /* Window titles */

/* Font Weights */
--font-regular: 400;
--font-medium: 500;
--font-semibold: 600;

/* Line Heights */
--leading-tight: 1.25;
--leading-normal: 1.5;
--leading-relaxed: 1.75;
```

### 5.3 Spacing

```css
--spacing-1: 4px;
--spacing-2: 8px;
--spacing-3: 12px;
--spacing-4: 16px;
--spacing-5: 20px;
--spacing-6: 24px;
--spacing-8: 32px;
```

### 5.4 Components

```css
/* Progress Bar */
--progress-height: 8px;
--progress-height-sm: 6px;
--progress-height-xs: 4px;
--progress-radius: 4px;

/* Buttons */
--button-height: 28px;
--button-padding: 8px 12px;
--button-radius: 4px;

/* Cards */
--card-padding: 12px;
--card-radius: 8px;
--card-shadow: 0 1px 3px rgba(0,0,0,0.1);
```

---

## 6. Состояния и поведение

### 6.1 Жизненный цикл данных

```
Initial Load → Loading → OK → Auto-refresh → OK
                  ↓                    ↓
                Error              Warning/Critical
```

| Состояние | UI Representation | User Action |
|-----------|-------------------|-------------|
| **Initial Load** | Loading spinner в tray | Wait |
| **Loading** | Spinner overlay на иконке | Wait |
| **OK** | Яркие полоски прогресса | Normal usage |
| **Warning (70%)** | Желтоватая иконка + уведомление | Acknowledge |
| **Critical (90%)** | Красная иконка + уведомление | Acknowledge |
| **Error** | Серая иконка, tooltip с ошибкой | Check settings / Retry |
| **Stale** | Dim иконка, "Updated Xm ago" | Manual refresh |

### 6.2 Интерактивные состояния (кнопки, контролы)

| Элемент | Idle | Hover | Active | Disabled |
|---------|------|-------|--------|----------|
| **Button** | Default | +10% brightness | +20% brightness, inset shadow | 50% opacity |
| **Progress bar** | Filled color | — | — | 30% opacity |
| **Dropdown** | Border subtle | Border primary | Open state | Greyed out |
| **Checkbox** | Unchecked | Border thicker | Checked + checkmark | Greyed out |

### 6.3 Анимации и transitions

```css
/* Smooth transitions */
transition: all 200ms ease-in-out;

/* Progress bar fill */
transition: width 300ms ease-out;

/* Icon color change (thresholds) */
transition: fill 300ms ease-in-out;

/* Popover open/close */
transition: opacity 150ms ease-in, transform 150ms ease-out;
```

**Правило:** никаких резких изменений, всё плавно и ненавязчиво.

---

## 7. Микротексты (Microcopy)

### 7.1 Статусы

| Ситуация | Текст |
|----------|-------|
| Только что обновлено | "Updated just now" |
| < 1 мин назад | "Updated 30s ago" |
| 1-59 мин назад | "Updated 5m ago" |
| > 1 час назад | "Updated 1h 20m ago" |
| Обновление | "Updating..." |
| Ошибка обновления | "Unable to refresh" |

### 7.2 Таймеры

| Формат | Пример |
|--------|--------|
| < 1 мин | "Resets in 45s" |
| 1-59 мин | "Resets in 12m" |
| 1-23 часа | "Resets in 2h 30m" |
| > 1 день | "Resets in 3d 5h" |

### 7.3 Ошибки (дружелюбные)

| Код ошибки | User-facing text |
|------------|------------------|
| CLI not found | "Claude CLI not found. Install from claude.ai/code" |
| Auth required | "Authentication required. Configure cookies in Settings" |
| Rate limited | "Too many requests. Next refresh in 2m" |
| Network error | "Unable to connect. Check your internet connection" |
| Parse error | "Unexpected data format. Please refresh or contact support" |

---

## 8. Responsive/Adaptive UX

### 8.1 Экраны разных размеров (для Dashboard)

- **< 800px ширина:** скрыть data table, показать только chart
- **< 600px ширина:** вертикальная компоновка filters

### 8.2 Платформенные адаптации

#### Windows
- Tray icon: 16×16px (Windows стандарт)
- Popup: WinUI-стиль shadows
- Уведомления: Windows Toast Notifications

#### Linux (GNOME/KDE)
- Tray icon: 22×22px (GNOME стандарт)
- Popup: GTK/Qt нативные стили
- Уведомления: libnotify
- **Fallback:** контекстное меню "Open Dashboard" + CLI `usagebar --show`

---

## 9. Acceptance Criteria (Чек-лист готовности UI)

### Tray Icon
- [ ] Иконка отображается в tray/system bar
- [ ] Двухполосный прогресс читаем и различим
- [ ] Hover tooltip показывает актуальные данные
- [ ] Цветовые состояния (OK/Warning/Critical/Error) визуально различимы
- [ ] Анимации плавные, без мерцания
- [ ] Loading state не блокирует UI

### Popover
- [ ] Открывается по клику на иконку без задержки (< 100ms)
- [ ] Автоматически закрывается при потере фокуса
- [ ] Все метрики видны без скролла (для 1-2 провайдеров)
- [ ] Progress bars визуально соответствуют процентам
- [ ] Таймеры обновляются в реальном времени
- [ ] Кнопки footer всегда доступны (не скроллятся)

### Settings
- [ ] Все настройки применяются без перезапуска приложения
- [ ] Изменения сохраняются немедленно
- [ ] Валидация полей с понятными ошибками
- [ ] Diagnostics показывает актуальный статус источников

### History/Dashboard
- [ ] График загружается быстро (< 1s для 30 дней)
- [ ] Zoom/pan работают плавно
- [ ] Экспорт данных корректен (CSV/JSON валидны)
- [ ] Фильтры применяются мгновенно

### Общие требования
- [ ] Нет визуальных багов (overlaps, clipping, alignment issues)
- [ ] Типографика читабельна (достаточный contrast ratio)
- [ ] Никаких placeholder текстов ("TODO", "Coming soon")
- [ ] Микротексты понятны без технического жаргона
- [ ] Keyboard navigation работает (Tab, Enter, Escape)
- [ ] Темы (Light/Dark) корректно переключаются

---

## 10. Визуальные референсы

### Вдохновение
- **CodexBar** (macOS): [github.com/steipete/CodexBar](https://github.com/steipete/CodexBar)
- **Activity Monitor** (macOS): минималистичные графики
- **htop/btop** (Terminal UI): компактные прогресс-бары

### Избегать
- ❌ Тяжёлые градиенты/стеклянные эффекты (кроме тем)
- ❌ Избыточная анимация (отвлекает от данных)
- ❌ Мелкий шрифт (< 11px)
- ❌ Низкий контраст (не проходит WCAG AA)
- ❌ Перегруженные иконки (должны читаться в 16×16)

---

## 11. Roadmap UI (поэтапная реализация)

### MVP (Фаза 1-3)
- ✅ Базовая tray-иконка (двухполосная)
- ✅ Popover с одним провайдером
- ✅ Settings (базовые секции)
- ✅ Tooltip
- ✅ Уведомления (threshold alerts)

### v1.1 (Фаза 4-5)
- ✅ History/Dashboard (day/week/month charts)
- ✅ Multi-provider view в popover
- ✅ "Merge Icons" режим

### v1.2+ (Фаза 6+)
- ✅ Темы (Light/Dark/Auto)
- ✅ Кастомизация цветов progress bar
- ✅ Advanced icon режим (брендовые иконки)
- ✅ Keyboard shortcuts

---

## Заключение

Данная спецификация описывает минималистичный, функциональный UI для UsageBar в стиле CodexBar. Ключевые качества:

1. **Читаемость с одного взгляда** — двухполосная метафора, чёткие числа
2. **Минимализм** — никакого лишнего, только суть
3. **Нативность** — следование платформенным гайдлайнам Windows/Linux
4. **Плавность** — все переходы анимированы, без резких изменений
5. **Понятность** — дружелюбные микротексты, никакого жаргона

Следование этой спецификации обеспечит **высокое качество UX** и соответствие ожиданиям пользователей, знакомых с CodexBar.

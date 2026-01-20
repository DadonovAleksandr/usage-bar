# UI/UX Спецификация — UsageBar

**Версия:** 1.1
**Дата:** 2026-01-20
**UI Референс:** [CodexBar by steipete](https://github.com/steipete/CodexBar)
**Визуальные референсы:** [docs/ui-references/](ui-references/README.md)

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
- Высота: динамическая (min 280px, max 650px)
- Corner radius: 12px
- Padding: 12px

**Визуальный стиль:**
- Glassmorphism: `backdrop-filter: blur(20px) saturate(180%)`
- Полупрозрачный фон
- Subtle shadow для глубины

**Секции (сверху вниз):**
1. Provider Tabs (фиксированный)
2. Provider Header
3. Usage Metrics (scrollable)
4. Cost Section (collapsible)
5. Usage Chart (collapsible)
6. Actions Menu
7. Footer (Settings/About/Quit)

### 2.2 Provider Tabs

```
┌─────────────────────────────────────────────┐
│  [🔲 Codex]  [✨ Claude*]  [▢ Cursor]  ...  │
│     ▬           ▬▬▬▬         ▬              │  ← Status indicators
└─────────────────────────────────────────────┘
```

**MVP: только Claude и Codex**

**Компоненты:**
- **Tab item:** иконка (20×20px) + название (12px)
- **Active state:** заливка `--bg-tab-active`, тень
- **Status indicator:** цветная линия под табом (2px)
  - Зелёный: OK
  - Жёлтый: Warning
  - Красный: Critical
  - Серый: Error/Unavailable

**Поведение:**
- Клик переключает активного провайдера
- Горизонтальный скролл при > 4 провайдеров
- Неактивные табы: полупрозрачные

**Spacing:**
- Tab padding: 8px 12px
- Gap между табами: 4px
- Margin bottom: 12px

### 2.3 Provider Header

```
┌─────────────────────────────────────────────┐
│  Claude                    user@email.com   │
│  Updated just now                      Max  │
└─────────────────────────────────────────────┘
```

**Компоненты:**
- **Provider name** (14px, semibold, --text-primary)
- **Account email** (12px, --text-secondary, right-aligned)
- **Update status** (11px, --text-muted)
  - "Updated just now"
  - "Updated 2m ago"
  - "Updating..." (+ spinner)
- **Plan badge** (11px, --text-secondary)
  - "Max", "Pro", "Free"

**Spacing:**
- Padding: 0 0 8px 0
- Border-bottom: 1px solid --border-color

### 2.4 Usage Metrics

```
┌─────────────────────────────────────────────┐
│  Session                                    │
│  ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  15% used                    Resets in 1h 23m│
├─────────────────────────────────────────────┤
│  Weekly                                     │
│  ████████████████████████░░░░░░░░░░░░░░░░  │
│  46% used                    Resets in 2d 1h│
│  Pace: Behind (-42%) · Lasts to reset       │
└─────────────────────────────────────────────┘
```

**Session Block:**
- **Label:** "Session" (13px, --text-primary, medium)
- **Progress bar:**
  - Высота: 6px
  - Border-radius: 3px (полностью скруглённый)
  - Fill color: динамический по уровню (--progress-ok/warning/critical)
  - Background: --bg-progress
- **Usage text:** "X% used" (12px, --text-secondary)
- **Reset timer:** "Resets in Xh Xm" (12px, --text-muted, right-aligned)

**Weekly Block:**
- Аналогичная структура
- **Pace indicator** (опционально):
  - "Pace: Behind (-42%)" или "Pace: Ahead (+15%)"
  - Цвет: зелёный если ahead, красный если behind

**Дополнительные метрики (v1.1+):**
- Sonnet usage (отдельная модель)
- Code review usage
- Extra usage ($ лимит)

**Spacing:**
- Section gap: 12px
- Progress bar margin: 6px 0
- Text row gap: 4px

### 2.5 Cost Section (Collapsible)

```
┌─────────────────────────────────────────────┐
│  Cost                                   >   │
│  Today: $ 0.04 · 15K tokens                 │
│  Last 30 days: $ 254.24 · 218M tokens       │
└─────────────────────────────────────────────┘
```

**Компоненты:**
- **Header:** "Cost" + chevron (раскрытие)
- **Today stats:** стоимость + токены
- **30-day stats:** стоимость + токены

**Форматирование чисел:**
- Стоимость: `$ X.XX` (2 decimal places)
- Токены: `15K`, `1.2M`, `218M` (K/M сокращения)

### 2.6 Usage Chart (Collapsible)

```
┌─────────────────────────────────────────────┐
│  Cost history (30 days)                 >   │
├─────────────────────────────────────────────┤
│                     ┃                       │
│              ┃      ┃  ┃                    │
│        ┃  ┃  ┃   ┃  ┃  ┃  ┃                │
│     ┃  ┃  ┃  ┃   ┃  ┃  ┃  ┃  ┃  ┃         │
│  ───────────────────────────────────────    │
│  Dec 14                              ...    │
│                                             │
│  Hover a bar for details                    │
│  Total (30d): $ 482.80                      │
└─────────────────────────────────────────────┘
```

**Тип графика:** Bar chart

**Параметры:**
- Период: переключатель Day / Week / Month
- Ось X: даты/часы
- Ось Y: использование (токены или $)
- Цвет столбиков: --accent-secondary (бирюзовый/оранжевый)
- Текущий день/час: подсветка жёлтым

**Интерактивность:**
- Hover на столбик: tooltip с деталями
  - Дата
  - Стоимость
  - Количество токенов
- Footer: общая сумма за период

**Размеры:**
- Высота chart area: 120px
- Ширина столбика: auto (по количеству дней)
- Gap между столбиками: 2px

### 2.7 Actions Menu

```
┌─────────────────────────────────────────────┐
│  ↻  Refresh Now                             │
│  🔑 Switch Account...                       │
│  📊 Usage Dashboard                         │
│  ⚡ Status Page                             │
└─────────────────────────────────────────────┘
```

**MVP Actions:**
- **Refresh Now** — принудительное обновление (с debounce 10s)

**v1.1+ Actions:**
- Switch Account (для провайдеров с несколькими аккаунтами)
- Usage Dashboard (открыть отдельное окно)
- Status Page (открыть в браузере)

**Стиль:**
- Иконка (16×16) + текст (13px)
- Hover: --bg-hover
- Padding: 8px 12px
- Border-radius: 6px

### 2.8 Footer

```
┌─────────────────────────────────────────────┐
│  Settings...                                │
│  About UsageBar                             │
│  Quit                                       │
└─────────────────────────────────────────────┘
```

**Разделитель:** 1px border-top перед Settings

**Стиль:**
- Текст: 13px, --text-secondary
- Hover: --text-primary + --bg-hover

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

> **Референсы:** см. [docs/ui-references/README.md](ui-references/README.md) для визуальных примеров

### 5.1 Colors — Dark Theme (Primary)

**Стиль:** Glassmorphism — полупрозрачные поверхности с backdrop-blur

```css
/* Backgrounds (glassmorphism) */
--bg-popup: rgba(15, 23, 42, 0.85);         /* Полупрозрачный slate-900 */
--bg-card: rgba(30, 41, 59, 0.6);           /* Карточки slate-800 */
--bg-hover: rgba(51, 65, 85, 0.5);          /* Hover state slate-700 */
--bg-tab: rgba(51, 65, 85, 0.4);            /* Неактивный таб */
--bg-tab-active: rgba(59, 130, 246, 0.8);   /* Активный таб blue-500 */
--bg-progress: rgba(100, 116, 139, 0.3);    /* Фон progress bar */

/* Backdrop blur */
--backdrop-blur: blur(20px);
--backdrop-saturate: saturate(180%);

/* Text */
--text-primary: #f8fafc;                     /* slate-50 */
--text-secondary: #94a3b8;                   /* slate-400 */
--text-muted: #64748b;                       /* slate-500 */

/* Accent */
--accent-primary: #3b82f6;                   /* blue-500 */
--accent-secondary: #06b6d4;                 /* cyan-500 */
--accent-hover: #2563eb;                     /* blue-600 */

/* Progress bar colors (по уровню использования) */
--progress-ok: #22c55e;                      /* green-500 (0-50%) */
--progress-warning: #f97316;                 /* orange-500 (50-80%) */
--progress-critical: #ef4444;                /* red-500 (80-100%) */

/* Status indicators */
--status-ok: #22c55e;
--status-warning: #f59e0b;
--status-critical: #ef4444;
--status-error: #6b7280;

/* Borders */
--border-color: rgba(148, 163, 184, 0.2);    /* slate-400 transparent */
--border-radius: 12px;                        /* Popup corners */
--border-radius-md: 8px;                      /* Cards, buttons */
--border-radius-sm: 4px;                      /* Progress bars */

/* Shadows */
--shadow-popup: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
--shadow-card: 0 4px 6px -1px rgba(0, 0, 0, 0.2);
```

### 5.2 Colors — Light Theme

```css
/* Backgrounds (glassmorphism light) */
--bg-popup: rgba(255, 255, 255, 0.9);        /* Полупрозрачный белый */
--bg-card: rgba(248, 250, 252, 0.8);         /* slate-50 */
--bg-hover: rgba(241, 245, 249, 0.8);        /* slate-100 */
--bg-tab: rgba(226, 232, 240, 0.5);          /* slate-200 */
--bg-tab-active: rgba(99, 102, 241, 0.9);    /* indigo-500 */
--bg-progress: rgba(203, 213, 225, 0.5);     /* slate-300 */

/* Text */
--text-primary: #1e293b;                      /* slate-800 */
--text-secondary: #64748b;                    /* slate-500 */
--text-muted: #94a3b8;                        /* slate-400 */

/* Accent */
--accent-primary: #6366f1;                    /* indigo-500 */
--accent-secondary: #8b5cf6;                  /* violet-500 */

/* Borders */
--border-color: rgba(148, 163, 184, 0.3);
--shadow-popup: 0 25px 50px -12px rgba(0, 0, 0, 0.15);
```

### 5.3 Theme Switching

```typescript
// Режимы темы
type ThemeMode = 'light' | 'dark' | 'system';

// CSS класс на root элементе
// <html class="dark"> или <html class="light">

// Переключение через Settings или system preference
@media (prefers-color-scheme: dark) {
  :root { /* dark theme tokens */ }
}
```

### 5.4 Typography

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

### 5.5 Spacing

```css
--spacing-1: 4px;
--spacing-2: 8px;
--spacing-3: 12px;
--spacing-4: 16px;
--spacing-5: 20px;
--spacing-6: 24px;
--spacing-8: 32px;
```

### 5.6 Components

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

### Popover — Glassmorphism
- [ ] Полупрозрачный фон с backdrop-blur
- [ ] Corner radius 12px
- [ ] Subtle shadow для глубины
- [ ] Открывается по клику на иконку без задержки (< 100ms)
- [ ] Автоматически закрывается при потере фокуса

### Popover — Provider Tabs
- [ ] Табы Claude и Codex отображаются
- [ ] Активный таб визуально выделен (заливка + тень)
- [ ] Status indicator под табом (цветная линия)
- [ ] Переключение между табами работает
- [ ] Горизонтальный скролл при > 4 провайдеров

### Popover — Usage Metrics
- [ ] Session и Weekly блоки отображаются
- [ ] Progress bars визуально соответствуют процентам
- [ ] Цвет progress bar меняется по порогам (green/orange/red)
- [ ] Таймеры обновляются в реальном времени
- [ ] Форматирование: "X% used", "Resets in Xh Xm"

### Popover — Cost & Chart
- [ ] Cost section отображает токены за сегодня и 30 дней
- [ ] Usage chart показывает bar chart
- [ ] Переключатель периода (Day/Week/Month)
- [ ] Hover на столбик показывает tooltip с деталями
- [ ] Chart collapsible (раскрывается/сворачивается)

### Themes
- [ ] Dark theme работает (glassmorphism тёмный)
- [ ] Light theme работает (glassmorphism светлый)
- [ ] Переключение в Settings
- [ ] System preference detection (опционально)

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
- [ ] Glassmorphism popup (backdrop-blur)
- [ ] Provider tabs (Claude + Codex)
- [ ] Session + Weekly progress bars
- [ ] Reset таймеры
- [ ] Cost section (токены)
- [ ] Usage chart (day/week/month bar chart)
- [ ] Темы: Dark + Light с переключением
- [ ] Tray-иконка (двухполосная)
- [ ] Rich tooltip
- [ ] Settings (базовые секции)
- [ ] Уведомления (threshold alerts)

### v1.1 (Фаза 4-5)
- [ ] Cursor провайдер
- [ ] Multi-account support (Switch Account)
- [ ] Usage Dashboard (отдельное окно)
- [ ] Pace indicator
- [ ] Extra usage ($ лимит)

### v1.2+ (Фаза 6+)
- [ ] Gemini CLI провайдер
- [ ] "Merge Icons" режим
- [ ] Advanced icon режим (брендовые иконки)
- [ ] Keyboard shortcuts
- [ ] Кастомизация цветов progress bar

---

## Заключение

Данная спецификация описывает минималистичный, функциональный UI для UsageBar в стиле CodexBar. Ключевые качества:

1. **Читаемость с одного взгляда** — двухполосная метафора, чёткие числа
2. **Минимализм** — никакого лишнего, только суть
3. **Нативность** — следование платформенным гайдлайнам Windows/Linux
4. **Плавность** — все переходы анимированы, без резких изменений
5. **Понятность** — дружелюбные микротексты, никакого жаргона

Следование этой спецификации обеспечит **высокое качество UX** и соответствие ожиданиям пользователей, знакомых с CodexBar.

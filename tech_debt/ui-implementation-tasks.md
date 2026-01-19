# UI Implementation Track — UsageBar

**Статус:** активный параллельный трек
**UI Спецификация:** [docs/UI-SPECIFICATION.md](../docs/UI-SPECIFICATION.md)
**UI Референс:** [CodexBar by steipete](https://github.com/steipete/CodexBar)

---

## Обзор UI Track

Этот документ содержит детальный чек-лист UI компонентов UsageBar, реализуемых параллельно с основными фазами разработки.

**Философия дизайна:**
- Минимализм в стиле CodexBar
- Читаемость "с одного взгляда"
- Двухполосный прогресс-метр (Session top / Weekly bottom)
- Нативность для Windows/Linux

---

## UI Roadmap по фазам

| Фаза | UI Компоненты | Статус |
|------|---------------|--------|
| **Фаза 1 (MVP)** | Базовая tray-иконка, простой popover, таблица метрик | [ ] |
| **Фаза 3 (MVP)** | Rich tooltip, countdown, tray states (OK/Warn/Critical) | [ ] |
| **Фаза 4 (v1.1)** | Dashboard window, графики day/week/month, фильтры | [ ] |
| **Фаза 5-6 (v1.1-1.2)** | Multi-provider view, Settings (full), Diagnostics | [ ] |
| **Фаза 8 (v1.2+)** | Темы, кастомизация, advanced icon modes | [ ] |

---

## Матрица компонентов

### ✅ Легенда приоритетов
- 🔴 **MVP Critical** — без этого приложение нефункционально
- 🟡 **MVP Nice-to-have** — желательно для MVP, но можно отложить
- 🟢 **Post-MVP** — после первого релиза

---

## [ ] Компонент 1: Tray Icon (базовая версия)

**Фаза:** 1 (MVP)
**Приоритет:** 🔴 MVP Critical
**Файлы:** `src/frontend/src/components/TrayIcon.vue`, Tauri tray API

### Задачи реализации

#### [ ] 1.1 Базовая иконка в tray (одноцветная)
- [ ] Интеграция с Tauri v2 tray API
- [ ] Статическая PNG иконка 16×16 (Windows), 22×22 (Linux)
- [ ] Проверка отображения в системном трее (Windows/Linux)
- [ ] Template mode для адаптации под светлую/тёмную тему ОС

**Acceptance Criteria:**
- Иконка видна в system tray после запуска приложения
- Иконка корректно отображается в light/dark режимах ОС

---

#### [ ] 1.2 Клик по иконке → открытие popover
- [ ] Событие клика на tray icon
- [ ] Позиционирование popover рядом с иконкой (platform-aware)
- [ ] Popover закрывается при клике вне окна (blur)
- [ ] Popover закрывается по Escape

**Acceptance Criteria:**
- Клик открывает popover в < 100ms
- Popover позиционируется корректно на всех разрешениях
- Blur/Escape закрывают popover без глюков

---

### Отложено на Фазу 3 (MVP UX)
- Двухполосный прогресс в иконке (Session/Weekly)
- Цветовые состояния (OK/Warning/Critical/Error)
- Tooltip при hover

---

## [ ] Компонент 2: Popover Window (базовая версия)

**Фаза:** 1 (MVP)
**Приоритет:** 🔴 MVP Critical
**Файлы:** `src/frontend/src/components/Popover.vue`, `src/frontend/src/views/PopoverView.vue`

### Задачи реализации

#### [ ] 2.1 Базовая структура окна
- [ ] Фиксированная ширина 320px
- [ ] Динамическая высота (min 240px)
- [ ] Corner radius 8px
- [ ] Padding 16px
- [ ] Секции: Header / Content / Footer

**Структура:**
```vue
<template>
  <div class="popover-container">
    <PopoverHeader />
    <PopoverContent />
    <PopoverFooter />
  </div>
</template>
```

**Acceptance Criteria:**
- Окно корректно рендерится с заданными размерами
- Секции визуально разделены (border/spacing)

---

#### [ ] 2.2 Header: название + update indicator
- [ ] Название приложения + иконка (14px font, semibold)
- [ ] Update timestamp: "Updated just now / 2m ago" (11px, secondary)
- [ ] Опциональный spinner при обновлении

**Макет:**
```
┌──────────────────────────────────────┐
│ 📊 UsageBar          [⟳] Updated now │
└──────────────────────────────────────┘
```

**Acceptance Criteria:**
- Timestamp обновляется в реальном времени
- Spinner показывается только во время refresh
- Текст "Updated Xm ago" форматируется корректно

---

#### [ ] 2.3 Content: таблица метрик (single provider)
- [ ] Таблица с колонками: Provider / Model / Session / Weekly
- [ ] Данные из API `/status`
- [ ] Состояния: Loading / Empty / Error / Success
- [ ] Форматирование чисел: K/M формат (1.2K, 50K)

**Пример данных:**
| Provider | Model | Session | Weekly |
|----------|-------|---------|--------|
| Claude Code | sonnet | 3.8K / 5K | 42K / 50K |

**Acceptance Criteria:**
- Таблица корректно отображает данные от 1 до N провайдеров
- Loading state показывает skeleton/spinner
- Error state показывает понятное сообщение
- Числа форматируются с K/M суффиксами

---

#### [ ] 2.4 Footer: базовые действия
- [ ] Кнопка "Refresh" (manual update)
- [ ] Кнопка "Settings" (открывает Settings window)
- [ ] Кнопка "Quit" (выход из приложения)

**Макет:**
```
┌──────────────────────────────────────┐
│ [⟳ Refresh] [⚙ Settings]      [Quit]│
└──────────────────────────────────────┘
```

**Acceptance Criteria:**
- Кнопки работают без задержек
- Refresh имеет debounce 10s (защита от спама)
- Settings открывает отдельное окно
- Quit корректно завершает приложение

---

### Отложено на Фазу 3-4
- Provider selector (dropdown)
- Progress bars (визуальные полоски вместо текста)
- Countdown таймеры "Resets in 2h 14m"
- Компактный multi-provider view

---

## [ ] Компонент 3: Design System (базовые токены)

**Фаза:** 1 (MVP)
**Приоритет:** 🔴 MVP Critical
**Файлы:** `src/frontend/src/styles/tokens.css`, `src/frontend/src/styles/global.css`

### Задачи реализации

#### [ ] 3.1 CSS переменные (design tokens)
- [ ] Colors: primary, status (ok/warning/critical/error), text, backgrounds
- [ ] Typography: font sizes (11-16px), weights, line-heights
- [ ] Spacing: 4px increments (4, 8, 12, 16, 20, 24, 32)
- [ ] Components: border-radius, shadows, transitions

**Файл: `tokens.css`**
```css
:root {
  /* Colors */
  --primary: #2563eb;
  --status-ok: #10b981;
  --status-warning: #f59e0b;
  --status-critical: #ef4444;
  --status-error: #6b7280;

  /* Typography */
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", "Roboto", sans-serif;
  --text-xs: 11px;
  --text-sm: 12px;
  --text-base: 13px;
  --text-lg: 14px;
  --text-xl: 16px;

  /* Spacing */
  --spacing-1: 4px;
  --spacing-2: 8px;
  --spacing-3: 12px;
  --spacing-4: 16px;
  --spacing-6: 24px;
  --spacing-8: 32px;

  /* Components */
  --border-radius: 8px;
  --border-radius-sm: 4px;
  --transition: 200ms ease-in-out;
}
```

**Acceptance Criteria:**
- Все компоненты используют CSS переменные (не хардкод)
- Изменение токена глобально обновляет весь UI
- Токены соответствуют спецификации

---

#### [ ] 3.2 Базовые компоненты (buttons, badges)
- [ ] Button component (primary, secondary, ghost variants)
- [ ] Badge component (status indicators)
- [ ] Skeleton loader (для loading states)

**Файлы:**
- `src/frontend/src/components/ui/Button.vue`
- `src/frontend/src/components/ui/Badge.vue`
- `src/frontend/src/components/ui/Skeleton.vue`

**Acceptance Criteria:**
- Компоненты переиспользуются во всём приложении
- Hover/Active/Disabled состояния работают корректно
- Соответствие дизайн-токенам

---

## [ ] Компонент 4: Tray Icon (advanced — двухполосный индикатор)

**Фаза:** 3 (MVP UX)
**Приоритет:** 🔴 MVP Critical
**Файлы:** `src/frontend/src/utils/iconGenerator.ts`, Tauri tray API

### Задачи реализации

#### [ ] 4.1 Генератор иконок (canvas-based)
- [ ] Canvas API для динамической отрисовки иконки
- [ ] Двухполосная структура:
  - Top bar (8px высота): Session window
  - Bottom bar (2px высота): Weekly window
- [ ] Fill на основе % remaining

**Функция:**
```typescript
function generateTrayIcon(
  sessionPercent: number,
  weeklyPercent: number,
  state: 'ok' | 'warning' | 'critical' | 'error'
): ImageData
```

**Acceptance Criteria:**
- Иконка генерируется динамически на основе метрик
- Двухполосная структура чётко различима
- Производительность: < 50ms на генерацию

---

#### [ ] 4.2 Цветовые состояния
- [ ] OK: яркие полоски (зелёные оттенки)
- [ ] Warning (70%): жёлтые оттенки
- [ ] Critical (90%): красные оттенки
- [ ] Error/Stale: серые, dim (opacity 50%)

**Пороги:**
```typescript
if (percent >= 70) return 'ok';
if (percent >= 30) return 'warning';
return 'critical';
```

**Acceptance Criteria:**
- Цвета соответствуют состояниям из спецификации
- Переходы между состояниями плавные (300ms)
- Цвета читаемы на светлом/тёмном фоне ОС

---

#### [ ] 4.3 Tooltip (rich)
- [ ] Hover over tray icon → показать tooltip
- [ ] Формат:
  ```
  Claude Code
  Session: 3.8K / 5K (76%)
  Weekly: 42K / 50K (84%)
  Resets in 2h 14m / 3d 5h
  ```
- [ ] Обновление данных без пересоздания tooltip

**Acceptance Criteria:**
- Tooltip появляется мгновенно (< 50ms)
- Данные актуальные (синхронизация с API)
- Форматирование соответствует микротекстам из спецификации

---

## [ ] Компонент 5: Popover (enhanced — progress bars + countdown)

**Фаза:** 3 (MVP UX)
**Приоритет:** 🔴 MVP Critical
**Файлы:** `src/frontend/src/components/ProgressBar.vue`, `src/frontend/src/components/Countdown.vue`

### Задачи реализации

#### [ ] 5.1 Progress Bar component
- [ ] Визуальная полоска прогресса
- [ ] Высота: 8px (session), 6px (weekly)
- [ ] Corner radius: 4px
- [ ] Цвет заливки: на основе состояния (ok/warning/critical)
- [ ] Анимация изменения ширины (300ms ease-out)

**Компонент:**
```vue
<ProgressBar
  :value="3800"
  :max="5000"
  :state="'ok'"
  height="8px"
/>
```

**Acceptance Criteria:**
- Полоска корректно отображает процент заполнения
- Цвет меняется на основе порогов
- Анимация плавная, без рывков

---

#### [ ] 5.2 Countdown Timer component
- [ ] Динамический обратный отсчёт до сброса лимита
- [ ] Формат: "Resets in 2h 14m" (человекочитаемый)
- [ ] Обновление каждую секунду/минуту
- [ ] Поддержка: секунды, минуты, часы, дни

**Функция форматирования:**
```typescript
function formatCountdown(resetTimestamp: Date): string {
  // "45s" | "12m" | "2h 30m" | "3d 5h"
}
```

**Acceptance Criteria:**
- Таймер обновляется без рывков UI
- Форматирование соответствует спецификации
- При достижении 0 → показывается "Resetting..."

---

#### [ ] 5.3 Карточный layout (single provider)
- [ ] Блочная компоновка: Session block + Weekly block
- [ ] Каждый блок:
  - Заголовок (uppercase, 11px)
  - Progress bar
  - Метрика "used / limit" (13px, right-aligned)
  - Countdown (11px, italic)

**Макет:**
```
┌──────────────────────────────────────┐
│ SESSION (5-hour window)              │
│ ████████████░░░░░░░░░░░░ 3.8K / 5K  │
│ Resets in 1h 24m                     │
│                                      │
│ WEEKLY (rolling 7 days)              │
│ ███████████████████░░░░░ 42K / 50K  │
│ Resets in 3d 12h                     │
└──────────────────────────────────────┘
```

**Acceptance Criteria:**
- Блоки визуально разделены (spacing 16px)
- Прогресс-бары и текст выровнены
- Responsive: корректно отображается на разных DPI

---

## [ ] Компонент 6: Settings Window

**Фаза:** 5-6 (v1.1-1.2)
**Приоритет:** 🟡 MVP Nice-to-have
**Файлы:** `src/frontend/src/views/SettingsView.vue`

### Задачи реализации

#### [ ] 6.1 Структура окна Settings
- [ ] Размеры: 500×600px (resizable, min 400×500)
- [ ] Секции: табы или sidebar навигация
- [ ] Секции: Providers / Display / Refresh / Notifications / Diagnostics
- [ ] Кнопки: Save, Cancel, Apply

**Acceptance Criteria:**
- Окно открывается из popover footer
- Навигация между секциями без задержек
- Изменения сохраняются в config.json

---

#### [ ] 6.2 Секция: Providers
- [ ] Список активных провайдеров (checkboxes)
- [ ] Enable/disable переключатели
- [ ] Drag-and-drop для изменения порядка (или ↑↓ кнопки)
- [ ] Статус авторизации (если требуется)
- [ ] Кнопка "Configure" для Cursor/Gemini (cookies/OAuth)

**Acceptance Criteria:**
- Изменения применяются без перезапуска
- Порядок провайдеров сохраняется в config
- Статус авторизации обновляется в реальном времени

---

#### [ ] 6.3 Секция: Display
- [ ] Tray Icon Mode: radio buttons (Single / Merge / Icon Per Provider)
- [ ] Show Session window (checkbox)
- [ ] Show Weekly window (checkbox)
- [ ] Number Format: radio (Remaining / Used / Percentage only)

**Acceptance Criteria:**
- Изменения видны в tray icon немедленно
- Форматы чисел применяются во всём UI

---

#### [ ] 6.4 Секция: Refresh Intervals
- [ ] Auto-refresh interval: dropdown (30s / 1m / 2m / 5m / Off)
- [ ] Respect provider rate limits (checkbox)
- [ ] Pause when usage is stable (checkbox)
- [ ] Manual refresh debounce: input field (seconds)

**Acceptance Criteria:**
- Интервалы применяются без перезапуска
- Debounce защищает от частых запросов

---

#### [ ] 6.5 Секция: Notifications
- [ ] Threshold alerts: checkboxes (70%, 90%)
- [ ] Cooldown: input field (minutes)
- [ ] Show desktop notifications (checkbox)
- [ ] Play sound on critical (checkbox)

**Acceptance Criteria:**
- Уведомления срабатывают на заданных порогах
- Cooldown предотвращает спам

---

#### [ ] 6.6 Секция: Diagnostics
- [ ] Список провайдеров с статусами (OK/FAIL)
- [ ] Binary path для каждого CLI
- [ ] Версия CLI
- [ ] Краткая причина ошибки (если FAIL)
- [ ] Кнопка "Copy Debug Info" (копирует в буфер обмена)

**Acceptance Criteria:**
- Статусы обновляются при открытии секции
- Debug info содержит все релевантные данные (версии, пути, ошибки)

---

## [ ] Компонент 7: History/Dashboard Window

**Фаза:** 4 (v1.1)
**Приоритет:** 🟡 MVP Nice-to-have
**Файлы:** `src/frontend/src/views/DashboardView.vue`, chart library integration

### Задачи реализации

#### [ ] 7.1 Структура окна Dashboard
- [ ] Размеры: 800×600px (resizable)
- [ ] Filters toolbar (top, 15% высоты)
- [ ] Chart area (main, 55% высоты)
- [ ] Data table (bottom, 30% высоты)

**Acceptance Criteria:**
- Окно открывается из popover footer "History"
- Секции корректно ресайзятся при изменении размера окна

---

#### [ ] 7.2 Filters Toolbar
- [ ] Provider selector: dropdown (All / Claude Code / Codex CLI / ...)
- [ ] Period selector: segmented control (Day / Week / Month)
- [ ] Model selector: dropdown (если применимо)
- [ ] Date range picker: from-to dates
- [ ] Export button: CSV / JSON

**Acceptance Criteria:**
- Фильтры применяются мгновенно (< 500ms)
- Date picker нативный или библиотечный (удобный)
- Export корректно экспортирует отфильтрованные данные

---

#### [ ] 7.3 Chart Area (line chart)
- [ ] Интеграция chart library (Chart.js / Recharts / ECharts)
- [ ] Multi-series line chart (разные провайдеры = разные цвета)
- [ ] X-axis: временная шкала (час/день в зависимости от периода)
- [ ] Y-axis: usage (tokens или %, автомасштабирование)
- [ ] Легенда с toggle (клик скрывает/показывает серию)
- [ ] Hover tooltip с точными значениями

**Acceptance Criteria:**
- График загружается быстро (< 1s для 30 дней)
- Hover tooltip показывает timestamp + usage
- Легенда функциональна (toggle серий)

---

#### [ ] 7.4 Data Table
- [ ] Колонки: Timestamp / Provider / Model / Session Used / Weekly Used / Status
- [ ] Сортировка по колонкам (click header)
- [ ] Inline search/filter
- [ ] Pagination (если > 100 строк)

**Acceptance Criteria:**
- Сортировка работает корректно (asc/desc)
- Поиск фильтрует данные в реальном времени
- Pagination не ломает производительность

---

## [ ] Компонент 8: Multi-Provider View (compact list)

**Фаза:** 5 (v1.1)
**Приоритет:** 🟢 Post-MVP
**Файлы:** `src/frontend/src/components/ProviderCard.vue`

### Задачи реализации

#### [ ] 8.1 Provider Selector в Popover Header
- [ ] Dropdown: "All Providers" / "Claude Code" / "Codex CLI" / ...
- [ ] Брендовые иконки провайдеров
- [ ] Переключение обновляет Content area

**Acceptance Criteria:**
- Dropdown работает без задержек
- Иконки провайдеров корректные (brand identity)

---

#### [ ] 8.2 Compact Provider Cards (All Providers view)
- [ ] Одна строка: имя + статус badge + % remaining
- [ ] Мини progress bar (4px высота)
- [ ] Кликабельно → открывает детальный view провайдера

**Макет:**
```
┌──────────────────────────────────────┐
│ Claude Code               [•OK] 76%  │
│ ██████████████░░░░░░░░░░             │
│                                      │
│ Codex CLI                 [•OK] 64%  │
│ ████████████░░░░░░░░░░░░             │
└──────────────────────────────────────┘
```

**Acceptance Criteria:**
- Список скроллится, если > 5 провайдеров
- Клик открывает single provider view
- Статус badge соответствует состояниям

---

## [ ] Компонент 9: Advanced Features (Post-MVP)

**Фаза:** 8 (v1.2+)
**Приоритет:** 🟢 Post-MVP

### Задачи реализации

#### [ ] 9.1 Темы (Light / Dark / Auto)
- [ ] Theme switcher в Settings
- [ ] CSS переменные для light/dark режимов
- [ ] Auto mode: синхронизация с темой ОС

---

#### [ ] 9.2 Кастомизация цветов
- [ ] Color pickers для status colors
- [ ] Preview изменений в реальном времени

---

#### [ ] 9.3 Advanced Icon Mode
- [ ] Брендовые иконки вместо progress bars
- [ ] Процентная метка рядом с иконкой

---

#### [ ] 9.4 Keyboard Shortcuts
- [ ] Global hotkey для открытия popover
- [ ] Keyboard navigation внутри popover (Tab, Enter, Escape)

---

## Acceptance Criteria Summary (по компонентам)

### Tray Icon
- [x] Иконка видна в system tray
- [ ] Двухполосный прогресс-метр реализован
- [ ] Цветовые состояния различимы
- [ ] Tooltip показывает актуальные данные
- [ ] Hover без задержек

### Popover
- [ ] Открывается по клику < 100ms
- [ ] Все метрики видны без скролла (1-2 провайдера)
- [ ] Progress bars соответствуют процентам
- [ ] Таймеры обновляются в реальном времени
- [ ] Footer кнопки всегда доступны

### Settings
- [ ] Все настройки применяются без перезапуска
- [ ] Изменения сохраняются немедленно
- [ ] Валидация полей с понятными ошибками
- [ ] Diagnostics показывает актуальный статус

### History/Dashboard
- [ ] График загружается < 1s для 30 дней
- [ ] Zoom/pan работают плавно
- [ ] Экспорт данных корректен
- [ ] Фильтры применяются мгновенно

---

## Инструменты и библиотеки

### Обязательные
- **Vue 3** — фреймворк UI
- **Vite** — сборщик
- **Tauri 2** — tray/window API
- **CSS Variables** — design tokens

### Рекомендуемые
- **Chart.js / ECharts** — графики (Фаза 4)
- **date-fns** — форматирование дат/таймеров
- **Pinia** — state management (опционально)

---

## Связь с основными фазами

| Основная фаза | UI Tasks | Чек-лист компонентов |
|---------------|----------|----------------------|
| Фаза 1 (MVP) | Компоненты 1-3 | Tray (базовая), Popover (базовая), Design System |
| Фаза 3 (MVP UX) | Компоненты 4-5 | Tray (advanced), Popover (enhanced) |
| Фаза 4 (v1.1) | Компонент 7 | History/Dashboard |
| Фаза 5-6 (v1.1-1.2) | Компоненты 6, 8 | Settings, Multi-Provider |
| Фаза 8 (v1.2+) | Компонент 9 | Advanced Features |

---

## Примечания

1. **Спецификация — источник истины**: при конфликтах между этим документом и [UI-SPECIFICATION.md](../docs/UI-SPECIFICATION.md), приоритет имеет спецификация.

2. **Итеративность**: начинаем с базовых версий (Фаза 1), затем улучшаем (Фаза 3+).

3. **CodexBar как эталон**: при неясностях — смотрим на [CodexBar UI](https://github.com/steipete/CodexBar).

4. **Кроссплатформенность**: тестировать на Windows И Linux на каждом этапе.

5. **Accessibility**: keyboard navigation и screen reader support — в Post-MVP (Фаза 8).

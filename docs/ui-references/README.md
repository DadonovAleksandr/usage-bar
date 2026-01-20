# UI Референсы — UsageBar

Референсы основаны на приложении **CodexBar** (macOS menubar multi-provider usage tracker).

## Файлы референсов

| Файл | Описание | Тема | Ключевые элементы |
|------|----------|------|-------------------|
| `1.png` | Popup Claude (светлая тема) | Light | Табы провайдеров, Session/Weekly/Sonnet/Extra usage, Cost |
| `2.jpeg` | Popup Claude + Cost history chart | Dark | Bar chart 30 дней, развёрнутая секция Cost history |
| `3.png` | Popup Claude полный (светлая) | Light | Все секции, footer actions |
| `4.jpg` | Popup Antigravity (тёмная) | Dark | Другой провайдер, Claude/Gemini Pro/Gemini Flash метрики |
| `5.png` | Popup MiniMax (тёмная) | Dark | 7 провайдеров в табах, compact view |
| `6.jpg` | Popup Codex + Credits chart | Dark | Codex провайдер, Session/Weekly/Code review, Credits chart |
| `7.jpg` | Popup Codex (светлая, размытая) | Light | Светлая тема, градиентный фон |
| `8.jpg` | Popup Claude минимальный | Dark | Минимальная версия без табов |

## Анализ дизайн-паттернов

### Общий стиль

- **Glassmorphism**: полупрозрачный фон с backdrop-blur
- **Rounded corners**: 12-16px для popup, 8px для карточек
- **Gradient backgrounds**: синий → фиолетовый → бирюзовый (тёмная), фиолетовый → розовый (светлая)
- **Shadow**: subtle drop shadow для глубины

### Цветовая палитра

#### Тёмная тема (основная)
```css
--bg-popup: rgba(15, 23, 42, 0.85);        /* Полупрозрачный тёмно-синий */
--bg-card: rgba(30, 41, 59, 0.6);          /* Карточки */
--bg-tab-active: rgba(59, 130, 246, 0.8);  /* Активный таб */

--text-primary: #f8fafc;                    /* Белый */
--text-secondary: #94a3b8;                  /* Серо-голубой */
--text-muted: #64748b;                      /* Приглушённый */

--accent-blue: #3b82f6;                     /* Синий акцент */
--accent-cyan: #06b6d4;                     /* Бирюзовый */

--progress-ok: #22c55e;                     /* Зелёный (< 50%) */
--progress-warning: #f97316;                /* Оранжевый (50-80%) */
--progress-critical: #ef4444;               /* Красный (> 80%) */
--progress-bg: rgba(100, 116, 139, 0.3);   /* Фон прогресс-бара */
```

#### Светлая тема
```css
--bg-popup: rgba(255, 255, 255, 0.9);       /* Полупрозрачный белый */
--bg-card: rgba(248, 250, 252, 0.8);        /* Карточки */
--bg-tab-active: rgba(99, 102, 241, 0.9);   /* Активный таб (индиго) */

--text-primary: #1e293b;                     /* Тёмно-синий */
--text-secondary: #64748b;                   /* Серый */
--text-muted: #94a3b8;                       /* Светло-серый */
```

### Структура Popup

```
┌─────────────────────────────────────────────┐
│  [Codex] [Claude*] [Cursor] [Gemini] ...    │  ← Табы провайдеров
├─────────────────────────────────────────────┤
│  Claude                    email@gmail.com  │  ← Заголовок
│  Updated just now                      Max  │  ← Статус + план
├─────────────────────────────────────────────┤
│  Session                                    │
│  ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │  ← Progress bar
│  15% used                    Resets in 1h 23m│
├─────────────────────────────────────────────┤
│  Weekly                                     │
│  ████████████████████████░░░░░░░░░░░░░░░░  │
│  46% used                    Resets in 2d 1h│
│  Pace: Behind (-42%) · Lasts to reset       │  ← Опционально
├─────────────────────────────────────────────┤
│  Sonnet                                     │
│  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  0% used                                    │
├─────────────────────────────────────────────┤
│  Extra usage                          0%    │  ← Опционально
│  This month: $ 0.00 / $ 2000.00             │
├─────────────────────────────────────────────┤
│  Cost                                   >   │  ← Раскрываемая секция
│  Today: $ 0.04 · 15K tokens                 │
│  Last 30 days: $ 254.24 · 218M tokens       │
├─────────────────────────────────────────────┤
│  Cost history (30 days)                 >   │  ← Chart popup
├─────────────────────────────────────────────┤
│  ↻ Refresh Now                              │
│  🔑 Switch Account...                       │
│  📊 Usage Dashboard                         │
│  ⚡ Status Page                             │
├─────────────────────────────────────────────┤
│  Settings...                                │
│  About UsageBar                             │
│  Quit                                       │
└─────────────────────────────────────────────┘
```

### Компоненты

#### Табы провайдеров
- Иконки 20x20px + текст
- Индикатор статуса (зелёная точка/линия под табом)
- Активный таб: заливка + тень
- Горизонтальный скролл при > 4 провайдеров

#### Progress bars
- Высота: 6-8px
- Border radius: 4px (полностью скруглённые)
- Градиентная заливка (опционально)
- Фон: полупрозрачный серый

#### Bar Chart (Cost history)
- Столбики: оранжевые/бирюзовые
- Подсветка текущего дня: жёлтый
- Ось X: даты
- Hover tooltip: детали дня
- Footer: Total (30d)

#### Footer actions
- Иконки + текст
- Hover: подсветка фона
- Разделитель перед Settings/About/Quit

### Типографика

```css
--font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", sans-serif;

--font-size-xs: 11px;    /* Timestamps, secondary info */
--font-size-sm: 12px;    /* Percentages, values */
--font-size-base: 13px;  /* Main text */
--font-size-lg: 14px;    /* Provider names */
--font-size-xl: 15px;    /* Headers */

--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
```

### Spacing

```css
--spacing-xs: 4px;
--spacing-sm: 8px;
--spacing-md: 12px;
--spacing-lg: 16px;
--spacing-xl: 20px;

--popup-padding: 12px;
--section-gap: 12px;
--item-gap: 6px;
```

## Требования для MVP

### Включить
- Табы: Claude, Codex (только 2 провайдера)
- Session + Weekly метрики с progress bars
- Reset таймеры
- Cost секция (токены)
- Refresh Now
- Settings / About / Quit
- Переключение тем (светлая/тёмная)
- График usage за день/неделю/месяц

### Отложить на v1.1+
- Extra usage
- Sonnet/отдельные модели
- Switch Account
- Usage Dashboard (отдельное окно)
- Status Page
- Pace indicator

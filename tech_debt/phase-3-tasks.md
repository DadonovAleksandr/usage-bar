# Фаза 3. MVP: уведомления, tooltip, countdown и дебаунс

**Цель:** довести UX MVP до требований: rich tooltip, countdown, пороговые уведомления, защита от спама и расширение popup (Cost Section + Bar chart).

**Результат:** уведомления на порогах с cooldown; tooltip с used/limit, % и таймерами; ручной refresh с debouncing и UI-обратной связью; расширенный popup с Cost Section и Bar chart; индикация состояния в иконке tray.

**Риски/зависимости:** различия нотификаций по ОС; корректность расчёта таймеров; UX-поведение popup (auto-close on blur); ограничения tooltip в разных Linux DE.

📐 **UI Референс:** [UI/UX Спецификация](../docs/UI-SPECIFICATION.md) — см. секции "Tray Icon" (tooltip, состояния), "Микротексты" (countdown форматы).

🎨 **Визуальные референсы:** [docs/ui-references/README.md](../docs/ui-references/README.md) — скриншоты CodexBar

✅ **UI Implementation:** [ui-implementation-tasks.md](ui-implementation-tasks.md) — Компоненты 4-5 (Tray advanced, Popover enhanced + Cost section + Bar chart)

---

## Предусловия (из Фаз 1-2)

Перед началом Фазы 3 должны быть готовы:

**Из Фазы 1 (инфраструктура):**
- [ ] HTTP endpoint `GET /api/status` возвращает `UsageSnapshotDto[]` по всем провайдерам
- [ ] `PollingService` с методом `RefreshAsync()` и хранением `LastRefreshAt`
- [ ] SQLite schema для snapshot'ов usage (таблица `usage_snapshot`)
- [ ] Базовый tray с popup и auto-close on blur
- [ ] IPC между Tauri и .NET sidecar работает стабильно

**Из Фазы 2 (реальные данные):**
- [ ] Claude Code provider работает через CLI (`claude usage`)
- [ ] Codex CLI provider работает через CLI (`codex usage`)
- [ ] JSON и Text парсеры корректно извлекают usage/limits
- [ ] Snapshots сохраняются в SQLite при каждом polling
- [ ] CLI команда `usagebar status` показывает реальные данные провайдеров

**Верификация:** перед началом Фазы 3 убедиться, что `usagebar status` показывает реальные данные хотя бы от одного провайдера (Claude Code или Codex CLI).

---

## Список задач

Ниже — детальный план работ по Фазе 3 с задачами, подзадачами и примерами кода. Формулировки ориентированы на стек: **.NET sidecar + Tauri v2 + Vue UI**.

---

### Опорные значения из референсов → дефолты MVP
**Наблюдения из референсов:**
- В CCSeva настроены **пороговые уведомления** (2 уровня) и **cooldown**, а обновление usage — каждые **30 секунд**.
- В Claude Usage Tracker есть **пороги 75/90/95%** и настраиваемый refresh **5–120 секунд**.
- В CodexBar есть пресеты refresh **1/2/5/15 минут** (дефолт 5 минут).
- В ClaudeMeter доступен auto‑refresh **1/5/10 минут**, а пороги настраиваются.

**Дефолты для MVP (UsageBar):**
- `thresholds`: **70% и 90%** (2 уровня).
- `cooldown`: **5 минут**.
- `debounce` ручного refresh: **10 секунд**.

**Почему так:** 2 уровня порогов встречаются в референсах и упрощают UX MVP; refresh‑интервалы у референсов находятся в диапазоне десятков секунд до минут, поэтому 10‑секундный debounce достаточен, чтобы не спамить парсингом/провайдерами.

---

### [ ] Task 1 — Определить модель порогов, cooldown и debounce (backend + shared contract)
**Цель:** формализовать правила уведомлений/обновлений, чтобы UI и backend опирались на одно и то же поведение.

**Подзадачи:**
1. Описать конфигурацию:
   - thresholds по умолчанию **70/90** (настраиваемые),
   - cooldown по умолчанию **5 минут**,
   - debounce для ручного refresh по умолчанию **10 секунд**.
2. Завести единый DTO/contract для:
   - текущих значений usage/лимитов,
   - процента,
   - таймера ресета 5h/weekly,
   - статуса обновления (ok/error/unknown/lastUpdated/nextUpdateAt),
   - состояния уведомлений (lastNotifiedAt, lastNotifiedPercent) **per provider**.
3. Зафиксировать контракт API, который отдаёт значения для tooltip/UI.
4. Определить SQLite таблицу `notification_state` для персистентного хранения состояния.

**Пример (C#, DTO):**
```csharp
public sealed record UsageSnapshotDto(
    string Provider,
    string Model,
    decimal UsedTokens,
    decimal LimitTokens,
    decimal PercentUsed, // 0..100
    DateTimeOffset Window5hResetAt,
    DateTimeOffset WeeklyResetAt,
    DateTimeOffset LastUpdatedAt,
    DateTimeOffset? NextUpdateAt,
    UsageStatus Status // Ok, Error, Unknown
);

public enum UsageStatus { Ok, Error, Unknown }

// Состояние уведомлений для каждого провайдера отдельно
public sealed record NotificationStateDto(
    string Provider,
    decimal[] Thresholds,
    TimeSpan Cooldown,
    DateTimeOffset? LastNotifiedAt,
    decimal? LastNotifiedThreshold // последний сработавший порог
);
```

**Пример (SQL, таблица состояния):**
```sql
CREATE TABLE IF NOT EXISTS notification_state (
    provider TEXT PRIMARY KEY,
    last_notified_at TEXT NULL,
    last_notified_threshold REAL NULL
);
```

---

### [ ] Task 2 — Реализовать вычисление countdown и процентов в sidecar
**Цель:** гарантировать правильные таймеры и % usage для 5h/weekly.

**Подзадачи:**
1. Вынести вычисления в отдельный сервис (например `UsageWindowCalculator`).
2. Обработать edge-cases:
   - `resetAt` в прошлом (пересчёт окна),
   - `limit = 0` или `limit = null` → статус `Unknown` вместо 0%,
   - `used > limit` → 100% (не больше),
   - округление процентов (для UI и уведомлений).
3. Покрыть unit-тестами (минимум: 5h/week, 0 limit, null limit, reset edge-case, overflow).

**Пример (C#, расчёт таймера):**
```csharp
public static TimeSpan GetCountdown(DateTimeOffset resetAt, DateTimeOffset now)
{
    var delta = resetAt - now;
    return delta < TimeSpan.Zero ? TimeSpan.Zero : delta;
}

public static (decimal? Percent, UsageStatus Status) CalcPercent(decimal used, decimal? limit)
{
    if (limit is null or <= 0)
        return (null, UsageStatus.Unknown);

    var percent = Math.Min(100m, Math.Round(used / limit.Value * 100m, 1));
    return (percent, UsageStatus.Ok);
}
```

---

### [ ] Task 3 — Реализовать дебаунс refresh в backend
**Цель:** защитить провайдеры от частых запросов/парсинга. Backend — единственный источник истины для debounce.

**Подзадачи:**
1. В `PollingService` добавить проверку `LastRefreshAt` + `MinRefreshInterval`.
2. При слишком частом вызове:
   - возвращать `429 Too Many Requests` с заголовком `Retry-After`,
   - в теле отдавать текущий snapshot + `retryAfterSeconds`.
3. Логировать "debounced refresh" как `Info`, чтобы понимать частоту.

**Пример (C#, debounce):**
```csharp
var elapsed = DateTimeOffset.UtcNow - _state.LastRefreshAt;
var remaining = _settings.MinRefreshInterval - elapsed;

if (remaining > TimeSpan.Zero)
{
    var retryAfter = (int)Math.Ceiling(remaining.TotalSeconds);
    return Results.Json(
        new { snapshot = currentSnapshot, retryAfterSeconds = retryAfter },
        statusCode: 429
    );
}

await _refresher.RefreshAsync();
_state.LastRefreshAt = DateTimeOffset.UtcNow;
return Results.Ok(newSnapshot);
```

---

### [ ] Task 4 — Реализовать пороговые уведомления в backend
**Цель:** единая логика нотификаций с cooldown, решение принимает backend. Уведомления обрабатываются **независимо для каждого провайдера**.

**Подзадачи:**
1. Для каждого провайдера рассчитать, пересёк ли usage следующий порог.
2. Проверить `cooldown` между уведомлениями **per provider**.
3. Возвращать в UI массив `NotificationDecision[]`, UI не пересчитывает пороги.
4. Хранить состояние нотификаций в SQLite (таблица `notification_state`), загружать при старте sidecar.
5. Сбрасывать `lastNotifiedThreshold` при пересечении reset-окна (usage упал ниже порогов).

**Пример (C#, проверка порога для одного провайдера):**
```csharp
public NotificationDecision CheckThreshold(UsageSnapshotDto snapshot, NotificationState state, DateTimeOffset now)
{
    if (snapshot.PercentUsed is null)
        return NotificationDecision.Skip();

    var percent = snapshot.PercentUsed.Value;
    var crossedThreshold = _settings.Thresholds
        .Where(t => percent >= t && t > (state.LastNotifiedThreshold ?? 0))
        .OrderByDescending(t => t)
        .FirstOrDefault();

    if (crossedThreshold > 0 && state.CanNotify(now, _settings.Cooldown))
    {
        return NotificationDecision.Notify(snapshot.Provider, crossedThreshold, percent);
    }
    return NotificationDecision.Skip();
}
```

---

### [ ] Task 5 — Реализовать системные уведомления в Tauri (Windows/Linux)
**Цель:** показывать нотификации из UI по решению backend.

**Подзадачи:**
1. Добавить в ответ `/api/status` массив `notifications: NotificationDecision[]`.
2. Подключить плагин `tauri-plugin-notification` (Tauri v2).
3. В Tauri/Vue при получении `shouldNotify=true` вызывать системное уведомление.
4. Учесть:
   - разные уровни severity (70% — warning, 90% — critical),
   - текст: provider, модель, процент, время до reset,
   - иконка приложения в уведомлении.
5. Протестировать на Windows и Linux (GNOME, KDE).

**Пример (Tauri v2, Rust — команда для вызова из JS):**
```rust
use tauri_plugin_notification::NotificationExt;

#[tauri::command]
fn show_usage_notification(app: tauri::AppHandle, title: String, body: String) -> Result<(), String> {
    app.notification()
        .builder()
        .title(&title)
        .body(&body)
        .show()
        .map_err(|e| e.to_string())
}
```

**Пример (Vue, вызов уведомления):**
```ts
import { invoke } from '@tauri-apps/api/core';

async function showNotification(decision: NotificationDecision) {
  const title = decision.threshold >= 90 ? '⚠️ Критический лимит' : '⚡ Предупреждение';
  const body = `${decision.provider}: ${decision.percent}% лимита. Reset через ${decision.resetIn}`;
  await invoke('show_usage_notification', { title, body });
}
```

---

### [ ] Task 6 — Реализовать rich tooltip в tray
**Цель:** tooltip должен включать used/limit, %, reset timers, статус обновления в **едином формате** для всех провайдеров.

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
1. Утвердить единый шаблон строки tooltip и сформировать её на основе snapshot.
2. Учесть ограничения по ОС:
   - **Windows**: многострочный tooltip до ~127 символов,
   - **Linux**: зависит от DE, некоторые поддерживают только однострочный.
3. Реализовать два формата:
   - **Full** (многострочный): provider, used/limit, %, reset timers,
   - **Compact** (однострочный): `Provider: XX% | reset 2h 15m` — fallback.
4. Определять формат по ОС/DE или по конфигу.
5. Обновлять tooltip при каждом refresh.

**Пример (TS, Tauri v2):**
```ts
import { TrayIcon } from '@tauri-apps/api/tray';

function formatTooltipFull(snapshots: UsageSnapshot[]): string {
  return snapshots.map(s =>
    `${s.provider}: ${s.used}/${s.limit} (${s.percent}%)\n` +
    `  5h: ${s.countdown5h} | Week: ${s.countdownWeek}`
  ).join('\n');
}

function formatTooltipCompact(snapshots: UsageSnapshot[]): string {
  return snapshots.map(s =>
    `${s.provider}: ${s.percent}% | ${s.countdown5h}`
  ).join(' | ');
}

const tooltip = isLinuxGnome ? formatTooltipCompact(data) : formatTooltipFull(data);
await tray.setTooltip(tooltip);
```

---

### [ ] Task 7 — Добавить countdown в popup UI
**Цель:** показывать оставшееся время до reset 5h/weekly в таблице моделей.

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
1. В UI добавить форматирование `countdown`:
   - `< 1h`: `mm:ss`,
   - `1h–24h`: `Xh Ym`,
   - `> 24h`: `Xd Yh`.
2. Автообновление countdown каждые 1s без запросов к backend (локальный таймер).
3. Использовать `requestAnimationFrame` для battery-friendly обновления (вместо `setInterval`).
4. Останавливать таймер при скрытии popup (auto-close on blur), возобновлять при открытии.

**Пример (Vue, composable useCountdown):**
```ts
export function useCountdown(resetAtMs: Ref<number>) {
  const now = ref(Date.now());
  let rafId: number | undefined;
  let lastUpdate = 0;

  function tick(timestamp: number) {
    // Обновляем раз в секунду, но через rAF (battery-friendly)
    if (timestamp - lastUpdate >= 1000) {
      now.value = Date.now();
      lastUpdate = timestamp;
    }
    rafId = requestAnimationFrame(tick);
  }

  onMounted(() => {
    rafId = requestAnimationFrame(tick);
  });

  onUnmounted(() => {
    if (rafId) cancelAnimationFrame(rafId);
  });

  const countdown = computed(() => formatCountdown(resetAtMs.value - now.value));
  return { countdown };
}

function formatCountdown(ms: number): string {
  if (ms <= 0) return '0:00';
  const hours = Math.floor(ms / 3600000);
  const minutes = Math.floor((ms % 3600000) / 60000);
  const seconds = Math.floor((ms % 60000) / 1000);

  if (hours >= 24) return `${Math.floor(hours / 24)}d ${hours % 24}h`;
  if (hours >= 1) return `${hours}h ${minutes}m`;
  return `${minutes}:${seconds.toString().padStart(2, '0')}`;
}
```

---

### [ ] Task 8 — UI-обработка refresh + отображение cooldown
**Цель:** корректно отображать состояние debounce из backend (backend — единственный источник истины).

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
1. При нажатии "Refresh" отправить запрос в backend.
2. Обработать ответ `429` с `retryAfterSeconds`:
   - заблокировать кнопку на указанное время,
   - показать countdown `Refresh (7s)`.
3. При успешном `200` — обновить данные и разблокировать кнопку.
4. Показывать loading-состояние во время запроса.

**Пример (Vue, composable useRefresh):**
```ts
const isRefreshing = ref(false);
const cooldownSeconds = ref(0);
let cooldownTimer: number | undefined;

async function refresh() {
  if (cooldownSeconds.value > 0 || isRefreshing.value) return;

  isRefreshing.value = true;
  try {
    const response = await api.refresh();
    if (response.status === 429) {
      startCooldown(response.data.retryAfterSeconds);
    } else {
      updateData(response.data.snapshot);
    }
  } finally {
    isRefreshing.value = false;
  }
}

function startCooldown(seconds: number) {
  cooldownSeconds.value = seconds;
  cooldownTimer = window.setInterval(() => {
    cooldownSeconds.value--;
    if (cooldownSeconds.value <= 0) {
      clearInterval(cooldownTimer);
    }
  }, 1000);
}

const buttonText = computed(() =>
  cooldownSeconds.value > 0 ? `Refresh (${cooldownSeconds.value}s)` : 'Refresh'
);
```

---

### [ ] Task 9 — Реализовать индикацию состояния в иконке tray
**Цель:** визуально показать warning/critical состояние через цвет или badge иконки.

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
1. Подготовить набор иконок:
   - **Normal** (серый/стандартный): usage < 70%,
   - **Warning** (жёлтый): usage 70–89%,
   - **Critical** (красный): usage ≥ 90%.
2. В Tauri при каждом обновлении данных определять максимальный уровень среди всех провайдеров.
3. Менять иконку через `tray.setIcon()`.
4. Учесть тему ОС (light/dark) — иконки должны быть контрастными.

**Пример (TS, Tauri v2):**
```ts
import { TrayIcon } from '@tauri-apps/api/tray';

type TrayState = 'normal' | 'warning' | 'critical';

function getTrayState(snapshots: UsageSnapshot[]): TrayState {
  const maxPercent = Math.max(...snapshots.map(s => s.percent ?? 0));
  if (maxPercent >= 90) return 'critical';
  if (maxPercent >= 70) return 'warning';
  return 'normal';
}

const iconPaths: Record<TrayState, string> = {
  normal: 'icons/tray-normal.png',
  warning: 'icons/tray-warning.png',
  critical: 'icons/tray-critical.png',
};

async function updateTrayIcon(tray: TrayIcon, state: TrayState) {
  await tray.setIcon(iconPaths[state]);
}
```

**Пример иконок (описание для дизайнера):**
- 32x32 PNG с прозрачным фоном
- Normal: монохромный индикатор (серый)
- Warning: жёлтый/оранжевый акцент
- Critical: красный акцент или восклицательный знак

---

### [ ] Task 10 — Обновить локальные тесты и сценарии проверки
**Цель:** минимально проверить корректность расчётов и поведения.

**Подзадачи:**
1. Unit-тесты (NUnit) для:
   - `GetCountdown`: reset in past → 0, reset in future → delta,
   - `CalcPercent`: limit=0 → Unknown, limit=null → Unknown, normal case,
   - `CheckThreshold`: пересечение порога, cooldown, сброс после reset.
2. Интеграционный smoke-тест (manual checklist):
   - [ ] Уведомление при пересечении 70%,
   - [ ] Уведомление при пересечении 90%,
   - [ ] Cooldown между уведомлениями работает (5 мин),
   - [ ] Tooltip обновляется после refresh,
   - [ ] Иконка tray меняет цвет,
   - [ ] Refresh debounce работает (429 + countdown в UI).

**Пример (C#, NUnit):**
```csharp
[Test]
public void CalcPercent_WhenLimitIsZero_ReturnsUnknownStatus()
{
    var (percent, status) = UsageWindowCalculator.CalcPercent(100, 0);

    Assert.That(percent, Is.Null);
    Assert.That(status, Is.EqualTo(UsageStatus.Unknown));
}

[Test]
public void CalcPercent_WhenNormalCase_ReturnsCorrectPercent()
{
    var (percent, status) = UsageWindowCalculator.CalcPercent(75, 100);

    Assert.That(percent, Is.EqualTo(75.0m));
    Assert.That(status, Is.EqualTo(UsageStatus.Ok));
}
```

---

### [ ] Task 11 — Документировать поведение уведомлений и debounce
**Цель:** прозрачные ожидания и минимальные инструкции для пользователей и разработчиков.

**Подзадачи:**
1. Добавить секцию в README:
   - default thresholds и cooldown,
   - как изменить настройки (конфиг-файл),
   - поведение debounce.
2. Описать поведение при отключённых нотификациях в ОС.
3. Задокументировать API контракт для разработчиков (`/api/status` response schema).

**Пример (README секция):**
```markdown
## Уведомления и лимиты

### Пороговые уведомления
- **Дефолтные пороги**: 70% и 90%
- **Cooldown**: 5 минут между уведомлениями одного уровня
- Уведомления срабатывают независимо для каждого провайдера

### Индикация в иконке tray
| Состояние | Цвет иконки | Условие |
|-----------|-------------|---------|
| Normal    | Серый       | < 70%   |
| Warning   | Жёлтый      | 70–89%  |
| Critical  | Красный     | ≥ 90%   |

### Refresh и debounce
Ручное обновление данных ограничено интервалом 10 секунд для защиты
от чрезмерной нагрузки на CLI-провайдеры. При частых запросах кнопка
показывает обратный отсчёт.

### Настройка (config.json)
\`\`\`json
{
  "notifications": {
    "thresholds": [70, 90],
    "cooldownMinutes": 5
  },
  "refresh": {
    "debounceSeconds": 10
  }
}
\`\`\`
```

---

### [ ] Task 12 — История для popup: storage + `/api/history` (минимум)

**Цель:** обеспечить источники данных для bar chart в popup без полноценного rollup (Phase 4).

**Подзадачи:**
1. Добавить append-only таблицу `usage_snapshot_history` (хранит все успешные снапшоты).
2. При каждом успешном refresh сохранять запись в `usage_snapshot_history` **в дополнение** к `usage_snapshot`.
3. Реализовать минимальный endpoint `GET /api/history?period=day|week|month`:
   - агрегировать данные **на лету** из `usage_snapshot_history`,
   - возвращать последние 24h/7d/30d,
   - при отсутствии данных возвращать пустые серии.
4. Ограничить период (например, максимум 30 дней) для защиты от тяжёлых запросов.

> **⚠️ Стабильный контракт API:** формат ответа `/api/history` должен быть совместим с Фазой 4 (rollup). В Фазе 4 меняется только источник данных (с on-the-fly агрегации на `usage_rollup`), но **DTO и структура ответа остаются прежними**. Это позволит UI работать без изменений при переходе между фазами.

**Формат ответа (стабильный контракт):**
```typescript
interface HistoryResponse {
  period: 'day' | 'week' | 'month';
  hasData: boolean;
  series: HistorySeriesDto[];
}

interface HistorySeriesDto {
  provider: string;
  model: string | null;
  points: HistoryPointDto[];
}

interface HistoryPointDto {
  bucketStart: string;  // ISO 8601 UTC
  units: number;        // tokens
}
```

**Пример (SQL, история):**
```sql
CREATE TABLE IF NOT EXISTS usage_snapshot_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  session_used_pct REAL,
  session_used_tokens INTEGER,
  session_limit_tokens INTEGER,
  session_reset_at TEXT,
  weekly_used_pct REAL,
  weekly_used_tokens INTEGER,
  weekly_limit_tokens INTEGER,
  weekly_reset_at TEXT,
  updated_at TEXT NOT NULL
);
CREATE INDEX IF NOT EXISTS idx_usage_snapshot_history_time
  ON usage_snapshot_history(updated_at);
```

---

### [ ] Task 13 — Реализовать Cost Section в popup

**Цель:** показать стоимость использования за сегодня и 30 дней (токены и $).

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
1. Добавить в `UsageSnapshotDto`:
   - `TodayTokens`, `TodayCost` (nullable)
   - `Last30DaysTokens`, `Last30DaysCost` (nullable)
2. Парсить данные о стоимости из CLI (если доступно).
3. UI компонент `CostSection.vue`:
   - "Today: $X.XX · XK tokens"
   - "Last 30 days: $X.XX · XM tokens"
4. Форматирование: K/M для токенов, 2 decimal places для $.
5. Collapsible секция (раскрытие по клику на chevron).
6. **Fallback при недоступности cost:**
   - Если CLI не возвращает стоимость — показывать только токены: "Today: XK tokens"
   - Если токены тоже недоступны — скрывать секцию полностью или показывать "No data"
   - **Не вводить ценовые таблицы** в MVP (избегаем hard-coded курсов, которые быстро устаревают)

**Примечание:** ценовые данные зависят от провайдера и могут отсутствовать. UI должен gracefully обрабатывать `null` для cost-полей.

**Пример (Vue):**
```vue
<template>
  <div class="cost-section" @click="expanded = !expanded">
    <div class="cost-header">
      <span>Cost</span>
      <ChevronIcon :expanded="expanded" />
    </div>
    <div v-if="expanded" class="cost-details">
      <div>Today: ${{ formatCost(todayCost) }} · {{ formatTokens(todayTokens) }}</div>
      <div>Last 30 days: ${{ formatCost(last30DaysCost) }} · {{ formatTokens(last30DaysTokens) }}</div>
    </div>
  </div>
</template>
```

---

### [ ] Task 14 — Реализовать Bar Chart в popup

**Цель:** показать график использования за день/неделю/месяц прямо в popup.

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
1. Выбрать chart-библиотеку (Chart.js или ECharts) — предпочтительно лёгкую.
2. UI компонент `UsageChart.vue`:
   - Переключатель периода: Day / Week / Month (segmented control)
   - Bar chart с столбиками по дням/часам
   - Collapsible секция (сворачивается по клику)
3. Интеграция с `/api/history` API endpoint.
4. Форматирование осей:
   - X: даты/часы (locale-aware)
   - Y: токены
5. Hover tooltip: дата + точное значение.
6. Цвет столбиков: `--accent-secondary` (бирюзовый/оранжевый из референсов).
7. Footer: "Total (30d): $X.XX" или количество токенов.

**Пример (Vue + Chart.js):**
```vue
<template>
  <div class="chart-section">
    <div class="chart-header" @click="expanded = !expanded">
      <span>Usage history ({{ period }})</span>
      <ChevronIcon :expanded="expanded" />
    </div>
    <div v-if="expanded" class="chart-content">
      <div class="period-switcher">
        <button
          v-for="p in ['day', 'week', 'month']"
          :key="p"
          :class="{ active: period === p }"
          @click="period = p"
        >
          {{ p }}
        </button>
      </div>
      <canvas ref="chartCanvas"></canvas>
      <div class="chart-footer">
        Total ({{ period }}): {{ formatTokens(total) }}
      </div>
    </div>
  </div>
</template>
```

**Пример (Chart.js config):**
```ts
const chartConfig = {
  type: 'bar',
  data: {
    labels: buckets.map(b => formatDate(b.start)),
    datasets: [{
      label: 'Tokens',
      data: buckets.map(b => b.units),
      backgroundColor: 'rgba(6, 182, 212, 0.8)', // cyan-500
      borderRadius: 4,
    }]
  },
  options: {
    responsive: true,
    plugins: {
      tooltip: {
        callbacks: {
          label: (ctx) => `${formatTokens(ctx.raw)} tokens`
        }
      }
    }
  }
};
```

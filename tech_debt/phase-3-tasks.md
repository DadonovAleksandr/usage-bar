# Фаза 3. MVP: уведомления, tooltip, countdown и дебаунс

**Цель:** довести UX MVP до требований: rich tooltip, countdown, пороговые уведомления и защита от спама.

**Результат:** уведомления на порогах с cooldown; tooltip с used/limit, % и таймерами; ручной refresh с debouncing.

**Риски/зависимости:** различия нотификаций по ОС; корректность расчёта таймеров; UX-поведение popup (auto-close on blur).

---

## Список задач

Ниже — детальный план работ по Фазе 3 с задачами, подзадачами и примерами кода. Формулировки ориентированы на стек: **.NET sidecar + Tauri v2 + Vue UI**.

---

### 1) Определить модель порогов, cooldown и debounce (backend + shared contract)
**Цель:** формализовать правила уведомлений/обновлений, чтобы UI и backend опирались на одно и то же поведение.

**Подзадачи:**
1. Описать конфигурацию:
   - thresholds (например 70/90 или настраиваемые),
   - cooldown (например 5 минут),
   - debounce для refresh (например 10 секунд).
2. Завести единый DTO/contract для:
   - текущих значений usage/лимитов,
   - процента,
   - таймера ресета 5h/weekly,
   - статуса обновления (ok/error/lastUpdated/nextUpdateAt),
   - состояния уведомлений (lastNotifiedAt, lastNotifiedPercent).
3. Зафиксировать контракт API, который отдаёт значения для tooltip/UI.

**Пример (C#, DTO):**
```csharp
public sealed record UsageSnapshotDto(
    string Provider,
    string Model,
    decimal UsedTokens,
    decimal LimitTokens,
    decimal PercentUsed,
    DateTimeOffset Window5hResetAt,
    DateTimeOffset WeeklyResetAt,
    DateTimeOffset LastUpdatedAt,
    DateTimeOffset? NextUpdateAt,
    string Status // ok|error
);

public sealed record NotificationStateDto(
    decimal[] Thresholds,
    TimeSpan Cooldown,
    DateTimeOffset? LastNotifiedAt,
    decimal? LastNotifiedPercent
);
```

---

### 2) Реализовать вычисление countdown и процентов в sidecar
**Цель:** гарантировать правильные таймеры и % usage для 5h/weekly.

**Подзадачи:**
1. Вынести вычисления в отдельный сервис (например `UsageWindowCalculator`).
2. Обработать edge-cases:
   - `resetAt` в прошлом (пересчёт окна),
   - `limit = 0` (избегать деления на ноль),
   - округление процентов (для UI и уведомлений).
3. Покрыть unit-тестами (минимум: 5h/week, 0 limit, reset edge-case).

**Пример (C#, расчёт таймера):**
```csharp
public static TimeSpan GetCountdown(DateTimeOffset resetAt, DateTimeOffset now)
{
    var delta = resetAt - now;
    return delta < TimeSpan.Zero ? TimeSpan.Zero : delta;
}

public static decimal CalcPercent(decimal used, decimal limit)
{
    if (limit <= 0) return 0m;
    return Math.Min(100m, Math.Round(used / limit * 100m, 1));
}
```

---

### 3) Реализовать дебаунс refresh в backend
**Цель:** защитить провайдеры от частых запросов/парсинга.

**Подзадачи:**
1. В `RefreshService` добавить проверку `LastRefreshAt` + `MinRefreshInterval`.
2. При слишком частом вызове:
   - возвращать `429` или `202` с “cooldown”,
   - отдавать текущий snapshot.
3. Логировать “debounced refresh” как `Info`, чтобы понимать частоту.

**Пример (C#, debounce):**
```csharp
if (DateTimeOffset.UtcNow - _state.LastRefreshAt < _settings.MinRefreshInterval)
{
    return Results.StatusCode(202); // accepted, but no refresh
}

await _refresher.RefreshAsync();
_state.LastRefreshAt = DateTimeOffset.UtcNow;
```

---

### 4) Реализовать пороговые уведомления в backend
**Цель:** единая логика нотификаций с cooldown.

**Подзадачи:**
1. Рассчитать, пересёк ли usage следующий порог.
2. Проверить `cooldown` между уведомлениями.
3. Возвращать в UI структуру “shouldNotify + reason”.
4. Хранить состояние нотификаций в SQLite или JSON (минимум: in-memory + persisted snapshot).

**Пример (C#, проверка порога):**
```csharp
var percent = snapshot.PercentUsed;
var nextThreshold = _settings.Thresholds.FirstOrDefault(t => percent >= t && t > _state.LastNotifiedPercent);

if (nextThreshold > 0 && _state.CanNotify(now, _settings.Cooldown))
{
    return NotificationDecision.Notify(nextThreshold);
}
return NotificationDecision.Skip();
```

---

### 5) Реализовать системные уведомления в Tauri (Windows/Linux)
**Цель:** показывать нотификации из UI при решении backend (или при прямом вычислении в UI, если принято).

**Подзадачи:**
1. Добавить endpoint `GET /notifications/decision` или расширить `/status`.
2. В Tauri вызывать API, получать решение и показывать `tauri::notification`.
3. Учесть:
   - разные уровни severity,
   - текст: provider, модель, процент, время до reset.
4. Протестировать на Windows/Linux.

**Пример (Tauri, Rust):**
```rust
use tauri::api::notification::Notification;

Notification::new("UsageBar")
  .title("Usage предупреждение")
  .body("Claude Code: 90% недельного лимита. Reset через 3h 12m")
  .show()?;
```

---

### 6) Реализовать rich tooltip в tray
**Цель:** tooltip должен включать used/limit, %, reset timers, статус обновления.

**Подзадачи:**
1. Сформировать строку tooltip на основе snapshot.
2. Ограничить длину и формат (учесть разные ОС).
3. Обновлять tooltip при каждом refresh.

**Пример (TS, Tauri):**
```ts
const tooltip = [
  `Claude Code: ${used}/${limit} (${percent}%)`,
  `5h reset in: ${countdown5h}`,
  `Week reset in: ${countdownWeek}`,
  `Last update: ${lastUpdated}`,
].join("\n");

await tray.setTooltip(tooltip);
```

---

### 7) Добавить countdown в popup UI
**Цель:** показывать оставшееся время до reset 5h/weekly в таблице моделей.

**Подзадачи:**
1. В UI добавить форматирование `countdown` (hh:mm:ss / d hh:mm).
2. Автообновление countdown каждые 1s без запросов к backend (локальный таймер).
3. Убедиться, что auto-close on blur не ломает таймер (останавливать таймер при закрытии).

**Пример (Vue, composable):**
```ts
const now = ref(Date.now());
let timer: number | undefined;

onMounted(() => {
  timer = window.setInterval(() => (now.value = Date.now()), 1000);
});
onUnmounted(() => timer && clearInterval(timer));

const countdown = computed(() => formatCountdown(resetAtMs - now.value));
```

---

### 8) UI-обработка refresh + debounce
**Цель:** предотвратить спам ручных запросов в UI.

**Подзадачи:**
1. Заблокировать кнопку “Refresh” на время debounce.
2. Показать состояние “cooldown” (например, `try again in 7s`).
3. Использовать ответ backend (202/429) как источник истины.

**Пример (TS):**
```ts
if (refreshLocked.value) return;
refreshLocked.value = true;
await api.refresh();
setTimeout(() => (refreshLocked.value = false), 10_000);
```

---

### 9) Обновить локальные тесты и сценарии проверки
**Цель:** минимально проверить корректность расчётов и поведения.

**Подзадачи:**
1. Unit-тесты для:
   - countdown (reset in past/future),
   - % вычисление,
   - threshold + cooldown.
2. Интеграционный smoke-тест (manual checklist):
   - уведомление при пересечении 70/90,
   - tooltip обновился,
   - refresh debounce работает.

**Пример (C#, xUnit):**
```csharp
[Fact]
public void CalcPercent_LimitZero_ReturnsZero()
{
    var p = UsageWindowCalculator.CalcPercent(100, 0);
    Assert.Equal(0m, p);
}
```

---

### 10) Документировать поведение уведомлений и debounce
**Цель:** прозрачные ожидания и минимальные инструкции.

**Подзадачи:**
1. Описать default thresholds и cooldown.
2. Указать поведение при отключённых нотификациях.
3. Зафиксировать, что refresh в UI может быть отклонён (debounce).

**Пример (README/Docs, текст):**
```
Notifications: default thresholds 70%/90%, cooldown 5 min.
Refresh: UI requests are debounced (10s) to protect providers/log parsing.
```


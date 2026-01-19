# Фаза 4. История и графики (day/week/month)

**Цель:** добавить хранение истории и визуализацию по периодам в UI.

**Результат:** график line chart с переключателем суток/недели/месяца; история агрегируется и отдаётся API.

**Риски/зависимости:** корректность агрегации по временным зонам; производительность при росте истории.

📐 **UI Референс:** [UI/UX Спецификация](../docs/UI-SPECIFICATION.md) — см. секцию "History/Dashboard Window" (структура, графики, фильтры, экспорт).

✅ **UI Implementation:** [ui-implementation-tasks.md](ui-implementation-tasks.md) — Компонент 7 (History/Dashboard)

---

## Предусловия (из Фаз 1-3)

Перед началом Фазы 4 должны быть готовы:
- [ ] Таблицы `usage_event` и `usage_snapshots` в SQLite
- [ ] Инкрементальный импорт событий из логов (Claude/Codex)
- [ ] Базовый HTTP API `/status` и контракт `UsageSnapshotDto`
- [ ] UI popup работает и умеет показывать данные из sidecar

---

## Список задач

Ниже — детальный план работ по Фазе 4 с задачами, подзадачами и примерами кода. Формулировки ориентированы на стек: **.NET sidecar + Tauri v2 + Vue UI**.

---

### [ ] Task 1 — Зафиксировать семантику истории (period, buckets, timezone)

**Описание:** определить, что именно означает `day/week/month` и как формируются временные корзины (buckets). Это влияет на корректность графиков и API.

**Подзадачи:**
- [ ] Subtask 1.1: Зафиксировать тип окна: **rolling** (последние 24h/7d/30d)
- [ ] Subtask 1.2: Зафиксировать размер bucket:
  - day → 1 час (24 точки)
  - week → 1 день (7 точек)
  - month → 1 день (30–31 точка)
- [ ] Subtask 1.3: Определить, в каком часовом поясе строятся buckets (по умолчанию — локальный timezone пользователя)
- [ ] Subtask 1.4: Правила заполнения пропусков (missing buckets → `0`)
- [ ] Subtask 1.5: Обработка DST-переходов (летнее/зимнее время) — bucket-границы не должны "прыгать" при смене offset

**Пример (C#, генерация сетки buckets):**
```csharp
public static IReadOnlyList<DateTimeOffset> BuildBuckets(
    DateTimeOffset start, DateTimeOffset end, TimeSpan step)
{
    var buckets = new List<DateTimeOffset>();
    for (var t = start; t <= end; t = t.Add(step))
        buckets.Add(t);
    return buckets;
}
```

---

### [ ] Task 2 — Добавить схему хранения агрегатов истории (SQLite)

**Описание:** завести отдельную таблицу rollup-агрегатов, чтобы не пересчитывать историю целиком на каждый запрос UI.

**Подзадачи:**
- [ ] Subtask 2.1: Добавить таблицу `usage_rollup` с уникальным ключом `(provider, model, period, bucket_start_utc)`
- [ ] Subtask 2.2: Индексы для диапазонных запросов (по `bucket_start_utc` и `provider/model`)
- [ ] Subtask 2.3: Подготовить миграцию/инициализацию БД на старте sidecar
- [ ] Subtask 2.4: Определить retention policy (например хранить rollup 90 дней)
- [ ] Subtask 2.5: Реализовать cleanup job для удаления устаревших rollup-записей (по retention policy)

**Пример (SQL):**
```sql
CREATE TABLE IF NOT EXISTS usage_rollup (
  id INTEGER PRIMARY KEY,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  period TEXT NOT NULL,              -- day|week|month
  bucket_start_utc TEXT NOT NULL,    -- ISO 8601 UTC
  units INTEGER NOT NULL,
  UNIQUE(provider, model, period, bucket_start_utc)
);

CREATE INDEX IF NOT EXISTS idx_usage_rollup_lookup
  ON usage_rollup(provider, model, period, bucket_start_utc);
```

---

### [ ] Task 3 — Реализовать сервис агрегации истории (HistoryAggregationService)

**Описание:** сервис строит buckets и агрегирует `usage_event` в `usage_rollup` (инкрементально), учитывая timezone и выбранный период.

**Подзадачи:**
- [ ] Subtask 3.1: Рассчитать границы периода (rolling vs calendar)
- [ ] Subtask 3.2: Преобразовать `usage_event.ts` (UTC) к local time для bucket-границ
- [ ] Subtask 3.3: Суммировать units по provider/model/bucket
- [ ] Subtask 3.4: Upsert результата в `usage_rollup` (идемпотентно — REPLACE, не +=)
- [ ] Subtask 3.5: Хранить watermark (last_processed_event_id) для инкрементального пересчёта без дублирования

**Пример (C#, расчёт bucket-start + upsert):**
```csharp
DateTimeOffset GetBucketStart(DateTimeOffset tsLocal, Period period)
{
    return period switch
    {
        Period.Day => new DateTimeOffset(tsLocal.Year, tsLocal.Month, tsLocal.Day, tsLocal.Hour, 0, 0, tsLocal.Offset),
        Period.Week or Period.Month => new DateTimeOffset(tsLocal.Year, tsLocal.Month, tsLocal.Day, 0, 0, 0, tsLocal.Offset),
        _ => tsLocal
    };
}

// Идемпотентный upsert: полная замена значения (не +=, чтобы избежать двойного подсчёта)
const string upsert = @"
INSERT INTO usage_rollup(provider, model, period, bucket_start_utc, units)
VALUES (@provider, @model, @period, @bucketStartUtc, @units)
ON CONFLICT(provider, model, period, bucket_start_utc)
DO UPDATE SET units = excluded.units;";
```

---

### [ ] Task 4 — Добавить API контракт и endpoint `/history`

**Описание:** API должен отдавать агрегированную историю для UI с фильтрами по provider/model.

**Подзадачи:**
- [ ] Subtask 4.1: Описать DTO для истории (bucket timestamp + units)
- [ ] Subtask 4.2: Endpoint `GET /history?period=day|week|month` возвращает **серии по provider** (фильтры provider/model — опционально)
- [ ] Subtask 4.3: Нормализовать сортировку buckets (ascending)
- [ ] Subtask 4.4: Поддержать `--json` режим в CLI (если будет использоваться `usagebar history`)
- [ ] Subtask 4.5: Определить формат ответа при отсутствии данных (пустой массив серий `[]` + флаг `hasData: false`)

**Пример (C#, DTO + endpoint):**
```csharp
public sealed record HistoryPointDto(DateTimeOffset BucketStart, int Units);
public sealed record HistorySeriesDto(string Provider, string? Model, IReadOnlyList<HistoryPointDto> Points);

app.MapGet("/history", async (HistoryQuery query, IHistoryService svc) =>
{
    var series = await svc.GetHistoryAsync(query);
    return Results.Ok(series);
});
```

---

### [ ] Task 5 — Интегрировать rollup-обновление в pipeline обновления

**Описание:** после каждого `RefreshAsync()` новые события должны попадать в rollup, чтобы UI получал свежие графики без полного пересчёта.

**Подзадачи:**
- [ ] Subtask 5.1: После импорта `usage_event` вызвать `HistoryAggregationService` только для новых диапазонов
- [ ] Subtask 5.2: Использовать watermark (last_processed_event_id) для определения новых событий вместо временного окна
- [ ] Subtask 5.3: Добавить фоновый job для периодического reindex/rebuild (если необходимо)
- [ ] Subtask 5.4: Fallback: при отсутствии watermark — полный пересчёт за retention period

**Пример (C#, вызов в RefreshService):**
```csharp
var importResult = await _eventImporter.ImportAsync(ct);

// Инкрементальный пересчёт только для новых событий (по watermark)
if (importResult.NewEventsCount > 0)
{
    await _historyAggregator.RebuildIncrementalAsync(
        fromEventId: importResult.LastProcessedEventId,
        ct);
}
```

---

### [ ] Task 6 — UI: стор и загрузка истории

**Описание:** в UI нужен store (Pinia) для загрузки и кеширования истории по выбранному периоду.

**Подзадачи:**
- [ ] Subtask 6.1: Создать `useHistoryStore` с состояниями `loading/error/data`
- [ ] Subtask 6.2: Реализовать `fetchHistory(period)` (получает серии по provider)
- [ ] Subtask 6.3: Дедупликация запросов при переключении периодов

**Пример (TypeScript, Pinia store):**
```ts
export const useHistoryStore = defineStore('history', {
  state: () => ({
    period: 'day' as 'day' | 'week' | 'month',
    loading: false,
    error: null as string | null,
    series: [] as HistorySeriesDto[],
  }),
  actions: {
    async fetchHistory(period: 'day'|'week'|'month') {
      this.loading = true;
      try {
        const res = await api.get(`/history?period=${period}`);
        this.series = res.data;
        this.period = period;
      } catch (e: any) {
        this.error = e.message ?? 'history fetch failed';
      } finally {
        this.loading = false;
      }
    }
  }
});
```

---

### [ ] Task 7 — UI: график и переключатель периодов

**Описание:** добавить line chart с переключением day/week/month и отдельными линиями по provider (без обязательных фильтров).

**Подзадачи:**
- [ ] Subtask 7.1: Выбрать chart-библиотеку (например, ECharts или Chart.js) и оформить единый компонент `UsageHistoryChart.vue`
- [ ] Subtask 7.2: Подготовить адаптер данных из `HistorySeriesDto` в формат chart-библиотеки (multi-series по provider)
- [ ] Subtask 7.3: Сформировать оси/labels с учётом locale пользователя
- [ ] Subtask 7.4: Отрисовать пустые точки (`0`) для missing buckets
- [ ] Subtask 7.5: Реализовать tooltip при наведении на точки (timestamp + значение + provider)
- [ ] Subtask 7.6: Реализовать empty state — сообщение "Нет данных за период" при отсутствии истории

**Пример (Vue + ECharts, подготовка данных):**
```ts
const xAxis = points.map(p => dayjs(p.bucketStart).format('HH:mm'));
const series = seriesDtos.map(s => ({
  name: s.provider,
  type: 'line',
  data: s.points.map(p => p.units),
  smooth: true,
}));

const option = {
  xAxis: { type: 'category', data: xAxis },
  yAxis: { type: 'value' },
  series
};
```

---

### [ ] Task 8 — Тесты и валидация агрегации

**Описание:** покрыть основную логику агрегации и timezone-границ, чтобы исключить баги на границах дат.

**Подзадачи:**
- [ ] Subtask 8.1: Unit-тесты для bucket-логики (day/week/month)
- [ ] Subtask 8.2: Тесты для timezone-границ (переход между днями)
- [ ] Subtask 8.3: Интеграционный тест для `/history` (на фиксированном наборе `usage_event`)

**Пример (xUnit, bucket test):**
```csharp
[Fact]
public void DayBucket_IsRoundedToHour()
{
    var ts = new DateTimeOffset(2026, 1, 17, 13, 42, 10, TimeSpan.Zero);
    var bucket = GetBucketStart(ts, Period.Day);
    bucket.Should().Be(new DateTimeOffset(2026, 1, 17, 13, 0, 0, TimeSpan.Zero));
}
```

---

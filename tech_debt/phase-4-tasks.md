# Фаза 4. Dashboard Window — расширенная аналитика

**Цель:** создать отдельное Dashboard окно с детальной аналитикой, расширенными графиками и экспортом данных (popup уже содержит базовый bar chart из MVP UX, Фаза 3).

**Результат:**
- Отдельное Dashboard window (открывается из tray-меню или по хоткею)
- Детальные line charts с zoom/pan и toggle по сериям
- Фильтры по provider/model
- Data table с историей событий
- Экспорт данных (CSV/JSON)

> **Примечание:** базовый bar chart уже реализован в popup (Фаза 3, MVP UX). Эта фаза расширяет аналитику в отдельном окне.

**Риски/зависимости:** корректность агрегации по временным зонам; производительность при росте истории.

📐 **UI Референс:** [UI/UX Спецификация](../docs/UI-SPECIFICATION.md) — см. секцию "History/Dashboard Window" (структура, графики, фильтры, экспорт).

✅ **UI Implementation:** [ui-implementation-tasks.md](ui-implementation-tasks.md) — Компонент 7 (History/Dashboard)

---

## Предусловия (из Фаз 1-3)

Перед началом Фазы 4 должны быть готовы:
- [ ] Таблица `usage_snapshot` в SQLite (хранит периодические снимки usage)
- [ ] PollingService сохраняет снапшоты при каждом обновлении
- [ ] Базовый HTTP API `/status` и контракт `UsageSnapshotDto`
- [ ] UI popup работает и умеет показывать данные из sidecar

> **Архитектурное решение:** история строится на основе периодических снапшотов из polling (CLI-first подход), а не из JSONL событий. Каждый snapshot сохраняется с timestamp, что позволяет строить временные ряды.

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

> **Архитектурное решение:** таблица `usage_snapshot` (из Phase 2) хранит только ПОСЛЕДНИЙ снапшот (UPSERT по provider/model). Для истории используем агрегированную таблицу `usage_rollup`, которая заполняется при каждом polling. Альтернатива — добавить `usage_snapshot_history` для полных снапшотов, но для MVP достаточно rollup.

**Подзадачи:**
- [ ] Subtask 2.1: Добавить таблицу `usage_rollup` с уникальным ключом `(provider, model, period, bucket_start_utc)`
- [ ] Subtask 2.2: Индексы для диапазонных запросов (по `bucket_start_utc` и `provider/model`)
- [ ] Subtask 2.3: Подготовить миграцию/инициализацию БД на старте sidecar
- [ ] Subtask 2.4: Определить retention policy (например хранить rollup 90 дней)
- [ ] Subtask 2.5: Реализовать cleanup job для удаления устаревших rollup-записей (по retention policy)
- [ ] Subtask 2.6: Модифицировать PollingService (Phase 2) для записи в `usage_rollup` при каждом успешном обновлении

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

**Описание:** сервис строит buckets и агрегирует `usage_snapshot` в `usage_rollup` (инкрементально), учитывая timezone и выбранный период.

> **Архитектура:** история строится из периодических снапшотов, сохранённых PollingService. Каждый снапшот содержит `updated_at` timestamp. При агрегации берём последний (или максимальный) снапшот в каждом bucket.

**Подзадачи:**
- [ ] Subtask 3.1: Рассчитать границы периода (rolling vs calendar)
- [ ] Subtask 3.2: Преобразовать `usage_snapshot.updated_at` (UTC) к local time для bucket-границ
- [ ] Subtask 3.3: Агрегировать usage по provider/model/bucket (MAX или последний по времени)
- [ ] Subtask 3.4: Upsert результата в `usage_rollup` (идемпотентно — REPLACE, не +=)
- [ ] Subtask 3.5: Хранить watermark (last_processed_snapshot_id) для инкрементального пересчёта без дублирования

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

**Описание:** после каждого `RefreshAsync()` новые снапшоты должны попадать в rollup, чтобы UI получал свежие графики без полного пересчёта.

**Подзадачи:**
- [ ] Subtask 5.1: После сохранения `usage_snapshot` вызвать `HistoryAggregationService` для новых диапазонов
- [ ] Subtask 5.2: Использовать watermark (last_processed_snapshot_id) для определения новых снапшотов
- [ ] Subtask 5.3: Добавить фоновый job для периодического reindex/rebuild (если необходимо)
- [ ] Subtask 5.4: Fallback: при отсутствии watermark — полный пересчёт за retention period

**Пример (C#, вызов в RefreshService):**
```csharp
// Сохраняем снапшот после polling
var saveResult = await _snapshotRepo.SaveAsync(snapshot, ct);

// Инкрементальный пересчёт только для новых снапшотов (по watermark)
if (saveResult.IsNew)
{
    await _historyAggregator.RebuildIncrementalAsync(
        fromSnapshotId: saveResult.SnapshotId,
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

### [ ] Task 7 — UI: расширенный график для Dashboard Window

**Описание:** создать расширенную версию графика для Dashboard window с line chart (вместо bar chart в popup), zoom/pan функциональностью и интерактивной легендой.

> **Контекст:** базовый bar chart уже есть в popup (Фаза 3, MVP UX). Здесь реализуется расширенная версия для детального анализа в отдельном окне.

**Подзадачи:**
- [ ] Subtask 7.1: Выбрать chart-библиотеку с поддержкой zoom/pan (ECharts рекомендуется) и оформить компонент `DashboardHistoryChart.vue`
- [ ] Subtask 7.2: Реализовать **line chart** (multi-series по provider) — более подходит для детальной истории, чем bar chart
- [ ] Subtask 7.3: Добавить **zoom/pan** функциональность (dataZoom slider + mouse wheel zoom)
- [ ] Subtask 7.4: Реализовать **интерактивную легенду** с toggle для показа/скрытия серий
- [ ] Subtask 7.5: Подготовить адаптер данных из `HistorySeriesDto` в формат chart-библиотеки
- [ ] Subtask 7.6: Сформировать оси/labels с учётом locale пользователя
- [ ] Subtask 7.7: Отрисовать пустые точки (`0`) для missing buckets
- [ ] Subtask 7.8: Реализовать tooltip при наведении (timestamp + значение + provider)
- [ ] Subtask 7.9: Реализовать empty state — сообщение "Нет данных за период"
- [ ] Subtask 7.10: Добавить кнопку "Reset zoom" для возврата к исходному масштабу

**Пример (Vue + ECharts с zoom/pan и легендой):**
```ts
const xAxis = points.map(p => dayjs(p.bucketStart).format('MM-DD HH:mm'));
const series = seriesDtos.map(s => ({
  name: s.provider,
  type: 'line',
  data: s.points.map(p => p.units),
  smooth: true,
  showSymbol: false,  // скрыть точки при большом количестве данных
}));

const option = {
  tooltip: {
    trigger: 'axis',
    axisPointer: { type: 'cross' }
  },
  legend: {
    data: seriesDtos.map(s => s.provider),
    selected: {},  // позволяет toggle серий
  },
  dataZoom: [
    { type: 'slider', xAxisIndex: 0, start: 0, end: 100 },
    { type: 'inside', xAxisIndex: 0 }  // mouse wheel zoom
  ],
  xAxis: { type: 'category', data: xAxis },
  yAxis: { type: 'value' },
  series
};
```

---

### [ ] Task 8 — Dashboard Window: фильтры по provider/model

**Описание:** добавить панель фильтров в Dashboard window для выбора конкретных провайдеров и моделей.

**Подзадачи:**
- [ ] Subtask 8.1: Создать компонент `DashboardFilters.vue` с dropdown для provider и model
- [ ] Subtask 8.2: Получать список доступных providers/models из API (endpoint `/providers` или из `/history` metadata)
- [ ] Subtask 8.3: Реализовать multi-select (можно выбрать несколько providers)
- [ ] Subtask 8.4: Связать фильтры с запросом `/history?provider=X&model=Y`
- [ ] Subtask 8.5: Сохранять выбранные фильтры в localStorage для persistence

**Пример (Vue компонент фильтров):**
```vue
<template>
  <div class="dashboard-filters">
    <select v-model="selectedProviders" multiple>
      <option v-for="p in providers" :key="p" :value="p">{{ p }}</option>
    </select>
    <select v-model="selectedModel">
      <option value="">All models</option>
      <option v-for="m in models" :key="m" :value="m">{{ m }}</option>
    </select>
  </div>
</template>
```

---

### [ ] Task 9 — Dashboard Window: data table с историей

**Описание:** добавить табличное представление событий usage с сортировкой и пагинацией.

**Подзадачи:**
- [ ] Subtask 9.1: Создать endpoint `/events?page=1&limit=50&provider=X` для получения raw events
- [ ] Subtask 9.2: Создать DTO `UsageEventDto` с полями (timestamp, provider, model, units, eventType)
- [ ] Subtask 9.3: Создать компонент `DashboardDataTable.vue` с виртуализацией для больших списков
- [ ] Subtask 9.4: Реализовать сортировку по колонкам (timestamp, provider, units)
- [ ] Subtask 9.5: Реализовать пагинацию (infinite scroll или page numbers)
- [ ] Subtask 9.6: Интегрировать фильтры из Task 8

**Пример (API endpoint):**
```csharp
app.MapGet("/events", async (int page, int limit, string? provider, IEventRepository repo) =>
{
    var events = await repo.GetEventsAsync(page, limit, provider);
    return Results.Ok(new { events, hasMore = events.Count == limit });
});
```

---

### [ ] Task 10 — Dashboard Window: экспорт данных (CSV/JSON)

**Описание:** добавить возможность экспорта истории и событий в файлы CSV и JSON.

**Подзадачи:**
- [ ] Subtask 10.1: Добавить endpoint `/export?format=csv|json&period=month&provider=X`
- [ ] Subtask 10.2: Реализовать генерацию CSV с headers (timestamp, provider, model, units)
- [ ] Subtask 10.3: Реализовать генерацию JSON (массив объектов)
- [ ] Subtask 10.4: Добавить кнопки "Export CSV" и "Export JSON" в Dashboard UI
- [ ] Subtask 10.5: Использовать Tauri dialog API для выбора места сохранения файла
- [ ] Subtask 10.6: Показывать progress indicator при экспорте больших объёмов

**Пример (CSV генерация):**
```csharp
public string ToCsv(IEnumerable<UsageEventDto> events)
{
    var sb = new StringBuilder();
    sb.AppendLine("timestamp,provider,model,units");
    foreach (var e in events)
        sb.AppendLine($"{e.Timestamp:O},{e.Provider},{e.Model},{e.Units}");
    return sb.ToString();
}
```

---

### [ ] Task 11 — Dashboard Window: Tauri интеграция

**Описание:** создать отдельное окно Dashboard в Tauri с корректным lifecycle.

**Подзадачи:**
- [ ] Subtask 11.1: Настроить webview window в `tauri.conf.json` (dashboard window, resizable, с min size)
- [ ] Subtask 11.2: Добавить пункт "Open Dashboard" в tray контекстное меню
- [ ] Subtask 11.3: Реализовать открытие dashboard window из tray menu
- [ ] Subtask 11.4: Реализовать глобальный hotkey для открытия dashboard (опционально)
- [ ] Subtask 11.5: Корректно обрабатывать закрытие окна (hide vs close)
- [ ] Subtask 11.6: Создать Vue router с route `/dashboard`

**Пример (tauri.conf.json):**
```json
{
  "windows": [
    {
      "label": "dashboard",
      "title": "UsageBar Dashboard",
      "url": "/dashboard",
      "width": 900,
      "height": 600,
      "minWidth": 600,
      "minHeight": 400,
      "visible": false,
      "resizable": true
    }
  ]
}
```

---

### [ ] Task 12 — Тесты и валидация

**Описание:** покрыть логику агрегации, timezone-границ и Dashboard функциональность тестами.

**Подзадачи:**
- [ ] Subtask 12.1: Unit-тесты для bucket-логики (day/week/month)
- [ ] Subtask 12.2: Тесты для timezone-границ (переход между днями)
- [ ] Subtask 12.3: Интеграционный тест для `/history` (на фиксированном наборе `usage_event`)
- [ ] Subtask 12.4: Интеграционный тест для `/events` (пагинация, фильтры)
- [ ] Subtask 12.5: Тест для экспорта CSV/JSON (корректность формата)
- [ ] Subtask 12.6: E2E тест открытия Dashboard window

**Пример (NUnit, bucket test):**
```csharp
[Test]
public void DayBucket_IsRoundedToHour()
{
    var ts = new DateTimeOffset(2026, 1, 17, 13, 42, 10, TimeSpan.Zero);
    var bucket = GetBucketStart(ts, Period.Day);
    bucket.Should().Be(new DateTimeOffset(2026, 1, 17, 13, 0, 0, TimeSpan.Zero));
}
```

---

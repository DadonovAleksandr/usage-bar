# Фаза 2. MVP: реальные источники данных (Claude Code + Codex CLI)

**Цель:** подключить два MVP-провайдера из локальных логов и обеспечить корректные окна 5h/weekly.

**Результат:** корректный статус по Claude Code и Codex CLI, отображение usage/лимитов и reset-таймеров; **базовые CLI команды MVP** (`usagebar status`, `usagebar refresh`, `usagebar serve`, `usagebar --show`) работают и используют те же расчёты, что и UI; поддержан формат вывода `--json`.

**Риски/зависимости:** вариативность форматов JSONL логов, доступ к путям в разных ОС, производительность парсинга.

---

## Список задач

### [ ] Task 1 — Нормализованная модель событий usage + таблицы для сырых событий и курсоров

Описание: завести единый формат события для разных провайдеров и таблицы SQLite для хранения событий и позиции чтения файлов.

- [ ] Subtask 1.1: Определить `UsageEvent` (provider/model/timestamp/units/requestId/source)
- [ ] Subtask 1.2: Добавить таблицы `usage_event` и `log_cursor` с индексами и uniq-ограничениями
- [ ] Subtask 1.3: Миграция БД при старте (если таблиц нет)

```csharp
public sealed record UsageEvent(
    string Provider,
    string Model,
    DateTimeOffset Timestamp,
    int Units,
    string? RequestId,
    string SourceFile,
    int SourceLine
);
```

```sql
CREATE TABLE IF NOT EXISTS usage_event (
  id INTEGER PRIMARY KEY,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,
  ts TEXT NOT NULL,
  units INTEGER NOT NULL,
  request_id TEXT,
  source_file TEXT NOT NULL,
  source_line INTEGER NOT NULL,
  UNIQUE(provider, source_file, source_line)
);
CREATE INDEX IF NOT EXISTS idx_usage_event_ts ON usage_event(ts);

CREATE TABLE IF NOT EXISTS log_cursor (
  source_file TEXT PRIMARY KEY,
  last_line INTEGER NOT NULL,
  last_seen_at TEXT NOT NULL
);
```

---

### [ ] Task 2 — Базовый JSONL-парсер с устойчивостью к ошибкам

Описание: единый парсер, который читает файлы построчно, терпит битые строки, ведет счетчик line-offset.

- [ ] Subtask 2.1: Реализовать `JsonlReader` (StreamReader, lineNumber)
- [ ] Subtask 2.2: Логировать и пропускать невалидные строки
- [ ] Subtask 2.3: Поддержать partial-line в конце файла (без падения)

```csharp
public async IAsyncEnumerable<(int line, JsonDocument json)> ReadJsonlAsync(
    string path, int startLine, [EnumeratorCancellation] CancellationToken ct)
{
    using var fs = File.OpenRead(path);
    using var sr = new StreamReader(fs);
    var lineNo = 0;
    while (!sr.EndOfStream) {
        var line = await sr.ReadLineAsync(ct);
        lineNo++;
        if (lineNo <= startLine || string.IsNullOrWhiteSpace(line)) continue;
        try { yield return (lineNo, JsonDocument.Parse(line)); }
        catch (JsonException) { /* log + skip */ }
    }
}
```

---

### [ ] Task 3 — Провайдер Claude Code: discovery + парсинг JSONL

Описание: уточнить фактический формат логов Claude Code по референсам и спарсить события в `usage_event`.

- [ ] Subtask 3.1: Свериться с референсными проектами, зафиксировать реальные JSONL-поля (model, timestamp, usage)
- [ ] Subtask 3.2: Реализовать discovery путей (recursive glob) для Linux и подготовить расширение на Windows после уточнения
- [ ] Subtask 3.3: Написать `ClaudeCodeParser` на основе реального формата
- [ ] Subtask 3.4: Инкрементальный импорт по `log_cursor`

```csharp
var root = Path.Combine(home, ".claude", "projects");
foreach (var file in Directory.EnumerateFiles(root, "*.jsonl", SearchOption.AllDirectories)) {
    // filter only .../claude_logs/*.jsonl
    if (!file.Contains(Path.Combine("claude_logs", ""))) continue;
    await ImportFileAsync(file, provider: "ClaudeCode", ct);
}
```

---

### [ ] Task 4 — Провайдер Codex CLI: discovery + парсинг JSONL

Описание: уточнить формат логов Codex CLI по референсам и записать события.

- [ ] Subtask 4.1: Свериться с референсными проектами, зафиксировать реальные JSONL-поля (model, timestamp, usage)
- [ ] Subtask 4.2: Реализовать поиск файлов сессий для Linux и подготовить расширение на Windows после уточнения
- [ ] Subtask 4.3: Написать `CodexCliParser` (устойчивый к вариативному формату)
- [ ] Subtask 4.4: Инкрементальный импорт по `log_cursor`

```csharp
var root = Path.Combine(home, ".codex", "sessions");
foreach (var file in Directory.EnumerateFiles(root, "*.jsonl", SearchOption.TopDirectoryOnly)) {
    await ImportFileAsync(file, provider: "CodexCli", ct);
}
```

---

### [ ] Task 5 — Нормализация usage-единиц и лимитов

Описание: определить, что считать "usage" и откуда брать лимиты по модели.

- [ ] Subtask 5.1: По референсам решить единицу измерения (input+output tokens или иной показатель)
- [ ] Subtask 5.2: Определить источник лимитов (лог/конфиг/жестко задано) и правила приоритетов
- [ ] Subtask 5.3: Добавить конфиг лимитов (по умолчанию + переопределения) и фоллбек для неизвестных моделей

```json
{
  "limits": {
    "ClaudeCode": { "default": 3500, "models": { "claude-3.5": 3500 } },
    "CodexCli": { "default": 5000, "models": { "gpt-4.1": 5000 } }
  }
}
```

---

### [ ] Task 6 — Расчет rolling окон 5h и 7d на основании событий

Описание: суммировать usage по событиям за окно и корректно вычислять reset-таймер.

- [ ] Subtask 6.1: SQL/репозиторий для выборки событий по окну и модели
- [ ] Subtask 6.2: ResetAt = oldestEventInWindow + span (если окно пустое, now + span)
- [ ] Subtask 6.3: Сформировать `UsageWindow` для 5h и week (rolling 7 days)

```csharp
static UsageWindow BuildWindow(
    string name, IReadOnlyList<UsageEvent> events, int limit, TimeSpan span, DateTimeOffset now)
{
    var used = events.Sum(e => e.Units);
    var resetAt = events.Count == 0 ? now.Add(span) : events.Min(e => e.Timestamp).Add(span);
    return new UsageWindow(name, used, limit, resetAt);
}
```

```sql
SELECT provider, model, ts, units, request_id
FROM usage_event
WHERE ts >= @from AND provider = @provider AND model = @model;
```

---

### [ ] Task 7 — Интеграция провайдеров в RefreshService и API

Описание: подключить реальные провайдеры в общий пайплайн `IUsageProvider`.

- [ ] Subtask 7.1: Реализовать `ClaudeCodeProvider` и `CodexCliProvider` (парсинг + импорт + агрегация)
- [ ] Subtask 7.2: Добавить провайдеры в DI/конфиг включения
- [ ] Subtask 7.3: Стабильная обработка ошибок (status = error, message)

```csharp
services.AddSingleton<IUsageProvider, ClaudeCodeProvider>();
services.AddSingleton<IUsageProvider, CodexCliProvider>();
```

---

### [ ] Task 8 — CLI: формат `--json` + единые DTO

Описание: все CLI-команды MVP должны поддерживать JSON-вывод и совпадать с API/GUI.

- [ ] Subtask 8.1: Для `status` добавить `--json` (строгий JSON без лишнего текста)
- [ ] Subtask 8.2: Для `refresh` вернуть JSON со статусом выполнения
- [ ] Subtask 8.3: Тестировать, что CLI и `/status` совпадают по структуре

```bash
usagebar status --json
```

```json
{
  "updatedAt": "2026-01-17T12:00:00Z",
  "status": "ok",
  "models": [
    { "provider": "ClaudeCode", "model": "claude-3.5",
      "window5h": { "used": 120, "limit": 500, "resetAt": "2026-01-17T16:00:00Z" },
      "windowWeek": { "used": 800, "limit": 3500, "resetAt": "2026-01-24T12:00:00Z" } }
  ]
}
```

---

### [ ] Task 9 — Тесты парсеров и агрегации

Описание: минимальные unit-тесты на корректность извлечения и окон.

- [ ] Subtask 9.1: Фикстуры JSONL (реальные примеры + обрезанные строки)
- [ ] Subtask 9.2: Тесты `ClaudeCodeParser`/`CodexCliParser` (валидные и битые строки)
- [ ] Subtask 9.3: Тесты окон 5h/7d и reset-таймеров

```csharp
[Fact]
public void RollingReset_UsesOldestEvent() {
    var now = DateTimeOffset.Parse("2026-01-17T12:00:00Z");
    var events = new[] {
        new UsageEvent("ClaudeCode", "claude-3.5", now.AddHours(-4), 10, null, "f", 1),
        new UsageEvent("ClaudeCode", "claude-3.5", now.AddHours(-1), 20, null, "f", 2),
    };
    var w = BuildWindow("5h", events, 500, TimeSpan.FromHours(5), now);
    Assert.Equal(now.AddHours(1), w.ResetAt);
}
```

---

### [ ] Task 10 — Документация источников и диагностика

Описание: зафиксировать пути логов (Linux/Windows) и основные причины ошибок.

- [ ] Subtask 10.1: Обновить README с путями Claude/Codex для Linux и Windows после уточнения в референсах
- [ ] Subtask 10.2: Минимальные сообщения об ошибках (нет доступа, нет файлов, формат неизвестен)

```text
Claude Code logs: ~/.claude/projects/**/claude_logs/*.jsonl
Codex CLI logs:   ~/.codex/sessions/*.jsonl
```

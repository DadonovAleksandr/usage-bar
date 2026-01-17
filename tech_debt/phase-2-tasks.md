# Фаза 2. MVP: реальные источники данных (Claude Code + Codex CLI)

**Цель:** подключить два MVP-провайдера из локальных логов и обеспечить корректные окна 5h/weekly.

**Результат:** корректный статус по Claude Code и Codex CLI, отображение usage/лимитов и reset-таймеров; **базовые CLI команды MVP** (`usagebar status`, `usagebar refresh`, `usagebar serve`, `usagebar --show`) работают и используют те же расчёты, что и UI; поддержан формат вывода `--json`.

**Риски/зависимости:** вариативность форматов JSONL логов, доступ к путям в разных ОС, производительность парсинга, файловые блокировки (логи активно пишутся), различия часовых поясов в timestamp.

---

## Список задач

### [ ] Task 1 — Базовый JSONL-парсер с устойчивостью к ошибкам

Описание: единый парсер, который читает файлы построчно, терпит битые строки, ведёт счётчик line-offset, корректно работает с файловыми блокировками.

- [ ] Subtask 1.1: Реализовать `JsonlReader` (StreamReader, lineNumber) с `FileShare.ReadWrite` для чтения активно записываемых файлов
- [ ] Subtask 1.2: Логировать и пропускать невалидные строки (JSON parse error)
- [ ] Subtask 1.3: Поддержать partial-line в конце файла (без падения)
- [ ] Subtask 1.4: Корректная обработка отмены через периодическую проверку CancellationToken

```csharp
public async IAsyncEnumerable<(int line, JsonDocument json)> ReadJsonlAsync(
    string path, int startLine, [EnumeratorCancellation] CancellationToken ct)
{
    // FileShare.ReadWrite — критично для чтения активных логов
    using var fs = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.ReadWrite);
    using var sr = new StreamReader(fs, Encoding.UTF8);
    var lineNo = 0;
    while (!sr.EndOfStream)
    {
        ct.ThrowIfCancellationRequested();
        var line = await sr.ReadLineAsync();
        lineNo++;
        if (lineNo <= startLine || string.IsNullOrWhiteSpace(line)) continue;
        JsonDocument? doc = null;
        try { doc = JsonDocument.Parse(line); }
        catch (JsonException ex) { _logger.LogWarning("Invalid JSON at {Path}:{Line}: {Error}", path, lineNo, ex.Message); }
        if (doc != null) yield return (lineNo, doc);
    }
}
```

---

### [ ] Task 2 — Нормализованная модель событий usage + таблицы SQLite

Описание: завести единый формат события для разных провайдеров и таблицы SQLite для хранения событий и позиции чтения файлов.

- [ ] Subtask 2.1: Определить `UsageEvent` (provider/model/timestamp/units/requestId/source)
- [ ] Subtask 2.2: Добавить таблицы `usage_event` и `log_cursor` с индексами и uniq-ограничениями
- [ ] Subtask 2.3: Добавить составной индекс для эффективной выборки по provider/model/ts
- [ ] Subtask 2.4: Миграция БД при старте (если таблиц нет)

```csharp
public sealed record UsageEvent(
    string Provider,
    string Model,
    DateTimeOffset Timestamp,  // всегда в UTC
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
  ts TEXT NOT NULL,           -- ISO 8601 UTC
  units INTEGER NOT NULL,
  request_id TEXT,
  source_file TEXT NOT NULL,
  source_line INTEGER NOT NULL,
  UNIQUE(provider, source_file, source_line)
);

-- Индекс для выборки по временному диапазону
CREATE INDEX IF NOT EXISTS idx_usage_event_ts ON usage_event(ts);

-- Составной индекс для выборки по provider/model/ts (основной use case)
CREATE INDEX IF NOT EXISTS idx_usage_event_lookup ON usage_event(provider, model, ts);

CREATE TABLE IF NOT EXISTS log_cursor (
  source_file TEXT PRIMARY KEY,
  last_line INTEGER NOT NULL,
  last_seen_at TEXT NOT NULL
);
```

---

### [ ] Task 3 — Провайдер Claude Code: discovery + парсинг JSONL

Описание: уточнить фактический формат логов Claude Code по референсам и спарсить события в `usage_event`.

- [ ] Subtask 3.1: Свериться с референсными проектами, зафиксировать реальные JSONL-поля (model, timestamp, usage)
- [ ] Subtask 3.2: Реализовать discovery путей для Linux (`~/.claude/projects/**/claude_logs/*.jsonl`) и Windows (`%USERPROFILE%\.claude\...`)
- [ ] Subtask 3.3: Поддержать переменную окружения `CLAUDE_CONFIG_DIR` для нестандартных путей
- [ ] Subtask 3.4: Написать `ClaudeCodeParser` на основе реального формата
- [ ] Subtask 3.5: Нормализация timestamp в UTC (обработка local time и UTC)
- [ ] Subtask 3.6: Инкрементальный импорт по `log_cursor`

```csharp
string GetClaudeLogsRoot()
{
    // Проверяем переопределение через env
    var configDir = Environment.GetEnvironmentVariable("CLAUDE_CONFIG_DIR");
    if (!string.IsNullOrEmpty(configDir))
        return Path.Combine(configDir, "projects");

    // Стандартные пути
    var home = Environment.GetFolderPath(Environment.SpecialFolder.UserProfile);
    return Path.Combine(home, ".claude", "projects");
}

var root = GetClaudeLogsRoot();
foreach (var file in Directory.EnumerateFiles(root, "*.jsonl", SearchOption.AllDirectories))
{
    // filter only .../claude_logs/*.jsonl
    if (!file.Contains(Path.Combine("claude_logs", ""))) continue;
    await ImportFileAsync(file, provider: "ClaudeCode", ct);
}
```

---

### [ ] Task 4 — Провайдер Codex CLI: discovery + парсинг JSONL

Описание: уточнить формат логов Codex CLI по референсам и записать события.

- [ ] Subtask 4.1: Свериться с референсными проектами, зафиксировать реальные JSONL-поля (model, timestamp, usage)
- [ ] Subtask 4.2: Реализовать поиск файлов сессий для Linux (`~/.codex/sessions/*.jsonl`) и Windows (`%USERPROFILE%\.codex\...`)
- [ ] Subtask 4.3: Поддержать переменную окружения `CODEX_HOME` для нестандартных путей
- [ ] Subtask 4.4: Написать `CodexCliParser` (устойчивый к вариативному формату)
- [ ] Subtask 4.5: Нормализация timestamp в UTC
- [ ] Subtask 4.6: Инкрементальный импорт по `log_cursor`

```csharp
string GetCodexSessionsRoot()
{
    var codexHome = Environment.GetEnvironmentVariable("CODEX_HOME");
    if (!string.IsNullOrEmpty(codexHome))
        return Path.Combine(codexHome, "sessions");

    var home = Environment.GetFolderPath(Environment.SpecialFolder.UserProfile);
    return Path.Combine(home, ".codex", "sessions");
}

var root = GetCodexSessionsRoot();
foreach (var file in Directory.EnumerateFiles(root, "*.jsonl", SearchOption.TopDirectoryOnly))
{
    await ImportFileAsync(file, provider: "CodexCli", ct);
}
```

---

### [ ] Task 5 — Нормализация usage-единиц и лимитов

Описание: определить, что считать "usage" и откуда брать лимиты по модели. Лимиты для 5h и weekly окон различаются.

- [ ] Subtask 5.1: По референсам решить единицу измерения (input+output tokens или иной показатель)
- [ ] Subtask 5.2: Определить источник лимитов (лог/конфиг/жёстко задано) и правила приоритетов
- [ ] Subtask 5.3: Добавить конфиг лимитов с **раздельными значениями для 5h и weekly** + фоллбек для неизвестных моделей

```json
{
  "limits": {
    "ClaudeCode": {
      "default5h": 500,
      "defaultWeek": 3500,
      "models": {
        "claude-sonnet-4": { "5h": 500, "week": 3500 },
        "claude-opus-4": { "5h": 300, "week": 2000 }
      }
    },
    "CodexCli": {
      "default5h": 1000,
      "defaultWeek": 5000,
      "models": {
        "gpt-4.1": { "5h": 1000, "week": 5000 },
        "o3": { "5h": 500, "week": 2500 }
      }
    }
  }
}
```

---

### [ ] Task 6 — Расчёт rolling окон 5h и 7d на основании событий

Описание: суммировать usage по событиям за окно и корректно вычислять момент, когда usage начнёт уменьшаться.

**Важно:** В rolling window нет "ресета" — usage плавно уменьшается по мере выхода событий из окна.

- [ ] Subtask 6.1: SQL/репозиторий для выборки событий по окну и модели
- [ ] Subtask 6.2: `NextDropAt` = момент выхода самого старого события из окна (oldest + span)
- [ ] Subtask 6.3: `NextDropAmount` = units самого старого события (на сколько уменьшится usage)
- [ ] Subtask 6.4: Сформировать `UsageWindow` для 5h и week (rolling 7 days)
- [ ] Subtask 6.5: Обработка случая пустого окна (NextDropAt = null)

```csharp
public sealed record UsageWindow(
    string Name,           // "5h" или "week"
    int Used,
    int Limit,
    DateTimeOffset? NextDropAt,    // когда usage уменьшится (null если окно пустое)
    int? NextDropAmount            // на сколько уменьшится
);

static UsageWindow BuildWindow(
    string name,
    IReadOnlyList<UsageEvent> events,
    int limit,
    TimeSpan span,
    DateTimeOffset now)
{
    var used = events.Sum(e => e.Units);

    if (events.Count == 0)
        return new UsageWindow(name, 0, limit, null, null);

    var oldest = events.MinBy(e => e.Timestamp)!;
    var nextDropAt = oldest.Timestamp.Add(span);

    // Если событие уже должно было выпасть — пересчитать
    if (nextDropAt <= now)
    {
        // Отфильтровать устаревшие и найти следующее
        var activeEvents = events.Where(e => e.Timestamp.Add(span) > now).ToList();
        if (activeEvents.Count == 0)
            return new UsageWindow(name, 0, limit, null, null);

        oldest = activeEvents.MinBy(e => e.Timestamp)!;
        nextDropAt = oldest.Timestamp.Add(span);
        used = activeEvents.Sum(e => e.Units);
    }

    return new UsageWindow(name, used, limit, nextDropAt, oldest.Units);
}
```

```sql
SELECT provider, model, ts, units, request_id
FROM usage_event
WHERE ts >= @from AND provider = @provider AND model = @model
ORDER BY ts ASC;
```

---

### [ ] Task 7 — Интеграция провайдеров в RefreshService и API

Описание: подключить реальные провайдеры в общий пайплайн `IUsageProvider`.

- [ ] Subtask 7.1: Реализовать `ClaudeCodeProvider` и `CodexCliProvider` (парсинг + импорт + агрегация)
- [ ] Subtask 7.2: Добавить провайдеры в DI/конфиг включения
- [ ] Subtask 7.3: Стабильная обработка ошибок (status = error, message)
- [ ] Subtask 7.4: Кэширование результатов агрегации (избежать пересчёта на каждый запрос)

```csharp
services.AddSingleton<IUsageProvider, ClaudeCodeProvider>();
services.AddSingleton<IUsageProvider, CodexCliProvider>();
```

---

### [ ] Task 8 — Batch import при первом запуске

Описание: при первом запуске может быть много файлов логов (100+). Обеспечить эффективный импорт с прогрессом.

- [ ] Subtask 8.1: Ограничить глубину сканирования (по умолчанию — файлы за последние 30 дней)
- [ ] Subtask 8.2: Progress reporting через IProgress<T> или события
- [ ] Subtask 8.3: Возможность отмены импорта через CancellationToken
- [ ] Subtask 8.4: Опция `--full-import` для CLI для импорта всей истории

```csharp
public class ImportOptions
{
    public int MaxAgeDays { get; set; } = 30;
    public bool FullImport { get; set; } = false;
}

public async Task ImportAsync(ImportOptions options, IProgress<ImportProgress>? progress, CancellationToken ct)
{
    var cutoff = options.FullImport
        ? DateTimeOffset.MinValue
        : DateTimeOffset.UtcNow.AddDays(-options.MaxAgeDays);

    var files = DiscoverLogFiles().Where(f => File.GetLastWriteTimeUtc(f) >= cutoff).ToList();
    var processed = 0;

    foreach (var file in files)
    {
        ct.ThrowIfCancellationRequested();
        await ImportFileAsync(file, ct);
        progress?.Report(new ImportProgress(++processed, files.Count, file));
    }
}
```

---

### [ ] Task 9 — CLI: формат `--json` + единые DTO

Описание: все CLI-команды MVP должны поддерживать JSON-вывод и совпадать с API/GUI.

- [ ] Subtask 9.1: Для `status` добавить `--json` (строгий JSON без лишнего текста)
- [ ] Subtask 9.2: Для `refresh` вернуть JSON со статусом выполнения
- [ ] Subtask 9.3: Тестировать, что CLI и `/status` совпадают по структуре
- [ ] Subtask 9.4: Формат дат — ISO 8601 UTC (`yyyy-MM-ddTHH:mm:ssZ`)

```bash
usagebar status --json
```

```json
{
  "updatedAt": "2026-01-17T12:00:00Z",
  "status": "ok",
  "models": [
    {
      "provider": "ClaudeCode",
      "model": "claude-sonnet-4",
      "window5h": {
        "used": 120,
        "limit": 500,
        "nextDropAt": "2026-01-17T14:30:00Z",
        "nextDropAmount": 15
      },
      "windowWeek": {
        "used": 800,
        "limit": 3500,
        "nextDropAt": "2026-01-18T09:00:00Z",
        "nextDropAmount": 50
      }
    }
  ]
}
```

---

### [ ] Task 10 — Тесты парсеров и агрегации

Описание: минимальные unit-тесты на корректность извлечения и окон.

- [ ] Subtask 10.1: Фикстуры JSONL (реальные примеры + обрезанные строки + битый JSON)
- [ ] Subtask 10.2: Тесты `ClaudeCodeParser`/`CodexCliParser` (валидные и битые строки)
- [ ] Subtask 10.3: Тесты окон 5h/7d и NextDropAt/NextDropAmount
- [ ] Subtask 10.4: Тесты нормализации timestamp (UTC, local time, разные форматы)
- [ ] Subtask 10.5: Тесты файловых блокировок (чтение активно записываемого файла)

```csharp
[Test]
public void RollingWindow_NextDropAt_UsesOldestEvent()
{
    var now = DateTimeOffset.Parse("2026-01-17T12:00:00Z");
    var events = new[]
    {
        new UsageEvent("ClaudeCode", "claude-sonnet-4", now.AddHours(-4), 10, null, "f", 1),
        new UsageEvent("ClaudeCode", "claude-sonnet-4", now.AddHours(-1), 20, null, "f", 2),
    };
    var w = BuildWindow("5h", events, 500, TimeSpan.FromHours(5), now);

    Assert.That(w.Used, Is.EqualTo(30));
    Assert.That(w.NextDropAt, Is.EqualTo(now.AddHours(1))); // oldest (-4h) + 5h = +1h
    Assert.That(w.NextDropAmount, Is.EqualTo(10));
}

[Test]
public void RollingWindow_EmptyWindow_NoNextDrop()
{
    var now = DateTimeOffset.Parse("2026-01-17T12:00:00Z");
    var events = Array.Empty<UsageEvent>();
    var w = BuildWindow("5h", events, 500, TimeSpan.FromHours(5), now);

    Assert.That(w.Used, Is.EqualTo(0));
    Assert.That(w.NextDropAt, Is.Null);
    Assert.That(w.NextDropAmount, Is.Null);
}
```

---

### [ ] Task 11 — Документация источников и диагностика

Описание: зафиксировать пути логов (Linux/Windows) и основные причины ошибок. Добавить минимальную команду диагностики.

- [ ] Subtask 11.1: Обновить README с путями Claude/Codex для Linux и Windows
- [ ] Subtask 11.2: Документировать переменные окружения (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`)
- [ ] Subtask 11.3: Минимальные сообщения об ошибках (нет доступа, нет файлов, формат неизвестен)
- [ ] Subtask 11.4: Реализовать `usagebar doctor --check sources` — проверка доступности путей и наличия файлов

```text
Claude Code logs:
  Linux:   ~/.claude/projects/**/claude_logs/*.jsonl
  Windows: %USERPROFILE%\.claude\projects\**\claude_logs\*.jsonl
  Custom:  $CLAUDE_CONFIG_DIR/projects/**/claude_logs/*.jsonl

Codex CLI logs:
  Linux:   ~/.codex/sessions/*.jsonl
  Windows: %USERPROFILE%\.codex\sessions\*.jsonl
  Custom:  $CODEX_HOME/sessions/*.jsonl
```

```bash
$ usagebar doctor --check sources

Claude Code:
  [ok] Config directory: ~/.claude (exists)
  [ok] Log files found: 47 files
  [ok] Latest log: 2026-01-17 11:45:00

Codex CLI:
  [!!] Config directory: ~/.codex (not found)
  --> Codex CLI not installed or not used yet
```

---

## Диаграмма зависимостей задач

```
Task 1 (JSONL Parser)
    │
    └──► Task 2 (UsageEvent + SQLite)
             │
             ├──► Task 3 (Claude Code Provider)
             │        │
             ├──► Task 4 (Codex CLI Provider)
             │        │
             └──► Task 5 (Limits Config)
                      │
                      └──► Task 6 (Rolling Windows)
                               │
                               └──► Task 7 (Integration)
                                        │
                                        ├──► Task 8 (Batch Import)
                                        │
                                        └──► Task 9 (CLI --json)

Task 10 (Tests) ◄──────────────────────────────────────────────┘
                                                               │
Task 11 (Docs & Doctor) ◄──────────────────────────────────────┘
```

---

## Изменения относительно исходной версии

1. **Переупорядочены Task 1/2** — сначала парсер, потом модель (логичнее по зависимостям)
2. **Task 1**: добавлен `FileShare.ReadWrite`, исправлен `CancellationToken` (убран некорректный параметр)
3. **Task 2**: добавлен составной индекс `idx_usage_event_lookup` для эффективных выборок
4. **Task 3/4**: добавлена поддержка Windows путей и env-переменных (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`)
5. **Task 3/4**: добавлена нормализация timestamp в UTC
6. **Task 5**: раздельные лимиты для 5h и weekly (было один общий лимит)
7. **Task 6**: исправлена логика — `NextDropAt`/`NextDropAmount` вместо некорректного `ResetAt`
8. **Новый Task 8**: Batch import с прогрессом и ограничением глубины сканирования
9. **Task 10**: добавлены тесты timestamp и файловых блокировок
10. **Task 11**: добавлена команда `usagebar doctor --check sources`

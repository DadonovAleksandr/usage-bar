# Фаза 2. MVP: реальные источники данных (Claude Code + Codex CLI)

**Цель:** подключить два MVP-провайдера через запуск CLI-команд и обеспечить корректные окна 5h/weekly.

**Результат:** корректный статус по Claude Code и Codex CLI, отображение usage/лимитов и reset-таймеров; **базовые CLI команды MVP** (`usagebar status`, `usagebar refresh`, `usagebar serve`, `usagebar --show`) работают и используют те же расчёты, что и UI; поддержан формат вывода `--json`.

**Риски/зависимости:** различия в форматах вывода CLI между версиями, необходимость PTY для корректного вывода, таймауты при долгих ответах CLI, отсутствие стандартизированного формата JSON у провайдеров.

---

## Предусловия (из Фазы 1)

Перед началом Фазы 2 должны быть готовы:
- [ ] Tauri v2 + Vue UI с tray и popup (Task 9-11 из Фазы 1)
- [ ] .NET sidecar с HTTP API (`/health`, `/api/status`, `/api/refresh`) (Task 7 из Фазы 1)
- [ ] IPC между Tauri и sidecar работает (Task 10 из Фазы 1)
- [ ] SQLite schema для snapshot'ов (Task 3 из Фазы 1)
- [ ] Интерфейс `IUsageProvider` и `FakeProvider` (Task 4 из Фазы 1)
- [ ] Polling Service с базовым debounce (Task 6 из Фазы 1)
- [ ] CLI команды `serve`, `status`, `refresh`, `--show` (Task 8 из Фазы 1)

**Верификация:** перед началом Фазы 2 выполнить smoke-тесты из Task 12 Фазы 1.

---

## Архитектурный подход (CLI-first)

**Основной принцип:** приложение НЕ хранит API keys и НЕ обращается к web API напрямую. Предполагается, что пользователь уже авторизован в CLI (`claude`, `codex`), и эти CLI-инструменты могут отдавать usage.

**Поток данных:**
```
UsageBar → запуск `claude usage` → парсинг stdout → нормализация → UsageSnapshot → SQLite cache → UI/CLI
```

**Преимущества:**
- Не нужна аутентификация в приложении
- Не нужны API keys
- Используется официальная авторизация CLI
- Минимальная поверхность атаки

**Недостатки:**
- Зависимость от установленных CLI
- Необходимость парсинга текстового/JSON вывода
- Возможные изменения формата вывода

---

## Зависимости между задачами

```
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 1: Task 1, 2, 3 (Discovery, Runner, PTY)   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 2: Task 4, 5, 6 (Feature Detect, Parsers)  │
│  Зависит от: Task 2 (CLI Runner)                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Task 7 (Normalization)                                          │
│  Зависит от: Task 5, 6 (Parsers)                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Task 8 (SQLite Cache)                                           │
│  Зависит от: Task 7 (Normalization)                             │
└─────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          ▼                                       ▼
┌──────────────────────┐              ┌──────────────────────────┐
│  Task 9 (Polling)    │              │  Task 10 (CLI Commands)  │
│  Зависит от: 7, 8    │              │  Зависит от: 7, 8        │
└──────────────────────┘              └──────────────────────────┘
                              │
          ┌───────────────────┴───────────────────┐
          ▼                                       ▼
┌──────────────────────┐              ┌──────────────────────────┐
│  Task 11 (Tests)     │              │  Task 12 (Doctor)        │
└──────────────────────┘              └──────────────────────────┘
```

---

## Список задач

### [ ] Task 1 — Binary Discovery (поиск CLI в PATH)

Описание: найти `claude` и `codex` в системном PATH с поддержкой Windows/Linux.

- [ ] Subtask 1.1: Реализовать `BinaryDiscovery.FindInPath(name)` с поддержкой `.exe` на Windows
- [ ] Subtask 1.2: Проверка выполняемости (execute permissions на Linux)
- [ ] Subtask 1.3: Получение версии CLI через `--version` для диагностики
- [ ] Subtask 1.4: Кеширование результатов discovery (избежать повторного сканирования PATH)

```csharp
public static class BinaryDiscovery
{
    private static readonly ConcurrentDictionary<string, string?> _cache = new();

    public static string? FindInPath(string binaryName)
    {
        return _cache.GetOrAdd(binaryName, name =>
        {
            var pathEnv = Environment.GetEnvironmentVariable("PATH") ?? "";
            var paths = pathEnv.Split(Path.PathSeparator, StringSplitOptions.RemoveEmptyEntries);

            // На Windows пробуем с .exe
            var candidates = RuntimeInformation.IsOSPlatform(OSPlatform.Windows)
                ? new[] { name, $"{name}.exe" }
                : new[] { name };

            foreach (var dir in paths)
            {
                foreach (var candidate in candidates)
                {
                    var fullPath = Path.Combine(dir, candidate);
                    if (File.Exists(fullPath))
                    {
                        // На Linux проверяем execute permissions
                        if (!RuntimeInformation.IsOSPlatform(OSPlatform.Windows))
                        {
                            var mode = File.GetUnixFileMode(fullPath);
                            if (!mode.HasFlag(UnixFileMode.UserExecute))
                                continue;
                        }
                        return fullPath;
                    }
                }
            }
            return null;
        });
    }

    public static async Task<string?> GetVersionAsync(string binaryPath, CancellationToken ct = default)
    {
        try
        {
            var psi = new ProcessStartInfo
            {
                FileName = binaryPath,
                Arguments = "--version",
                RedirectStandardOutput = true,
                RedirectStandardError = true,
                UseShellExecute = false,
                CreateNoWindow = true
            };

            using var process = Process.Start(psi);
            if (process == null) return null;

            var output = await process.StandardOutput.ReadToEndAsync(ct);
            await process.WaitForExitAsync(ct);

            return process.ExitCode == 0 ? output.Trim() : null;
        }
        catch
        {
            return null;
        }
    }
}
```

---

### [ ] Task 2 — CLI Runner с таймаутом и безопасностью

Описание: безопасный запуск процесса с таймаутом, только через массив аргументов (НЕ shell).

- [ ] Subtask 2.1: Реализовать `CliRunner.RunAsync(binary, args, timeout)`
- [ ] Subtask 2.2: Capture stdout и stderr (некоторые CLI выводят в stderr)
- [ ] Subtask 2.3: Таймаут с корректной отменой процесса
- [ ] Subtask 2.4: Логирование только metadata (exit code, duration), НЕ полного вывода

**Важно:** Никогда не использовать `UseShellExecute = true` или конкатенацию строк для аргументов — только массив аргументов для защиты от инъекций.

```csharp
public class CliRunner
{
    private readonly ILogger<CliRunner> _logger;
    private readonly TimeSpan _defaultTimeout;

    public CliRunner(ILogger<CliRunner> logger, TimeSpan? defaultTimeout = null)
    {
        _logger = logger;
        _defaultTimeout = defaultTimeout ?? TimeSpan.FromSeconds(5);
    }

    public async Task<CliResult> RunAsync(
        string binaryPath,
        string[] args,
        TimeSpan? timeout = null,
        CancellationToken ct = default)
    {
        var effectiveTimeout = timeout ?? _defaultTimeout;
        var sw = Stopwatch.StartNew();

        try
        {
            var psi = new ProcessStartInfo
            {
                FileName = binaryPath,
                RedirectStandardOutput = true,
                RedirectStandardError = true,
                UseShellExecute = false,  // КРИТИЧНО: НЕ использовать shell
                CreateNoWindow = true
            };

            // Добавляем аргументы только через Arguments API (безопасно)
            foreach (var arg in args)
                psi.ArgumentList.Add(arg);

            using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
            cts.CancelAfter(effectiveTimeout);

            using var process = Process.Start(psi);
            if (process == null)
                return CliResult.Failure("Failed to start process");

            var stdoutTask = process.StandardOutput.ReadToEndAsync(cts.Token);
            var stderrTask = process.StandardError.ReadToEndAsync(cts.Token);

            await process.WaitForExitAsync(cts.Token);
            var stdout = await stdoutTask;
            var stderr = await stderrTask;

            sw.Stop();

            // Логируем только metadata
            _logger.LogDebug(
                "CLI executed: {Binary} {Args} | ExitCode={Exit} Duration={Ms}ms",
                Path.GetFileName(binaryPath),
                string.Join(" ", args.Select(a => a.Contains(' ') ? $"\"{a}\"" : a)),
                process.ExitCode,
                sw.ElapsedMilliseconds);

            // Некоторые CLI пишут нужный вывод в stderr
            var output = string.IsNullOrWhiteSpace(stdout) ? stderr : stdout;

            return process.ExitCode == 0
                ? CliResult.Success(output, sw.Elapsed)
                : CliResult.Failure($"Exit code {process.ExitCode}", output);
        }
        catch (OperationCanceledException)
        {
            _logger.LogWarning(
                "CLI timeout: {Binary} {Args} after {Ms}ms",
                Path.GetFileName(binaryPath),
                string.Join(" ", args),
                sw.ElapsedMilliseconds);
            return CliResult.Failure("Timeout");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "CLI execution error: {Binary}", Path.GetFileName(binaryPath));
            return CliResult.Failure(ex.Message);
        }
    }
}

public record CliResult(bool Success, string Output, string? Error, TimeSpan? Duration)
{
    public static CliResult Success(string output, TimeSpan duration) =>
        new(true, output, null, duration);

    public static CliResult Failure(string error, string? output = null) =>
        new(false, output ?? "", error, null);
}
```

---

### [ ] Task 3 — PTY Fallback (для CLI с TTY-detection)

Описание: некоторые CLI меняют формат вывода в зависимости от наличия TTY. PTY решает эту проблему.

- [ ] Subtask 3.1: Интеграция библиотеки PTY для .NET (например, `Pty.Net`)
- [ ] Subtask 3.2: Реализовать `CliRunner.RunWithPtyAsync(binary, args, timeout)`
- [ ] Subtask 3.3: Fallback: сначала обычный capture, потом PTY при ошибке
- [ ] Subtask 3.4: Корректное завершение PTY-процесса при таймауте

```csharp
// Добавить в UsageBar.Api.csproj:
// <PackageReference Include="Pty.Net" Version="2.0.0" />

public async Task<CliResult> RunWithPtyAsync(
    string binaryPath,
    string[] args,
    TimeSpan? timeout = null,
    CancellationToken ct = default)
{
    var effectiveTimeout = timeout ?? _defaultTimeout;
    var sw = Stopwatch.StartNew();

    try
    {
        using var pty = Pty.Net.PtyProvider.Spawn(binaryPath, args);
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        cts.CancelAfter(effectiveTimeout);

        var output = new StringBuilder();
        var buffer = new byte[4096];

        while (!cts.Token.IsCancellationRequested)
        {
            var bytesRead = await pty.StandardOutput.ReadAsync(buffer, cts.Token);
            if (bytesRead == 0) break; // EOF

            output.Append(Encoding.UTF8.GetString(buffer, 0, bytesRead));
        }

        var exitCode = await pty.WaitForExitAsync(cts.Token);
        sw.Stop();

        _logger.LogDebug(
            "CLI (PTY) executed: {Binary} {Args} | ExitCode={Exit} Duration={Ms}ms",
            Path.GetFileName(binaryPath),
            string.Join(" ", args),
            exitCode,
            sw.ElapsedMilliseconds);

        return exitCode == 0
            ? CliResult.Success(output.ToString(), sw.Elapsed)
            : CliResult.Failure($"Exit code {exitCode}", output.ToString());
    }
    catch (OperationCanceledException)
    {
        return CliResult.Failure("Timeout (PTY)");
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "PTY execution error: {Binary}", Path.GetFileName(binaryPath));
        return CliResult.Failure(ex.Message);
    }
}
```

---

### [ ] Task 4 — Feature Detection Chain (пробовать разные команды)

Описание: для каждого провайдера пробуем несколько вариантов команд, пока не получим успешный ответ.

- [ ] Subtask 4.1: Определить список команд для Claude Code (priority: JSON → text)
- [ ] Subtask 4.2: Определить список команд для Codex CLI (priority: JSON → text)
- [ ] Subtask 4.3: Реализовать `CommandChain` — последовательная попытка команд
- [ ] Subtask 4.4: Кеширование успешной команды (не пробовать все каждый раз)

**Команды для попыток:**

**Claude Code:**
```csharp
var claudeCommands = new[]
{
    new[] { "usage", "--json" },
    new[] { "/usage", "--json" },
    new[] { "usage" },
    new[] { "/usage" }
};
```

**Codex CLI:**
```csharp
var codexCommands = new[]
{
    new[] { "usage", "--json" },
    new[] { "/usage", "--json" },
    new[] { "usage" },
    new[] { "/usage" }
};
```

```csharp
public class CommandChain
{
    private readonly CliRunner _runner;
    private readonly ConcurrentDictionary<string, string[]> _successfulCommands = new();

    public async Task<CliResult?> TryCommandsAsync(
        string binaryPath,
        string[][] commands,
        string cacheKey,
        CancellationToken ct = default)
    {
        // Если есть закешированная успешная команда — пробуем её первой
        if (_successfulCommands.TryGetValue(cacheKey, out var cachedArgs))
        {
            var cachedResult = await _runner.RunAsync(binaryPath, cachedArgs, ct: ct);
            if (cachedResult.Success && !string.IsNullOrWhiteSpace(cachedResult.Output))
                return cachedResult;

            // Кеш устарел — удаляем
            _successfulCommands.TryRemove(cacheKey, out _);
        }

        // Пробуем все команды по очереди
        foreach (var args in commands)
        {
            var result = await _runner.RunAsync(binaryPath, args, ct: ct);
            if (result.Success && !string.IsNullOrWhiteSpace(result.Output))
            {
                _successfulCommands[cacheKey] = args;
                return result;
            }
        }

        // Если обычный capture не сработал — пробуем PTY
        foreach (var args in commands)
        {
            var result = await _runner.RunWithPtyAsync(binaryPath, args, ct: ct);
            if (result.Success && !string.IsNullOrWhiteSpace(result.Output))
            {
                _successfulCommands[cacheKey] = args;
                return result;
            }
        }

        return null; // Все попытки неудачны
    }
}
```

---

### [ ] Task 5 — JSON Parser (приоритетный парсер)

Описание: парсинг JSON-вывода CLI с устойчивостью к вариациям формата.

- [ ] Subtask 5.1: Определить ожидаемую структуру JSON для Claude Code (по референсам)
- [ ] Subtask 5.2: Определить ожидаемую структуру JSON для Codex CLI (по референсам)
- [ ] Subtask 5.3: Реализовать `JsonUsageParser` с fallback-полями
- [ ] Subtask 5.4: Поддержка разных вариантов названий полей (snake_case, camelCase)

```csharp
public class JsonUsageParser
{
    private readonly ILogger<JsonUsageParser> _logger;

    public UsageSnapshot? TryParse(string jsonText, string provider)
    {
        try
        {
            using var doc = JsonDocument.Parse(jsonText);
            var root = doc.RootElement;

            // Пробуем разные варианты структуры
            return provider switch
            {
                "ClaudeCode" => ParseClaudeJson(root),
                "CodexCli" => ParseCodexJson(root),
                _ => null
            };
        }
        catch (JsonException ex)
        {
            _logger.LogWarning("JSON parse error for {Provider}: {Error}", provider, ex.Message);
            return null;
        }
    }

    private UsageSnapshot? ParseClaudeJson(JsonElement root)
    {
        // Примерный формат (подстроить под реальный):
        // {
        //   "session": { "used_pct": 15, "reset_at": "2026-01-19T15:00:00Z" },
        //   "weekly": { "used_pct": 45, "reset_at": "2026-01-24T00:00:00Z" }
        // }

        var session = root.GetProperty("session");
        var weekly = root.GetProperty("weekly");

        return new UsageSnapshot(
            Provider: "ClaudeCode",
            Model: "claude-sonnet-4", // TODO: извлечь из вывода
            Session: new WindowSnapshot(
                UsedPct: NormalizePercent(GetDoubleOrNull(session, "used_pct")),
                UsedTokens: GetIntOrNull(session, "used_tokens"),
                LimitTokens: GetIntOrNull(session, "limit_tokens"),
                ResetAt: GetDateTimeOffsetOrNull(session, "reset_at")
            ),
            Weekly: new WindowSnapshot(
                UsedPct: NormalizePercent(GetDoubleOrNull(weekly, "used_pct")),
                UsedTokens: GetIntOrNull(weekly, "used_tokens"),
                LimitTokens: GetIntOrNull(weekly, "limit_tokens"),
                ResetAt: GetDateTimeOffsetOrNull(weekly, "reset_at")
            ),
            UpdatedAt: DateTimeOffset.UtcNow
        );
    }

    private UsageSnapshot? ParseCodexJson(JsonElement root)
    {
        // TODO: реализовать по фактическому формату Codex CLI
        throw new NotImplementedException("Codex JSON parser");
    }

    // Helper методы для извлечения полей с fallback
    private static double? GetDoubleOrNull(JsonElement el, params string[] names)
    {
        foreach (var name in names)
        {
            if (el.TryGetProperty(name, out var prop) && prop.ValueKind == JsonValueKind.Number)
                return prop.GetDouble();
        }
        return null;
    }

    // Нормализуем проценты к шкале 0..100 (CLI может отдавать 0..1)
    private static double? NormalizePercent(double? value)
    {
        if (!value.HasValue) return null;
        return value.Value <= 1.0 ? value.Value * 100.0 : value.Value;
    }

    private static int? GetIntOrNull(JsonElement el, params string[] names)
    {
        foreach (var name in names)
        {
            if (el.TryGetProperty(name, out var prop) && prop.ValueKind == JsonValueKind.Number)
                return prop.GetInt32();
        }
        return null;
    }

    private static DateTimeOffset? GetDateTimeOffsetOrNull(JsonElement el, params string[] names)
    {
        foreach (var name in names)
        {
            if (el.TryGetProperty(name, out var prop) && prop.ValueKind == JsonValueKind.String)
            {
                if (DateTimeOffset.TryParse(prop.GetString(), out var dt))
                    return dt.ToUniversalTime();
            }
        }
        return null;
    }
}
```

---

### [ ] Task 6 — Text Parser (regex fallback для текстового вывода)

Описание: парсинг текстового вывода CLI с помощью regex, когда JSON недоступен.

- [ ] Subtask 6.1: Определить текстовый формат Claude Code (по реальному выводу)
- [ ] Subtask 6.2: Определить текстовый формат Codex CLI (по реальному выводу)
- [ ] Subtask 6.3: Реализовать `TextUsageParser` с regex-паттернами
- [ ] Subtask 6.4: Поддержка разных форматов времени ("in 3h 20m", "resets at 15:00")

```csharp
public class TextUsageParser
{
    private readonly ILogger<TextUsageParser> _logger;

    // Примерные паттерны (подстроить под реальный вывод)
    private static readonly Regex SessionPctRegex = new(
        @"(?i)\b(session|block)\b.*?(\d{1,3})\s*%",
        RegexOptions.Compiled);

    private static readonly Regex WeeklyPctRegex = new(
        @"(?i)\b(week|weekly)\b.*?(\d{1,3})\s*%",
        RegexOptions.Compiled);

    private static readonly Regex ResetInRegex = new(
        @"(?i)reset\s+in\s+(\d+)h?\s*(\d+)?m?",
        RegexOptions.Compiled);

    public UsageSnapshot? TryParse(string text, string provider)
    {
        try
        {
            var sessionPct = ExtractPercent(SessionPctRegex, text);
            var weeklyPct = ExtractPercent(WeeklyPctRegex, text);
            var resetIn = ExtractResetIn(text);

            if (!sessionPct.HasValue && !weeklyPct.HasValue)
                return null;

            var now = DateTimeOffset.UtcNow;
            var resetAt = resetIn.HasValue ? now.Add(resetIn.Value) : (DateTimeOffset?)null;

            return new UsageSnapshot(
                Provider: provider,
                Model: "unknown", // В текстовом выводе может не быть модели
                Session: new WindowSnapshot(
                    UsedPct: sessionPct,
                    UsedTokens: null,
                    LimitTokens: null,
                    ResetAt: resetAt
                ),
                Weekly: new WindowSnapshot(
                    UsedPct: weeklyPct,
                    UsedTokens: null,
                    LimitTokens: null,
                    ResetAt: null // Weekly reset обычно не указывается в тексте
                ),
                UpdatedAt: now
            );
        }
        catch (Exception ex)
        {
            _logger.LogWarning("Text parse error for {Provider}: {Error}", provider, ex.Message);
            return null;
        }
    }

    private static double? ExtractPercent(Regex regex, string text)
    {
        var match = regex.Match(text);
        if (match.Success && double.TryParse(match.Groups[2].Value, out var pct))
            return pct; // 0..100
        return null;
    }

    private static TimeSpan? ExtractResetIn(string text)
    {
        var match = ResetInRegex.Match(text);
        if (!match.Success) return null;

        var hours = int.Parse(match.Groups[1].Value);
        var minutes = match.Groups[2].Success ? int.Parse(match.Groups[2].Value) : 0;

        return TimeSpan.FromHours(hours) + TimeSpan.FromMinutes(minutes);
    }
}
```

---

### [ ] Task 7 — Normalization к UsageSnapshot

Описание: единая модель данных для всех провайдеров с восстановлением missing полей. **Все проценты нормализуются к шкале 0..100.**

- [ ] Subtask 7.1: Определить `UsageSnapshot` и `WindowSnapshot`
- [ ] Subtask 7.2: Логика восстановления: если есть `UsedPct` и `LimitTokens` → вычислить `UsedTokens`
- [ ] Subtask 7.3: Fallback для unknown моделей: использовать конфиг лимитов
- [ ] Subtask 7.4: Валидация данных (UsedPct в диапазоне 0-100, ResetAt в будущем)

```csharp
public sealed record UsageSnapshot(
    string Provider,
    string Model,
    WindowSnapshot Session,
    WindowSnapshot Weekly,
    DateTimeOffset UpdatedAt
);

public sealed record WindowSnapshot(
    double? UsedPct,        // 0 - 100 (проценты)
    int? UsedTokens,
    int? LimitTokens,
    DateTimeOffset? ResetAt
)
{
    // Восстановление UsedTokens из процентов и лимита
    public int? GetEffectiveUsedTokens()
    {
        if (UsedTokens.HasValue)
            return UsedTokens.Value;

        if (UsedPct.HasValue && LimitTokens.HasValue)
            return (int)(UsedPct.Value / 100.0 * LimitTokens.Value);

        return null;
    }

    // Восстановление UsedPct из токенов и лимита
    public double? GetEffectiveUsedPct()
    {
        if (UsedPct.HasValue)
            return UsedPct.Value;

        if (UsedTokens.HasValue && LimitTokens.HasValue && LimitTokens.Value > 0)
            return (double)UsedTokens.Value / LimitTokens.Value * 100.0;

        return null;
    }
}

public class SnapshotNormalizer
{
    private readonly IConfiguration _config;

    public UsageSnapshot Normalize(UsageSnapshot raw)
    {
        // Получаем лимиты из конфига (если не пришли от CLI)
        var limits = GetLimitsFromConfig(raw.Provider, raw.Model);

        var session = Normalize(raw.Session, limits.Session);
        var weekly = Normalize(raw.Weekly, limits.Weekly);

        return raw with
        {
            Session = session,
            Weekly = weekly
        };
    }

    private WindowSnapshot Normalize(WindowSnapshot window, int? defaultLimit)
    {
        var limit = window.LimitTokens ?? defaultLimit;
        var usedTokens = window.GetEffectiveUsedTokens();
        var usedPct = window.GetEffectiveUsedPct();

        return window with
        {
            LimitTokens = limit,
            UsedTokens = usedTokens,
            UsedPct = usedPct
        };
    }

    private (int? Session, int? Weekly) GetLimitsFromConfig(string provider, string model)
    {
        var section = _config.GetSection($"Limits:{provider}:Models:{model}");
        if (section.Exists())
        {
            return (
                section.GetValue<int?>("5h"),
                section.GetValue<int?>("week")
            );
        }

        // Fallback на default лимиты
        var defaultSection = _config.GetSection($"Limits:{provider}");
        return (
            defaultSection.GetValue<int?>("default5h"),
            defaultSection.GetValue<int?>("defaultWeek")
        );
    }
}
```

**Конфигурация лимитов — иерархия источников:**

> **Приоритет конфигурации (от высшего к низшему):**
> 1. **User config** (`~/.config/usagebar/config.json` на Linux / `%APPDATA%\UsageBar\config.json` на Windows) — переопределения пользователя
> 2. **appsettings.json** (в репозитории) — дефолтные значения, поставляемые с приложением
>
> **Правило:** `appsettings.json` = defaults, user config = override. Приложение загружает оба файла и мержит, user config имеет приоритет.

**Defaults (appsettings.json в репозитории):**
```json
{
  "Limits": {
    "ClaudeCode": {
      "default5h": 500,
      "defaultWeek": 3500,
      "Models": {
        "claude-sonnet-4": { "5h": 500, "week": 3500 },
        "claude-opus-4": { "5h": 300, "week": 2000 }
      }
    },
    "CodexCli": {
      "default5h": 1000,
      "defaultWeek": 5000,
      "Models": {
        "gpt-4.1": { "5h": 1000, "week": 5000 },
        "o3": { "5h": 500, "week": 2500 }
      }
    }
  }
}
```

**User override (config.json вне репозитория):**
```json
{
  "Limits": {
    "ClaudeCode": {
      "Models": {
        "claude-sonnet-4": { "5h": 600, "week": 4000 }
      }
    }
  }
}
```

---

### [ ] Task 8 — SQLite для кеширования snapshots

Описание: хранить последние snapshots для быстрого доступа и работы offline. История (append-only) добавляется в Фазе 3 через `usage_snapshot_history`.

- [ ] Subtask 8.1: Создать таблицу `usage_snapshot` (provider/model/session/weekly/updated_at)
- [ ] Subtask 8.2: Реализовать `SnapshotRepository.SaveAsync(snapshot)`
- [ ] Subtask 8.3: Реализовать `SnapshotRepository.GetLatestAsync(provider?, model?)`
- [ ] Subtask 8.4: TTL для устаревших snapshots (например, старше 10 минут считаются stale)

```sql
CREATE TABLE IF NOT EXISTS usage_snapshot (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  provider TEXT NOT NULL,
  model TEXT NOT NULL,

  -- Session window (5h)
  session_used_pct REAL,
  session_used_tokens INTEGER,
  session_limit_tokens INTEGER,
  session_reset_at TEXT,

  -- Weekly window (7d)
  weekly_used_pct REAL,
  weekly_used_tokens INTEGER,
  weekly_limit_tokens INTEGER,
  weekly_reset_at TEXT,

  updated_at TEXT NOT NULL,

  UNIQUE(provider, model)
);

CREATE INDEX IF NOT EXISTS idx_usage_snapshot_updated
ON usage_snapshot(updated_at);
```

```csharp
public class SnapshotRepository
{
    private readonly string _connectionString;
    private readonly ILogger<SnapshotRepository> _logger;

    public async Task SaveAsync(UsageSnapshot snapshot, CancellationToken ct = default)
    {
        using var conn = new SqliteConnection(_connectionString);
        await conn.OpenAsync(ct);

        var cmd = conn.CreateCommand();
        cmd.CommandText = @"
            INSERT INTO usage_snapshot (
                provider, model,
                session_used_pct, session_used_tokens, session_limit_tokens, session_reset_at,
                weekly_used_pct, weekly_used_tokens, weekly_limit_tokens, weekly_reset_at,
                updated_at
            ) VALUES (
                @provider, @model,
                @s_pct, @s_tokens, @s_limit, @s_reset,
                @w_pct, @w_tokens, @w_limit, @w_reset,
                @updated
            )
            ON CONFLICT(provider, model) DO UPDATE SET
                session_used_pct = excluded.session_used_pct,
                session_used_tokens = excluded.session_used_tokens,
                session_limit_tokens = excluded.session_limit_tokens,
                session_reset_at = excluded.session_reset_at,
                weekly_used_pct = excluded.weekly_used_pct,
                weekly_used_tokens = excluded.weekly_used_tokens,
                weekly_limit_tokens = excluded.weekly_limit_tokens,
                weekly_reset_at = excluded.weekly_reset_at,
                updated_at = excluded.updated_at
        ";

        AddParam(cmd, "@provider", snapshot.Provider);
        AddParam(cmd, "@model", snapshot.Model);

        AddParam(cmd, "@s_pct", snapshot.Session.UsedPct);
        AddParam(cmd, "@s_tokens", snapshot.Session.UsedTokens);
        AddParam(cmd, "@s_limit", snapshot.Session.LimitTokens);
        AddParam(cmd, "@s_reset", snapshot.Session.ResetAt?.ToString("O"));

        AddParam(cmd, "@w_pct", snapshot.Weekly.UsedPct);
        AddParam(cmd, "@w_tokens", snapshot.Weekly.UsedTokens);
        AddParam(cmd, "@w_limit", snapshot.Weekly.LimitTokens);
        AddParam(cmd, "@w_reset", snapshot.Weekly.ResetAt?.ToString("O"));

        AddParam(cmd, "@updated", snapshot.UpdatedAt.ToString("O"));

        await cmd.ExecuteNonQueryAsync(ct);

        _logger.LogInformation(
            "Snapshot saved: {Provider}/{Model} Session={SessionPct:F0}% Weekly={WeeklyPct:F0}%",
            snapshot.Provider,
            snapshot.Model,
            snapshot.Session.GetEffectiveUsedPct() ?? 0,
            snapshot.Weekly.GetEffectiveUsedPct() ?? 0);
    }

    public async Task<IReadOnlyList<UsageSnapshot>> GetLatestAsync(
        string? provider = null,
        string? model = null,
        CancellationToken ct = default)
    {
        using var conn = new SqliteConnection(_connectionString);
        await conn.OpenAsync(ct);

        var cmd = conn.CreateCommand();
        var sql = "SELECT * FROM usage_snapshot WHERE 1=1";

        if (provider != null)
        {
            sql += " AND provider = @provider";
            cmd.Parameters.AddWithValue("@provider", provider);
        }

        if (model != null)
        {
            sql += " AND model = @model";
            cmd.Parameters.AddWithValue("@model", model);
        }

        sql += " ORDER BY updated_at DESC";
        cmd.CommandText = sql;

        var results = new List<UsageSnapshot>();
        using var reader = await cmd.ExecuteReaderAsync(ct);

        while (await reader.ReadAsync(ct))
        {
            results.Add(new UsageSnapshot(
                Provider: reader.GetString(reader.GetOrdinal("provider")),
                Model: reader.GetString(reader.GetOrdinal("model")),
                Session: new WindowSnapshot(
                    UsedPct: GetNullableDouble(reader, "session_used_pct"),
                    UsedTokens: GetNullableInt(reader, "session_used_tokens"),
                    LimitTokens: GetNullableInt(reader, "session_limit_tokens"),
                    ResetAt: GetNullableDateTimeOffset(reader, "session_reset_at")
                ),
                Weekly: new WindowSnapshot(
                    UsedPct: GetNullableDouble(reader, "weekly_used_pct"),
                    UsedTokens: GetNullableInt(reader, "weekly_used_tokens"),
                    LimitTokens: GetNullableInt(reader, "weekly_limit_tokens"),
                    ResetAt: GetNullableDateTimeOffset(reader, "weekly_reset_at")
                ),
                UpdatedAt: DateTimeOffset.Parse(reader.GetString(reader.GetOrdinal("updated_at")))
            ));
        }

        return results;
    }

    private static void AddParam(SqliteCommand cmd, string name, object? value)
    {
        cmd.Parameters.AddWithValue(name, value ?? DBNull.Value);
    }

    private static double? GetNullableDouble(SqliteDataReader reader, string column)
    {
        var ordinal = reader.GetOrdinal(column);
        return reader.IsDBNull(ordinal) ? null : reader.GetDouble(ordinal);
    }

    private static int? GetNullableInt(SqliteDataReader reader, string column)
    {
        var ordinal = reader.GetOrdinal(column);
        return reader.IsDBNull(ordinal) ? null : reader.GetInt32(ordinal);
    }

    private static DateTimeOffset? GetNullableDateTimeOffset(SqliteDataReader reader, string column)
    {
        var ordinal = reader.GetOrdinal(column);
        if (reader.IsDBNull(ordinal)) return null;
        var str = reader.GetString(ordinal);
        return DateTimeOffset.Parse(str);
    }
}
```

---

### [ ] Task 9 — Polling Service + manual refresh с debounce

Описание: фоновое обновление usage через CLI с адаптивным интервалом и защитой от спама.

- [ ] Subtask 9.1: `PollingService` с адаптивным интервалом (30-300s)
- [ ] Subtask 9.2: Manual refresh через `POST /api/refresh` с debounce 10s
- [ ] Subtask 9.3: Exponential backoff при ошибках CLI (1min → 2min → 5min)
- [ ] Subtask 9.4: Кеширование последнего успешного snapshot для offline работы

```csharp
public class PollingService : BackgroundService
{
    private readonly ILogger<PollingService> _logger;
    private readonly CommandChain _commandChain;
    private readonly JsonUsageParser _jsonParser;
    private readonly TextUsageParser _textParser;
    private readonly SnapshotNormalizer _normalizer;
    private readonly SnapshotRepository _repository;
    private readonly SemaphoreSlim _refreshGate = new(1, 1);

    private TimeSpan _currentInterval = TimeSpan.FromSeconds(60);
    private int _consecutiveErrors = 0;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Polling service started");

        while (!stoppingToken.IsCancellationRequested)
        {
            await Task.Delay(_currentInterval, stoppingToken);
            await RefreshAsync(stoppingToken);
        }
    }

    public async Task RefreshAsync(CancellationToken ct = default)
    {
        // Debouncing: если уже выполняется refresh — пропускаем
        if (!await _refreshGate.WaitAsync(0, ct))
        {
            _logger.LogDebug("Refresh already in progress, skipping");
            return;
        }

        try
        {
            await RefreshAllProvidersAsync(ct);

            // Успешный refresh — сброс backoff
            _consecutiveErrors = 0;
            _currentInterval = TimeSpan.FromSeconds(60);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Polling refresh failed");

            // Exponential backoff при ошибках
            _consecutiveErrors++;
            _currentInterval = _consecutiveErrors switch
            {
                1 => TimeSpan.FromMinutes(1),
                2 => TimeSpan.FromMinutes(2),
                _ => TimeSpan.FromMinutes(5)
            };

            _logger.LogWarning(
                "Next poll in {Minutes} minutes (errors: {Count})",
                _currentInterval.TotalMinutes,
                _consecutiveErrors);
        }
        finally
        {
            _refreshGate.Release();
        }
    }

    private async Task RefreshAllProvidersAsync(CancellationToken ct)
    {
        // Claude Code
        var claudePath = BinaryDiscovery.FindInPath("claude");
        if (claudePath != null)
        {
            var snapshot = await FetchProviderUsageAsync("ClaudeCode", claudePath, ClaudeCommands, ct);
            if (snapshot != null)
                await _repository.SaveAsync(snapshot, ct);
        }

        // Codex CLI
        var codexPath = BinaryDiscovery.FindInPath("codex");
        if (codexPath != null)
        {
            var snapshot = await FetchProviderUsageAsync("CodexCli", codexPath, CodexCommands, ct);
            if (snapshot != null)
                await _repository.SaveAsync(snapshot, ct);
        }
    }

    private async Task<UsageSnapshot?> FetchProviderUsageAsync(
        string provider,
        string binaryPath,
        string[][] commands,
        CancellationToken ct)
    {
        var result = await _commandChain.TryCommandsAsync(
            binaryPath,
            commands,
            cacheKey: provider,
            ct);

        if (result == null || !result.Success)
        {
            _logger.LogWarning("Failed to get usage from {Provider}", provider);
            return null;
        }

        // Пробуем парсить как JSON
        var snapshot = _jsonParser.TryParse(result.Output, provider);

        // Fallback на текстовый парсер
        if (snapshot == null)
        {
            snapshot = _textParser.TryParse(result.Output, provider);
        }

        if (snapshot == null)
        {
            _logger.LogWarning("Failed to parse usage output from {Provider}", provider);
            return null;
        }

        // Нормализация (восстановление missing полей)
        return _normalizer.Normalize(snapshot);
    }

    private static readonly string[][] ClaudeCommands = new[]
    {
        new[] { "usage", "--json" },
        new[] { "/usage", "--json" },
        new[] { "usage" },
        new[] { "/usage" }
    };

    private static readonly string[][] CodexCommands = new[]
    {
        new[] { "usage", "--json" },
        new[] { "/usage", "--json" },
        new[] { "usage" },
        new[] { "/usage" }
    };
}
```

---

### [ ] Task 10 — CLI Commands Integration (status/refresh используют те же провайдеры)

Описание: CLI-команды `usagebar status/refresh` используют ту же логику, что и API.

- [ ] Subtask 10.1: `status` читает последние snapshots из SQLite
- [ ] Subtask 10.2: `status --json` выводит строгий JSON (без лишнего текста)
- [ ] Subtask 10.3: `refresh` триггерит `PollingService.RefreshAsync()` и возвращает результат
- [ ] Subtask 10.4: Человекочитаемый вывод `status` с таблицей и цветами

```csharp
// Program.cs (CLI mode)
if (args.Contains("status"))
{
    var jsonMode = args.Contains("--json");
    var repository = serviceProvider.GetRequiredService<SnapshotRepository>();
    var snapshots = await repository.GetLatestAsync();

    if (jsonMode)
    {
        // Строгий JSON без лишнего текста
        var dto = new StatusResponse(
            UpdatedAt: snapshots.MaxBy(s => s.UpdatedAt)?.UpdatedAt ?? DateTimeOffset.UtcNow,
            Status: "ok",
            Models: snapshots.Select(s => new ModelUsageDto(
                Provider: s.Provider,
                Model: s.Model,
                Window5h: new WindowDto(
                    Used: s.Session.GetEffectiveUsedTokens() ?? 0,
                    Limit: s.Session.LimitTokens ?? 0,
                    UsedPct: s.Session.GetEffectiveUsedPct() ?? 0,
                    ResetAt: s.Session.ResetAt
                ),
                WindowWeek: new WindowDto(
                    Used: s.Weekly.GetEffectiveUsedTokens() ?? 0,
                    Limit: s.Weekly.LimitTokens ?? 0,
                    UsedPct: s.Weekly.GetEffectiveUsedPct() ?? 0,
                    ResetAt: s.Weekly.ResetAt
                )
            )).ToList()
        );

        Console.WriteLine(JsonSerializer.Serialize(dto, new JsonSerializerOptions
        {
            WriteIndented = false,
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        }));
    }
    else
    {
        // Человекочитаемая таблица
        Console.WriteLine("UsageBar Status");
        Console.WriteLine("═══════════════════════════════════════════════════════════");
        Console.WriteLine($"{"Provider/Model",-30} {"5h Usage",-20} {"Weekly Usage",-20}");
        Console.WriteLine("───────────────────────────────────────────────────────────");

        foreach (var s in snapshots)
        {
            var sessionPct = s.Session.GetEffectiveUsedPct();
            var weeklyPct = s.Weekly.GetEffectiveUsedPct();

            var session5h = sessionPct.HasValue
                ? $"{sessionPct.Value:0}% ({s.Session.GetEffectiveUsedTokens()}/{s.Session.LimitTokens})"
                : "N/A";

            var weeklyUsage = weeklyPct.HasValue
                ? $"{weeklyPct.Value:0}% ({s.Weekly.GetEffectiveUsedTokens()}/{s.Weekly.LimitTokens})"
                : "N/A";

            Console.WriteLine($"{s.Provider}/{s.Model,-20} {session5h,-20} {weeklyUsage,-20}");

            if (s.Session.ResetAt.HasValue)
            {
                var resetIn = s.Session.ResetAt.Value - DateTimeOffset.UtcNow;
                Console.WriteLine($"  → Session resets in {resetIn.Hours}h {resetIn.Minutes}m");
            }
        }

        Console.WriteLine("═══════════════════════════════════════════════════════════");
        var lastUpdate = snapshots.MaxBy(s => s.UpdatedAt)?.UpdatedAt;
        if (lastUpdate.HasValue)
        {
            var age = DateTimeOffset.UtcNow - lastUpdate.Value;
            Console.WriteLine($"Last updated: {age.TotalSeconds:F0}s ago");
        }
    }

    return 0;
}

if (args.Contains("refresh"))
{
    var pollingService = serviceProvider.GetRequiredService<PollingService>();
    Console.WriteLine("Refreshing usage data...");

    await pollingService.RefreshAsync();

    Console.WriteLine("✓ Refresh complete");
    return 0;
}
```

---

### [ ] Task 11 — Tests (моки CLI вывода, парсеры, timeouts)

Описание: unit-тесты для всех парсеров и логики обработки CLI.

- [ ] Subtask 11.1: Фикстуры CLI вывода (JSON + text для обоих провайдеров)
- [ ] Subtask 11.2: Тесты `JsonUsageParser` (валидный + битый JSON + missing поля)
- [ ] Subtask 11.3: Тесты `TextUsageParser` (разные форматы, edge cases)
- [ ] Subtask 11.4: Тесты `SnapshotNormalizer` (восстановление токенов из процентов)
- [ ] Subtask 11.5: Тесты `CommandChain` (моки CliRunner, кеширование успешной команды)
- [ ] Subtask 11.6: Тесты timeout и exponential backoff

```csharp
[TestFixture]
public class JsonUsageParserTests
{
    private JsonUsageParser _parser = null!;

    [SetUp]
    public void Setup()
    {
        var logger = new NullLogger<JsonUsageParser>();
        _parser = new JsonUsageParser(logger);
    }

    [Test]
    public void TryParse_ValidClaudeJson_ReturnsSnapshot()
    {
        var json = """
        {
          "session": {
            "used_pct": 15,
            "limit_tokens": 500,
            "reset_at": "2026-01-19T15:00:00Z"
          },
          "weekly": {
            "used_pct": 45,
            "limit_tokens": 3500,
            "reset_at": "2026-01-24T00:00:00Z"
          }
        }
        """;

        var snapshot = _parser.TryParse(json, "ClaudeCode");

        Assert.That(snapshot, Is.Not.Null);
        Assert.That(snapshot!.Provider, Is.EqualTo("ClaudeCode"));
        Assert.That(snapshot.Session.UsedPct, Is.EqualTo(15));
        Assert.That(snapshot.Session.LimitTokens, Is.EqualTo(500));
        Assert.That(snapshot.Weekly.UsedPct, Is.EqualTo(45));
    }

    [Test]
    public void TryParse_InvalidJson_ReturnsNull()
    {
        var json = "{ invalid json }";

        var snapshot = _parser.TryParse(json, "ClaudeCode");

        Assert.That(snapshot, Is.Null);
    }

    [Test]
    public void TryParse_MissingFields_HandlesGracefully()
    {
        var json = """
        {
          "session": {
            "used_pct": 15
          }
        }
        """;

        var snapshot = _parser.TryParse(json, "ClaudeCode");

        Assert.That(snapshot, Is.Not.Null);
        Assert.That(snapshot!.Session.UsedPct, Is.EqualTo(15));
        Assert.That(snapshot.Session.LimitTokens, Is.Null);
        Assert.That(snapshot.Session.ResetAt, Is.Null);
    }

    [TestCase(0.15, 15.0, Description = "Decimal 0..1 converts to percent")]
    [TestCase(0.0, 0.0, Description = "Zero stays zero")]
    [TestCase(1.0, 100.0, Description = "1.0 converts to 100%")]
    [TestCase(15.0, 15.0, Description = "Already percent stays unchanged")]
    [TestCase(100.0, 100.0, Description = "100% stays unchanged")]
    [TestCase(null, null, Description = "Null stays null")]
    public void NormalizePercent_ConvertsCorrectly(double? input, double? expected)
    {
        // NormalizePercent is private, test via TryParse with crafted JSON
        var json = input.HasValue
            ? $$"""{ "session": { "used_pct": {{input.Value}} } }"""
            : """{ "session": { } }""";

        var snapshot = _parser.TryParse(json, "ClaudeCode");

        if (expected.HasValue)
        {
            Assert.That(snapshot, Is.Not.Null);
            Assert.That(snapshot!.Session.UsedPct, Is.EqualTo(expected.Value).Within(0.01));
        }
        else
        {
            Assert.That(snapshot?.Session.UsedPct, Is.Null);
        }
    }
}

[TestFixture]
public class TextUsageParserTests
{
    private TextUsageParser _parser = null!;

    [SetUp]
    public void Setup()
    {
        var logger = new NullLogger<TextUsageParser>();
        _parser = new TextUsageParser(logger);
    }

    [Test]
    public void TryParse_SessionPercent_ExtractsCorrectly()
    {
        var text = "Session: 15% used (resets in 3h 20m)";

        var snapshot = _parser.TryParse(text, "ClaudeCode");

        Assert.That(snapshot, Is.Not.Null);
        Assert.That(snapshot!.Session.UsedPct, Is.EqualTo(15));
        Assert.That(snapshot.Session.ResetAt, Is.Not.Null);

        var resetIn = snapshot.Session.ResetAt!.Value - DateTimeOffset.UtcNow;
        Assert.That(resetIn.TotalHours, Is.EqualTo(3).Within(0.1));
    }

    [Test]
    public void TryParse_NoMatchingPattern_ReturnsNull()
    {
        var text = "Some random text without usage info";

        var snapshot = _parser.TryParse(text, "ClaudeCode");

        Assert.That(snapshot, Is.Null);
    }
}

[TestFixture]
public class SnapshotNormalizerTests
{
    [Test]
    public void Normalize_RestoresUsedTokensFromPercent()
    {
        var config = new ConfigurationBuilder()
            .AddInMemoryCollection(new Dictionary<string, string?>
            {
                ["Limits:ClaudeCode:default5h"] = "500"
            })
            .Build();

        var normalizer = new SnapshotNormalizer(config);

        var raw = new UsageSnapshot(
            Provider: "ClaudeCode",
            Model: "claude-sonnet-4",
            Session: new WindowSnapshot(
                UsedPct: 15,
                UsedTokens: null,
                LimitTokens: 500,
                ResetAt: null
            ),
            Weekly: new WindowSnapshot(null, null, null, null),
            UpdatedAt: DateTimeOffset.UtcNow
        );

        var normalized = normalizer.Normalize(raw);

        Assert.That(normalized.Session.GetEffectiveUsedTokens(), Is.EqualTo(75)); // 15% * 500
    }
}
```

---

### [ ] Task 12 — Doctor Command (базовая диагностика binaries и окружения)

Описание: команда `usagebar doctor` для проверки доступности CLI и диагностики проблем. Это **базовая версия** doctor для MVP — проверяет только CLI-провайдеры и базовое окружение.

> **Связь с Фазой 8:** расширенная версия doctor (Task 6 в Фазе 8) добавляет проверки auth-состояний для провайдеров с токенами (Cursor, Gemini), проверку tray/DE fallback и другие диагностики.

- [ ] Subtask 12.1: Проверка наличия `claude` и `codex` в PATH
- [ ] Subtask 12.2: Проверка версий CLI
- [ ] Subtask 12.3: Тестовый запуск команд (с таймаутом)
- [ ] Subtask 12.4: Рекомендации по исправлению проблем

```csharp
// Program.cs (CLI mode)
if (args.Contains("doctor"))
{
    Console.WriteLine("UsageBar Doctor - Environment Diagnostics");
    Console.WriteLine("═════════════════════════════════════════");
    Console.WriteLine();

    var allOk = true;

    // Claude Code
    Console.WriteLine("Claude Code CLI:");
    var claudePath = BinaryDiscovery.FindInPath("claude");
    if (claudePath != null)
    {
        Console.WriteLine($"  [✓] Binary found: {claudePath}");

        var version = await BinaryDiscovery.GetVersionAsync(claudePath);
        if (version != null)
        {
            Console.WriteLine($"  [✓] Version: {version}");
        }
        else
        {
            Console.WriteLine("  [!] Could not determine version");
        }

        // Тестовый запуск
        var runner = new CliRunner(NullLogger<CliRunner>.Instance);
        var result = await runner.RunAsync(claudePath, new[] { "--help" }, TimeSpan.FromSeconds(2));
        if (result.Success)
        {
            Console.WriteLine("  [✓] CLI execution works");
        }
        else
        {
            Console.WriteLine($"  [✗] CLI execution failed: {result.Error}");
            allOk = false;
        }
    }
    else
    {
        Console.WriteLine("  [✗] Binary not found in PATH");
        Console.WriteLine("  → Install Claude Code CLI: https://claude.com/code");
        allOk = false;
    }
    Console.WriteLine();

    // Codex CLI
    Console.WriteLine("Codex CLI:");
    var codexPath = BinaryDiscovery.FindInPath("codex");
    if (codexPath != null)
    {
        Console.WriteLine($"  [✓] Binary found: {codexPath}");

        var version = await BinaryDiscovery.GetVersionAsync(codexPath);
        if (version != null)
        {
            Console.WriteLine($"  [✓] Version: {version}");
        }

        var runner = new CliRunner(NullLogger<CliRunner>.Instance);
        var result = await runner.RunAsync(codexPath, new[] { "--help" }, TimeSpan.FromSeconds(2));
        if (result.Success)
        {
            Console.WriteLine("  [✓] CLI execution works");
        }
        else
        {
            Console.WriteLine($"  [✗] CLI execution failed: {result.Error}");
            allOk = false;
        }
    }
    else
    {
        Console.WriteLine("  [✗] Binary not found in PATH");
        Console.WriteLine("  → Install Codex CLI (if needed)");
        // Не критично для работы приложения
    }
    Console.WriteLine();

    // Database
    Console.WriteLine("Database:");
    var dbPath = AppPaths.GetDatabasePath();
    Console.WriteLine($"  [✓] Path: {dbPath}");
    if (File.Exists(dbPath))
    {
        var size = new FileInfo(dbPath).Length;
        Console.WriteLine($"  [✓] Size: {size} bytes");
    }
    else
    {
        Console.WriteLine("  [i] Database will be created on first run");
    }
    Console.WriteLine();

    // Permissions
    if (!RuntimeInformation.IsOSPlatform(OSPlatform.Windows))
    {
        Console.WriteLine("Permissions:");
        var dataDir = AppPaths.GetDataDirectory();
        if (Directory.Exists(dataDir))
        {
            var mode = File.GetUnixFileMode(dataDir);
            Console.WriteLine($"  [✓] Data directory: {dataDir}");
            Console.WriteLine($"  [✓] Permissions: {mode}");
        }
        Console.WriteLine();
    }

    Console.WriteLine("═════════════════════════════════════════");
    if (allOk)
    {
        Console.WriteLine("✓ All checks passed");
        return 0;
    }
    else
    {
        Console.WriteLine("✗ Some checks failed - see messages above");
        return 1;
    }
}
```

---

## Изменения относительно исходной версии

### Удалено (JSONL-подход):
1. ❌ Task 1: JSONL Parser
2. ❌ Task 2: UsageEvent + таблицы событий
3. ❌ Task 3: Claude Code JSONL парсинг
4. ❌ Task 4: Codex CLI JSONL парсинг
5. ❌ Task 6: Rolling windows на основе событий
6. ❌ Task 8: Batch import логов
7. ❌ log_cursor таблица
8. ❌ FileShare.ReadWrite для активных логов
9. ❌ Инкрементальный импорт по cursor
10. ❌ Discovery путей к JSONL файлам

### Добавлено (CLI-подход):
1. ✅ Binary Discovery (поиск в PATH)
2. ✅ CLI Runner с таймаутом и безопасностью
3. ✅ PTY Fallback для TTY-aware CLI
4. ✅ Feature Detection Chain (цепочка команд)
5. ✅ JSON Parser (приоритетный)
6. ✅ Text Parser (regex fallback)
7. ✅ Normalization к UsageSnapshot
8. ✅ SQLite для кеширования snapshots (не событий)
9. ✅ Polling с exponential backoff
10. ✅ Doctor Command для диагностики

### Сохранено (общие части):
- ✅ Единый интерфейс `IUsageProvider`
- ✅ Конфигурация лимитов
- ✅ CLI команды `status/refresh` с `--json`
- ✅ Unit-тесты
- ✅ Документация

### Ключевые отличия в архитектуре:

| Аспект | JSONL-подход (старый) | CLI-подход (новый) |
|--------|----------------------|-------------------|
| Источник данных | Файлы `~/.claude/logs/*.jsonl` | CLI команды `claude usage` |
| Аутентификация | Не требуется | Предполагается через CLI |
| Хранение | События (детальные) | Snapshots (агрегированные) |
| Обновление | Инкрементальный парсинг | Периодический опрос CLI |
| Rolling windows | Вычисление по событиям | Предоставляется CLI |
| Offline работа | Полная история в SQLite | Последний snapshot в SQLite |
| Расширяемость | Добавить парсер JSONL | Добавить команды CLI |

---

## Критичные замечания для реализации

### 1. Форматы вывода CLI неизвестны
**Текущая проблема:** Нет информации о фактическом выводе `claude usage` и `codex usage`.

**Решение:**
- В Subtask 5.1/5.2 и 6.1/6.2 явно указать: нужно исследовать реальный вывод CLI
- Создать фикстуры с реальными примерами после исследования
- Парсеры должны быть легко адаптируемыми

### 2. CLI могут не иметь `usage` команды
**Текущая проблема:** Возможно, у CLI нет команды `usage` вообще.

**Решение:**
- Команда `doctor` должна показывать это
- В UI отображать статус "CLI не поддерживает usage" с инструкцией
- Предусмотреть fallback на будущие источники (в v1.1+)

### 3. PTY библиотека для .NET
**Текущая проблема:** `Pty.Net` может не подходить или быть устаревшей.

**Альтернативы:**
- `PseudoConsole` (Windows ConPTY API)
- `System.Diagnostics.Process` с переменными окружения `TERM=xterm`
- Native P/Invoke для Unix PTY

### 4. Безопасность логов
**Важно:** CLI может выводить чувствительные данные (токены, API keys).

**Правило:** Логировать только metadata (exit code, duration), НЕ полный вывод.

### 5. Версионирование CLI
**Проблема:** Формат вывода может меняться между версиями CLI.

**Решение:**
- Хранить версию CLI в диагностике
- При обновлении CLI логировать warning о возможных изменениях формата
- Graceful degradation: если парсинг не удался — показывать последний успешный snapshot

---

## Диагностика и отладка

При проблемах с парсингом CLI:

1. **Проверить наличие CLI:**
   ```bash
   usagebar doctor
   ```

2. **Вручную запустить CLI:**
   ```bash
   claude usage --json
   codex usage --json
   ```

3. **Проверить логи NLog:**
   ```bash
   cat ~/.config/usagebar/logs/$(date +%Y-%m-%d).log   # Linux
   type %APPDATA%\UsageBar\logs\%date:~-4%-%date:~3,2%-%date:~0,2%.log  # Windows
   ```

4. **Проверить кеш SQLite:**
   ```bash
   sqlite3 ~/.config/usagebar/usagebar.db "SELECT * FROM usage_snapshot;"
   ```

---

## Миграция с JSONL на CLI (для будущего)

Если в будущем понадобится добавить JSONL-парсинг как дополнительный источник:

1. JSONL-провайдеры реализуют тот же `IUsageProvider`
2. Polling Service опрашивает и CLI, и JSONL
3. Priority: CLI (актуальнее) > JSONL (историчность)
4. Конфигурация: включать/отключать источники независимо

**Но для MVP:** только CLI, JSONL — вне scope.

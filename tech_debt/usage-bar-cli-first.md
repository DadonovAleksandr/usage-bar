# usage-bar: CLI-first сбор usage (Claude Code + Codex CLI)

Этот документ описывает выбранный **основной способ** получения usage: **запуск CLI-команд** (`claude` / `codex`) и парсинг вывода (JSON приоритетно, затем PTY/text fallback).  
Подходит для сценария **без прямой аутентификации в приложении** (без API keys / web API): предполагается, что пользователь уже авторизован в самих CLI.

---

## 1) Готовый промпт для реализации (копируй в Codex/Claude/Cursor)

**Задача:** реализовать получение usage для Claude Code и Codex CLI через запуск CLI-команд (основной метод).

**Контекст:**
Мы делаем tray/menubar приложение `usage-bar`. Нужны текущие значения использования:
- **“5-часовое окно”** (session / block): сколько потрачено в текущем 5h-окне и когда reset.
- **“недельное окно”** (weekly): сколько потрачено за неделю и когда weekly reset (если CLI это отдаёт).
Также хотим данные для графиков: time-series (день/неделя) и breakdown по моделям (если доступно).

**Ключевое требование:**
Основной источник — CLI команды. Без прямой аутентификации в приложении:
- приложение **не хранит API keys**
- приложение **не ходит** в web API
- предполагаем, что пользователь уже “залогиен” в самих CLI (claude/codex), и CLI могут отдавать usage.

### Подход

1) **Discover binaries**
- найти `claude` и `codex` в `PATH` (кроссплатформенно);
- определить версии (`--version`) для диагностики.

2) **Feature detection**
- попытаться получить **machine-readable output** (JSON), если поддерживается;
- стратегия: пробуем по очереди несколько вариантов команд, пока не получим успешный ответ;
- если JSON недоступен — используем **PTY** (псевдо-tty) и парсим текстовый вывод.

3) **Normalization**
- привести результат к единой структуре `UsageSnapshot`:
  - `provider`: `"claude"` | `"codex"`
  - `session`: `{ start, end/resetAt, usedTokens?, usedPct?, limitTokens?, byModel? }`
  - `weekly`:  `{ start, end/resetAt, usedTokens?, usedPct?, limitTokens?, byModel? }`
  - `updatedAt`
- Важно: если CLI не отдаёт токены, но отдаёт проценты и лимит — восстановить `usedTokens = pct * limit`.
  Если лимит не известен — оставлять `usedTokens = null`, показывать проценты.

4) **Polling + cache**
- периодически (например, раз в **30–60 сек**) обновлять usage;
- таймаут на команду (например, **2–5 сек**);
- backoff при ошибках (например, 1 мин, 2 мин, 5 мин);
- кешировать последний успешный snapshot.

5) **Графики**
- если CLI отдаёт “историю” (массив daily/weekly points) — сохранять и рисовать;
- если истории нет — строить графики из “снимков” (poll snapshots):
  - хранить в SQLite/JSON: `timestamp -> session_usedPct/session_usedTokens + weekly_...`
  - график: линия по времени (последние 7 дней), агрегация по часу/дню.
- Не вычислять “5h блок” самим, если CLI отдаёт `resetAt/startAt`.
  Если отдаёт только “reset in X” — восстановить `resetAt = now + X`.

### Команды для попыток (примерный список; реализовать как цепочку попыток)

Claude:
- `["claude", "/usage", "--json"]`
- `["claude", "usage", "--json"]`
- `["claude", "/usage"]`
- `["claude", "usage"]`

Codex:
- `["codex", "usage", "--json"]`
- `["codex", "/usage", "--json"]`
- `["codex", "usage"]`
- `["codex", "/usage"]`

### Security/quality
- **НЕ** использовать shell-строки (никаких `sh -c ...`), только массив аргументов — защита от инъекций.
- Логи приложения не должны содержать полные ответы CLI (могут быть чувствительные детали). Логировать только: exit code, длительность, truncated output при debug.
- На Windows учесть `.exe`, кодировки, и что PTY может понадобиться чаще.

### Реализация (Tauri 2 / Rust backend)
Создать модуль `src-tauri/src/usage/cli_provider.rs`:
- `struct CliRunner { timeout, env_overrides }`
- `fn find_binary(name) -> Option<PathBuf>`
- `async fn run_capture(path, args) -> Result<String>`
- `fn run_pty(path, args) -> Result<String>` (если обычный capture не даёт нужного вывода)
- `fn parse_usage_json(text) -> Result<UsageSnapshotPart>`
- `fn parse_usage_text(text) -> Result<UsageSnapshotPart>` (regex/парсер)

Экспортировать Tauri command:
- `#[tauri::command] async fn get_usage_snapshot() -> Result<UsageSnapshot, String>`

### Acceptance criteria
- На машине с установленными `claude/codex` приложение показывает session usage и reset time (где возможно).
- Если JSON поддерживается — используется JSON путь.
- Если JSON нет — успешно парсит текст (минимум проценты + reset).
- Не падает при ошибках CLI: отображает “unknown” + last_updated + reason.
- Работает Win/Mac/Linux.

---

## 2) Примеры кода (Rust / Tauri)

> Примечание: форматы JSON/текста нужно подстроить под **реальный** вывод ваших версий CLI.  
> Код ниже даёт каркас: запуск процесса, PTY fallback, цепочка попыток, парсинг.

### 2.1 Без PTY: безопасный запуск процесса с таймаутом

```rust
use std::path::PathBuf;
use tokio::process::Command;
use tokio::time::{timeout, Duration};

pub async fn run_capture(bin: &PathBuf, args: &[&str], timeout_ms: u64) -> anyhow::Result<String> {
    let mut cmd = Command::new(bin);
    cmd.args(args);
    cmd.stdin(std::process::Stdio::null());
    cmd.stdout(std::process::Stdio::piped());
    cmd.stderr(std::process::Stdio::piped());

    let out = timeout(Duration::from_millis(timeout_ms), cmd.output()).await??;

    // Иногда нужный текст может быть в stderr — склеим аккуратно.
    let mut s = String::new();
    s.push_str(&String::from_utf8_lossy(&out.stdout));
    if s.trim().is_empty() {
        s.push_str(&String::from_utf8_lossy(&out.stderr));
    }

    if !out.status.success() {
        anyhow::bail!("CLI failed: exit={} output={}", out.status, s.trim());
    }
    Ok(s)
}
```

### 2.2 PTY-вариант (если CLI меняет вывод без TTY)

Зависимость: `portable-pty`

```rust
use anyhow::Context;
use portable_pty::{native_pty_system, CommandBuilder, PtySize};
use std::io::Read;
use std::path::PathBuf;
use std::time::{Duration, Instant};

pub fn run_pty(bin: &PathBuf, args: &[&str], timeout_ms: u64) -> anyhow::Result<String> {
    let pty_system = native_pty_system();
    let pair = pty_system
        .openpty(PtySize { rows: 24, cols: 120, pixel_width: 0, pixel_height: 0 })
        .context("openpty")?;

    let mut cmd = CommandBuilder::new(bin);
    for a in args {
        cmd.arg(a);
    }

    let mut child = pair.slave.spawn_command(cmd).context("spawn_command")?;
    drop(pair.slave);

    let mut reader = pair.master.try_clone_reader().context("clone_reader")?;
    let start = Instant::now();
    let mut buf = Vec::new();

    while start.elapsed() < Duration::from_millis(timeout_ms) {
        let mut tmp = [0u8; 4096];
        match reader.read(&mut tmp) {
            Ok(0) => break,
            Ok(n) => buf.extend_from_slice(&tmp[..n]),
            Err(_) => std::thread::sleep(Duration::from_millis(30)),
        }
    }

    // best-effort: если ещё жив — убить
    let _ = child.kill();

    Ok(String::from_utf8_lossy(&buf).to_string())
}
```

### 2.3 “Цепочка попыток”: сначала JSON, потом text+PTY

```rust
async fn probe_usage(bin: &PathBuf) -> anyhow::Result<String> {
    let tries: Vec<Vec<&str>> = vec![
        vec!["/usage", "--json"],
        vec!["usage", "--json"],
        vec!["/usage"],
        vec!["usage"],
    ];

    // 1) обычный capture
    for t in &tries {
        if let Ok(s) = run_capture(bin, t, 2500).await {
            if !s.trim().is_empty() { return Ok(s); }
        }
    }

    // 2) PTY fallback
    for t in &tries {
        let s = run_pty(bin, t, 3000)?;
        if !s.trim().is_empty() { return Ok(s); }
    }

    anyhow::bail!("No usage output from CLI")
}
```

### 2.4 Парсинг: сначала JSON, иначе regex по тексту (пример)

```rust
use regex::Regex;
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct UsageJson {
    // подстроить под реальный формат, который вернёт CLI
    session_used_pct: Option<f64>,
    session_reset_at: Option<String>,
    weekly_used_pct: Option<f64>,
    weekly_reset_at: Option<String>,
}

fn parse_usage_any(text: &str) -> anyhow::Result<(Option<f64>, Option<String>)> {
    // 1) JSON
    if let Ok(j) = serde_json::from_str::<UsageJson>(text) {
        return Ok((j.session_used_pct, j.session_reset_at));
    }

    // 2) Text regex (примерный, под реальный вывод подстроить)
    // Например: "Session: 12% used (resets in 3h 20m)" или "Session usage 12%"
    let re_pct = Regex::new(r"(?i)\b(session|block)\b.*?(\d{1,3})\s*%").unwrap();
    let pct = re_pct.captures(text)
        .and_then(|c| c.get(2))
        .and_then(|m| m.as_str().parse::<f64>().ok());

    Ok((pct, None))
}
```

---

## 3) Важная деталь: токены vs проценты в 5h/weekly

CLI может отдавать:
- **проценты** (`used %`) и **время до reset** — тогда токены могут быть **неизвестны** без лимита;
- **токены** (`used tokens`) напрямую — идеально;
- **лимит** (`token limit`) — тогда можно восстановить: `usedTokens = usedPct * limitTokens`.

Рекомендация UI:
- если нет `usedTokens`, показывать **% + reset time**;
- если появился `limitTokens`, можно дорисовать `usedTokens` вычислением.

---

## 4) Что дальше (рекомендуемые шаги)

1) Реализовать `find_binary("claude")`, `find_binary("codex")` и страницу диагностики “CLI found / version / last error”.
2) Реализовать `probe_usage()` для каждого провайдера (с разными списками команд).
3) Добавить нормализатор `UsageSnapshot` + хранение `last_successful_snapshot`.
4) В UI: Tooltip/Dropdown:
   - Session: percent + resetAt (и tokens, если есть)
   - Weekly: percent + resetAt (и tokens, если есть)
5) Для графиков: сохранять snapshots (timestamp + metrics) в SQLite/JSON и строить 7-day trend.

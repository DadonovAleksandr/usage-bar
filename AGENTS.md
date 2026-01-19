# Repository Guidelines

## Project Structure & Module Organization
This repository currently contains documentation and planning materials. Core files live at the root (`README.md`, `CONTRIBUTING.md`, `CLAUDE.md`), with detailed docs in `docs/` and technical notes in `tech_debt/`. The implementation is expected to follow the layout described in `docs/ARCHITECTURE.md`, with `src/backend` for the .NET sidecar (including `UsageBar.Api` and `UsageBar.Tests`) and `src/frontend` for the Tauri + Vue UI. If you add code here, keep that structure so the documentation stays accurate.

## Build, Test, and Development Commands
Backend (.NET) commands (once `src/backend` exists):
```bash
cd src/backend
dotnet build
dotnet test
dotnet run --project UsageBar.Api -- serve
dotnet run --project UsageBar.Api -- status
```
Frontend (Tauri + Vue) commands (once `src/frontend` exists):
```bash
cd src/frontend
npm install
npm run tauri dev
npm run tauri build
npm run lint
```

## Coding Style & Naming Conventions
Follow Microsoft C# coding conventions and run `dotnet format` before committing backend changes. For the frontend, use the repo's ESLint + Prettier configuration and verify with `npm run lint`. Prefer idiomatic naming shown in the architecture docs, such as PascalCase components (`UsageTable.vue`) and clear service/class names (`UsageAggregator`, `NotificationService`).

## Testing Guidelines
Backend tests live in `src/backend/UsageBar.Tests` and use **NUnit** as the testing framework. Run tests via `dotnet test`. Add or update tests with any behavior change. There is no documented coverage threshold; if you add new test tooling for the frontend, document it in `docs/` and update this guide.

Key test areas:
- Парсинг CLI вывода (JSON/Text parsers для Claude Code, Codex CLI)
- Нормализация snapshots (`SnapshotNormalizer`)
- Пороговые уведомления и cooldown (`NotificationService`)
- Агрегация usage данных

## Logging & Debugging
The project uses **NLog** for logging. Logs are written to:
- Linux: `~/.config/usagebar/logs/<date>.log`
- Windows: `%APPDATA%\UsageBar\logs\<date>.log`

Log levels: `Trace` → `Debug` → `Info` → `Warn` → `Error` → `Fatal`

To enable verbose logging for debugging, set `minlevel="Trace"` in `nlog.config`.

## Commit & Pull Request Guidelines
Git history so far uses short, often one-word summaries (sometimes in Russian) without type/scope prefixes. For new work, follow the Conventional Commits format described in `CONTRIBUTING.md` (e.g., `feat(providers): add Cursor API support`). Open PRs against `develop`, fill the PR template, and ensure build/tests/lint pass before requesting review. Include doc updates when behavior or configuration changes.

## Configuration & Security Tips
User configuration lives outside the repo (`~/.config/usagebar/config.json` on Linux, `%APPDATA%\\UsageBar\\config.json` on Windows). Do not commit local configs, logs, or provider tokens. Provider data is obtained via CLI commands (`claude usage`, `codex usage`) that require user authentication - the application does not store API keys or access tokens directly.

# Changelog

Все значимые изменения проекта документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.0.0/),
проект придерживается [Semantic Versioning](https://semver.org/lang/ru/).

## [Unreleased]

### Added
- Инициализация проекта
- Спецификация архитектуры
- Документация (README, CONTRIBUTING)

### Planned
- MVP: Tray-иконка + popup
- Провайдеры: Claude Code, Codex CLI
- CLI команды: status, refresh, serve

## [0.1.0] - TBD

### Added
- Базовая tray-иконка для Windows и Linux
- Popup-окно с таблицей usage по моделям
- Провайдер Claude Code (парсинг JSONL логов)
- Провайдер Codex CLI (парсинг JSONL логов)
- CLI команды: `status`, `refresh`, `serve`
- Метрики: 5-часовое и недельное окно
- Countdown до сброса лимитов
- Адаптивный polling
- Пороговые уведомления (70%, 90%)

---

[Unreleased]: https://github.com/DadonovAleksandr/usage-bar/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/DadonovAleksandr/usage-bar/releases/tag/v0.1.0

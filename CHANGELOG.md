# Changelog

Все значимые изменения проекта документируются в этом файле.

Формат основан на [Keep a Changelog](https://keepachangelog.com/ru/1.0.0/),
проект придерживается [Semantic Versioning](https://semver.org/lang/ru/).

## [Unreleased]

### Added
- Инициализация проекта
- Спецификация архитектуры
- Документация (README, CONTRIBUTING, CLAUDE.md)
- План разработки (8 фаз + тестирование)
- Детальная UI/UX спецификация в стиле CodexBar (glassmorphism, tabs, cost section)
- UI references с референсами дизайна
- Документация семантического версионирования (SemVer): форматы `X.Y.Z` и `X.Y.Z.W`

### Changed
- Согласована документация между всеми файлами:
  - Авторизация: `Authorization: Bearer <token>`
  - Stdout формат sidecar: JSON `{"port":..., "token":...}`
  - API эндпоинты: `/api/` префикс
  - SQLite схема: широкая таблица с `session_*`, `weekly_*` колонками

---

## Roadmap версий

| Версия | Фаза | Описание |
|--------|------|----------|
| 0.1.0 | 1-3 | MVP: tray + popup + базовые метрики + уведомления |
| 0.2.0 | 4 | История и графики (day/week/month) |
| 0.3.0 | 5 | Cursor провайдер |
| 0.4.0 | 6 | Gemini CLI, Claude Web/API |
| 1.0.0 | 7-8 | Полировка, CI/CD, релизные сборки |

---

## [1.0.0] - TBD

### Added
- Полный CI/CD пайплайн (GitHub Actions)
- Сборки для Windows (MSI, NSIS) и Linux (AppImage, .deb)
- Автообновление приложения
- Расширенные CLI команды

### Changed
- Оптимизация размера артефактов
- Улучшенная документация

## [0.4.0] - TBD

### Added
- Провайдер Gemini CLI (OAuth)
- Провайдер Claude Web/API

## [0.3.0] - TBD

### Added
- Провайдер Cursor (cookies-авторизация)
- Базовые состояния авторизации

## [0.2.0] - TBD

### Added
- История usage в SQLite
- Графики использования (day/week/month)
- API endpoint `/api/history`

## [0.1.0] - TBD

### Added
- Базовая tray-иконка для Windows и Linux
- Popup-окно с таблицей usage по моделям
- Провайдер Claude Code (CLI команды + JSON/text парсинг)
- Провайдер Codex CLI (CLI команды + JSON/text парсинг)
- CLI команды: `status`, `refresh`, `serve`, `--show`, `doctor`
- Метрики: 5-часовое и недельное окно
- Countdown до сброса лимитов
- Адаптивный polling (30–300 сек)
- Пороговые уведомления (70%, 90%) с cooldown
- Rich tooltip в tray
- Индикация состояния в иконке (normal/warning/critical)
- Linux fallback для GNOME (меню + CLI)

---

[Unreleased]: https://github.com/DadonovAleksandr/usage-bar/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/DadonovAleksandr/usage-bar/compare/v0.4.0...v1.0.0
[0.4.0]: https://github.com/DadonovAleksandr/usage-bar/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/DadonovAleksandr/usage-bar/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/DadonovAleksandr/usage-bar/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/DadonovAleksandr/usage-bar/releases/tag/v0.1.0

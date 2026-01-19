# Участие в разработке

Спасибо за интерес к проекту UsageBar! Этот документ описывает процесс внесения изменений.

## Быстрый старт

```bash
# 1. Fork репозитория на GitHub

# 2. Клонирование
git clone https://github.com/<your-username>/usage-bar.git
cd usage-bar

# 3. Создание ветки
git checkout -b feature/my-feature

# 4. Внесение изменений и коммит
git commit -m "feat: добавлена новая функция"

# 5. Push и создание Pull Request
git push origin feature/my-feature
```

## Требования к окружению

### Обязательные

| Инструмент | Версия | Проверка |
|------------|--------|----------|
| .NET SDK | 10+ | `dotnet --version` |
| Node.js | 20+ | `node --version` |
| Rust | stable | `rustc --version` |
| npm | 10+ | `npm --version` |

### Рекомендуемые

- [Visual Studio Code](https://code.visualstudio.com/) или [Rider](https://www.jetbrains.com/rider/)
- Расширения: C#, Vue, Tauri, ESLint, Prettier

## Структура проекта

```
usage-bar/
├── src/
│   ├── backend/                    # .NET sidecar
│   │   ├── UsageBar.Api/           # HTTP API + CLI (единый проект для MVP)
│   │   └── UsageBar.Tests/         # Unit-тесты (NUnit)
│   └── frontend/                   # Tauri + Vue
│       ├── src/
│       └── src-tauri/
├── docs/                           # Документация
└── tech_debt/                      # Технический долг
```

> **Примечание:** Для MVP используется упрощённая структура (один проект `UsageBar.Api`).
> В дальнейшем (Фаза 7+) возможно разделение на Clean Architecture слои
> (`UsageBar.Domain`, `UsageBar.Application`, `UsageBar.Infrastructure`)
> согласно `docs/ARCHITECTURE.md`.

## Сборка и запуск

### Backend (.NET)

```bash
cd src/backend

# Сборка
dotnet build

# Тесты (NUnit)
dotnet test

# Запуск API
dotnet run --project UsageBar.Api -- serve

# Запуск CLI
dotnet run --project UsageBar.Api -- status
```

### Frontend (Tauri + Vue)

```bash
cd src/frontend

# Установка зависимостей
npm install

# Разработка (hot reload)
npm run tauri dev

# Сборка
npm run tauri build

# Линтинг
npm run lint
```

## Стиль кода

### .NET

- Следуйте [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- Используйте `dotnet format` перед коммитом
- Nullable reference types включены

### TypeScript/Vue

- ESLint + Prettier конфигурация в проекте
- Запускайте `npm run lint` перед коммитом

### Логирование (.NET)

- Используем NLog для логирования
- Логи сохраняются в `~/.config/usagebar/logs/` (Linux) или `%APPDATA%\UsageBar\logs\` (Windows)
- Уровни: `Trace` → `Debug` → `Info` → `Warn` → `Error` → `Fatal`

### Тестирование (.NET)

- Фреймворк: **NUnit**
- Тесты располагаются в `src/backend/UsageBar.Tests/`
- Покрывайте unit-тестами критическую логику (парсинг, расчёты окон, пороги)

### Коммиты

Используйте [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]
```

**Типы:**
- `feat` — новая функция
- `fix` — исправление бага
- `docs` — документация
- `refactor` — рефакторинг без изменения поведения
- `test` — тесты
- `chore` — обновление зависимостей, CI и т.п.

**Примеры:**
```
feat(providers): добавлена поддержка Cursor API
fix(polling): исправлен race condition при обновлении
docs: обновлён README с инструкцией для GNOME
```

## Pull Request

### Чеклист перед отправкой

- [ ] Код собирается без ошибок (`dotnet build`, `npm run build`)
- [ ] Все тесты проходят (`dotnet test`)
- [ ] Линтинг пройден (`npm run lint`)
- [ ] Добавлены тесты для новой функциональности
- [ ] Обновлена документация (если нужно)
- [ ] Коммиты следуют Conventional Commits

### Процесс ревью

1. Создайте PR из вашей ветки в `develop`
2. Заполните шаблон PR
3. Дождитесь прохождения CI
4. Ответьте на комментарии ревьюера
5. После апрува PR будет смержен в `develop`

> **Примечание:** В `master` мержатся только готовые релизы из `develop`.

## Issues

### Баг-репорты

При создании баг-репорта укажите:
- Версию приложения
- ОС и версию
- Шаги воспроизведения
- Ожидаемое и фактическое поведение
- Логи (если есть)

### Feature requests

Опишите:
- Проблему, которую решает функция
- Предлагаемое решение
- Альтернативы (если рассматривали)

## Вопросы?

Создайте [Discussion](https://github.com/DadonovAleksandr/usage-bar/discussions) или issue с меткой `question`.

# Отчёт: Анализ плана разработки UsageBar

**Дата:** 2026-01-19
**Задача:** Проверка плана разработки на противоречия и предложения по улучшению

---

## Резюме

Проведён анализ документации проекта UsageBar. Выявлено **8 противоречий** (5 подтверждённых из предыдущего анализа + 3 новых), из которых **4 критичных** требуют решения до начала разработки.

### Общая оценка: 8/10

**Сильные стороны:**
- Хорошо продуманная архитектура
- Чёткое разделение на фазы с понятными целями
- Детальная UI спецификация (CodexBar референс)
- CLI-first подход для MVP (правильное решение)
- Продуманные fallback для Linux DE

---

## Критичные противоречия (исправить до начала разработки)

### 1. 🔴 Авторизация HTTP API

| Документ | Значение |
|----------|----------|
| `docs/ARCHITECTURE.md` | `Authorization: Bearer <token>` |
| `tech_debt/phase-1-tasks.md` | `X-Usagebar-Token: <token>` |

**Рекомендация:** Использовать `Authorization: Bearer <token>` — это стандарт HTTP, лучше совместимость с инструментами и middleware.

---

### 2. 🔴 Формат stdout при старте sidecar

| Документ | Формат |
|----------|--------|
| `docs/ARCHITECTURE.md` | JSON: `{"port": 54321, "token": "abc123"}` |
| `tech_debt/phase-1-tasks.md` | Plain text: `USAGEBAR_PORT=12345;TOKEN=abc123` |

**Рекомендация:** Использовать JSON — проще парсить в Tauri/Rust, более надёжен для специальных символов.

---

### 3. 🔴 Схема SQLite таблицы `usage_snapshot`

| Документ | Структура |
|----------|-----------|
| `docs/ARCHITECTURE.md` | Широкая таблица с `session_*` и `weekly_*` колонками, `UNIQUE(provider, model)` |
| `tech_debt/phase-1-tasks.md` | Узкая таблица с `window` колонкой ("5h" \| "week"), без UNIQUE |

**Рекомендация:** Использовать широкую таблицу из ARCHITECTURE.md:
- Более эффективна для типичных запросов
- Проще для UPDATE вместо INSERT+DELETE
- UNIQUE constraint предотвращает дубликаты

---

### 4. 🔴 API эндпоинты

| Документ | Эндпоинты |
|----------|-----------|
| `docs/ARCHITECTURE.md` | `/api/usage`, `/api/history`, `/api/refresh` |
| `tech_debt/phase-1-tasks.md` | `/health`, `/status`, `/refresh` (без `/api/` префикса) |

**Рекомендация:** Добавить `/api/` префикс для консистентности: `/api/status`, `/api/refresh`. `/health` оставить без префикса (стандарт для health checks).

---

## Средние противоречия (исправить в процессе)

### 5. 🟡 Структура backend-проектов

| Документ | Количество проектов |
|----------|---------------------|
| `docs/ARCHITECTURE.md` | 4 проекта (Clean Architecture) |
| `CONTRIBUTING.md` | 3 проекта |
| `tech_debt/phase-1-tasks.md` | 1 проект |

**Рекомендация:** Для MVP — 1 проект `UsageBar.Api` с логическим разделением папок. Разделение на 4 проекта — в Фазе 7 (полировка).

---

### 6. 🟡 Версия .NET не зафиксирована

`CLAUDE.md` требует .NET 10, но примеры кода в `phase-1-tasks.md` не содержат `<TargetFramework>net10.0</TargetFramework>`.

**Рекомендация:** Добавить в Directory.Build.props:
```xml
<TargetFramework>net10.0</TargetFramework>
```

---

### 7. 🟡 DTO StatusResponse — разные структуры

`phase-1-tasks.md` и `ARCHITECTURE.md` показывают разные структуры JSON ответа API.

**Рекомендация:** Согласовать структуру DTO с `ARCHITECTURE.md` (формат с `providers[].models[]`).

---

## Низкоприоритетные исправления

### 8. 🟢 Некорректная галочка в `ui-implementation-tasks.md`

**Файл:** `tech_debt/ui-implementation-tasks.md`, строка ~623

```markdown
### Tray Icon
- [x] Иконка видна в system tray          ← НЕКОРРЕКТНО
- [ ] Двухполосный прогресс-метр реализован
```

Должно быть `[ ]` — это acceptance criteria, а не выполненная задача.

---

## Ложные противоречия (не требуют исправления)

### Polling интервалы

- `PLAN.md`: 30–300s (адаптивный)
- `phase-1-tasks.md`: 60s (фиксированный)

**Пояснение:** Это намеренное упрощение для MVP. Фиксированный интервал в коде для быстрого старта, адаптивный добавится позже.

### API эндпоинты (количество)

- `ARCHITECTURE.md`: полный набор `/api/usage`, `/api/history`, `/api/config`
- `phase-1-tasks.md`: минимум `/health`, `/status`, `/refresh`

**Пояснение:** Phased delivery — MVP начинает с минимума, остальное добавляется в следующих фазах.

---

## Предложения по улучшению

### A. Добавить диаграмму зависимостей фаз

```
Фаза 1 ──► Фаза 2 ──► Фаза 3
(MVP)     (Real Src)   (UX)
                  │       │
                  └───┬───┘
                      ▼
                   Фаза 4
                  (History)
                      │
           ┌─────────┼─────────┐
           ▼         ▼         ▼
        Фаза 5    Фаза 6    Фаза 7
       (Cursor)  (Gemini)   (CI/CD)
           └─────────┬─────────┘
                     ▼
                  Фаза 8
               (Nice2Have)
```

### B. Добавить Definition of Done для каждой фазы

**Пример для Фазы 1:**
- [ ] Все 12 задач выполнены
- [ ] Smoke-тесты пройдены на Windows и Linux
- [ ] README обновлён с инструкциями запуска

### C. Добавить метрики успеха MVP

| Метрика | Целевое значение |
|---------|------------------|
| Время до первого data | < 5 секунд |
| Latency открытия popup | < 100ms |
| Memory footprint | < 50MB |
| CPU at idle | < 1% |

### D. Добавить Windows-специфичные детали

- MSI installer: указать WiX vs NSIS
- Autostart: Task Scheduler или Startup folder?
- Toast Notifications: указать библиотеку

---

## Как было протестировано решение

1. Прочитаны все ключевые документы:
   - `docs/ARCHITECTURE.md`
   - `docs/CONFIGURATION.md`
   - `tech_debt/PLAN.md`
   - `tech_debt/phase-1-tasks.md`
   - `tech_debt/ui-implementation-tasks.md`
   - `CONTRIBUTING.md`
   - `CLAUDE.md`

2. Выполнено сравнение значений по категориям:
   - Авторизация HTTP API
   - Формат stdout
   - Схема SQLite
   - API эндпоинты
   - Структура проектов

3. Верифицированы противоречия из предыдущего анализа (`spec.md`)

4. Найдены 3 новых противоречия не указанных ранее

---

## Основные сложности

1. **Распределённая документация** — информация об одних и тех же сущностях находится в разных файлах, что затрудняет поддержание консистентности.

2. **MVP vs Final** — некоторые "противоречия" на самом деле являются намеренными упрощениями для MVP, но это не всегда явно указано в коде/документации.

**Рекомендация:** Добавлять комментарии типа `// MVP: упрощение. TODO: см. ARCHITECTURE.md для финальной версии`

---

## Заключение

План разработки UsageBar **готов к реализации** после устранения 4 критичных противоречий (авторизация, stdout формат, SQLite схема, API эндпоинты). Остальные противоречия можно исправить в процессе разработки без блокировки старта.

---

## Внесённые исправления

**Дата:** 2026-01-20

По результатам анализа в документацию внесены следующие исправления:

### 1. `tech_debt/phase-1-tasks.md`

| Изменение | Было | Стало |
|-----------|------|-------|
| Авторизация | `X-Usagebar-Token` header | `Authorization: Bearer <token>` |
| Формат stdout | `USAGEBAR_PORT=...;TOKEN=...` | JSON: `{"port":12345,"token":"abc123"}` |
| SQLite схема | Узкая таблица с `window` колонкой | Широкая таблица с `session_*`, `weekly_*` колонками |
| API эндпоинты | `/status`, `/refresh` | `/api/status`, `/api/refresh` |
| Directory.Build.props | Без TargetFramework | `<TargetFramework>net10.0</TargetFramework>` |
| Tauri stdout parsing | Plain text parsing | JSON parsing с `serde_json` |
| Vue API клиент | `X-Usagebar-Token` header | `Authorization: Bearer` header |
| Smoke-тесты | Устаревшие команды curl | Актуальные команды с `/api/` и `Authorization` |

### 2. `CONTRIBUTING.md`

- Обновлена структура backend: убран несуществующий `UsageBar.Core`
- Добавлено примечание о MVP-структуре (1 проект) и плане на Clean Architecture (4 проекта)

### 3. `tech_debt/ui-implementation-tasks.md`

- Исправлена некорректная галочка: `[x]` → `[ ]` для "Иконка видна в system tray"

---

**Статус:** Все критичные противоречия устранены. План готов к реализации.

# Тестирование (сквозная фаза качества)

**Цель:** обеспечить покрытие критичной логики и стабильность IPC/sidecar lifecycle.

**Результат:** unit-тесты для парсинга CLI вывода (JSON/text), нормализации snapshots и конфигурации лимитов; интеграционные тесты для lifecycle sidecar и IPC между Tauri и .NET; E2E тесты для UI и Linux fallback.

**Риски/зависимости:** стабильность тестовых данных, флейки интеграционных сценариев на разных ОС, различия в поведении tray/tooltip между DE.

---

## Принципы

- **Разделение по слоям:** Unit → Integration → E2E. Быстрые тесты должны доминировать по объёму.
- **Детерминизм:** время и файловая система должны контролироваться через абстракции/фикстуры.
- **Безопасность данных:** никакие реальные CLI ответы/токены не попадают в репозиторий.
- **Кроссплатформенность:** сценарии с путями/таймзонами проверяются отдельно для Windows/Linux.
- **Изоляция:** mock-провайдеры для независимого тестирования UI и бизнес-логики.

---

## Зависимости между задачами

```
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 1: Task 1, 2 (infra + fixtures + mocks)    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 2: Task 3, 4, 5, 11 (unit .NET + Vue)      │
│  Зависит от: Task 1, 2                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Параллельная группа 3: Task 6, 7, 8 (integration)              │
│  Зависит от: Task 1, 2                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Task 9 (E2E UI + Linux fallback)                               │
│  Зависит от: Task 6, 8, 11                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Task 10 (CI + кроссплатформа + manual QA)                      │
│  Зависит от: все предыдущие                                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## Список задач

### [ ] Task 1 — Инфраструктура тестирования .NET

Описание: базовый каркас, зависимости и утилиты для детерминированных тестов.

- [ ] Subtask 1.1: Создать проект `UsageBar.Tests` (NUnit) в `src/backend`
- [ ] Subtask 1.2: Подключить зависимости: `NUnit`, `NUnit3TestAdapter`, `Microsoft.NET.Test.Sdk`, `FluentAssertions`
- [ ] Subtask 1.3: Ввести категории тестов: `Unit`, `Integration`, `E2E`
- [ ] Subtask 1.4: Добавить тестовые base-классы: `TestBase`, `IntegrationTestBase`
- [ ] Subtask 1.5: Добавить `FakeTimeProvider`/`ITimeProvider` для контроля времени
- [ ] Subtask 1.6: Утилиты временных директорий и очистки (`TempDirScope`)

```csharp
// NUnit категории
[Test, Category("Unit")]
public void ExampleUnitTest() { }

[Test, Category("Integration")]
public void ExampleIntegrationTest() { }
```

```bash
# Запуск по категориям
cd src/backend

dotnet test --filter Category=Unit

dotnet test --filter Category=Integration
```

---

### [ ] Task 2 — Фикстуры данных, golden files и mock-провайдеры

Описание: стабильные тестовые данные для парсеров CLI вывода, snapshots и нормализации; mock CLI-ответы для изолированного тестирования.

- [ ] Subtask 2.1: Создать `UsageBar.Tests/Fixtures/` с примерами CLI вывода для Claude Code и Codex CLI
- [ ] Subtask 2.2: Добавить случаи: JSON вывод (валидный/битый), текстовый вывод, пустой вывод, timeout responses
- [ ] Subtask 2.3: Зафиксировать timezone cases (UTC, +03:00, -08:00, ISO 8601 форматы)
- [ ] Subtask 2.4: Добавить "golden" ожидаемые результаты (JSON) для парсинга и нормализации
- [ ] Subtask 2.5: Ввести README в fixtures с описанием источников/сценариев
- [ ] Subtask 2.6: Реализовать `MockProvider` с настраиваемыми usage/limits/errors для изолированного тестирования
- [ ] Subtask 2.7: Реализовать `MockTimeProvider` для детерминированных таймеров reset и countdown

```text
UsageBar.Tests/Fixtures/
├── claude_code_json_valid.txt      # JSON вывод от CLI
├── claude_code_json_invalid.txt    # битый JSON
├── claude_code_text_valid.txt      # текстовый вывод
├── codex_cli_json_valid.txt
├── codex_cli_json_invalid.txt
├── codex_cli_text_valid.txt
└── expected/
    ├── claude_code_parsed.json     # ожидаемый UsageSnapshot
    ├── codex_cli_parsed.json
    └── snapshots_normalized.json
```

```csharp
// Пример MockProvider
public class MockProvider : IUsageProvider
{
    public UsageData ConfiguredUsage { get; set; }
    public Exception? ConfiguredError { get; set; }

    public Task<UsageData> GetUsageAsync(CancellationToken ct)
    {
        if (ConfiguredError != null) throw ConfiguredError;
        return Task.FromResult(ConfiguredUsage);
    }
}
```

---

### [ ] Task 3 — Unit-тесты CLI парсеров, нормализации, конфигурации и performance

Описание: проверка устойчивости парсинга CLI вывода, корректного маппинга в `UsageSnapshot`, валидации конфигурации и производительности.

- [ ] Subtask 3.1: `JsonUsageParser` парсит валидный JSON вывод CLI
- [ ] Subtask 3.2: `JsonUsageParser` обрабатывает битый JSON без падения (возвращает null)
- [ ] Subtask 3.3: `TextUsageParser` извлекает проценты и reset time из текста через regex
- [ ] Subtask 3.4: `SnapshotNormalizer` восстанавливает missing поля (tokens из %, лимиты из конфига)
- [ ] Subtask 3.5: `CommandChain` пробует команды по приоритету и кеширует успешные
- [ ] Subtask 3.6: `CliRunner` корректно обрабатывает timeout и отмену через `CancellationToken`
- [ ] Subtask 3.7: Валидация конфигурации лимитов — корректные значения, fallback на defaults
- [ ] Subtask 3.8: Миграция конфигурации между версиями приложения
- [ ] Subtask 3.9: Performance-тест — парсинг 100+ CLI ответов за допустимое время (< 100ms)
- [ ] Subtask 3.10: Performance-тест — memory footprint при кешировании snapshots

```csharp
[Test, Category("Unit")]
public void JsonUsageParser_InvalidJson_ReturnsNull()
{
    var snapshot = _parser.TryParse("{ invalid json }", "ClaudeCode");
    snapshot.Should().BeNull();
}

[Test, Category("Unit")]
public void Config_UsesDefaults_WhenFileNotFound()
{
    var config = _configService.Load("nonexistent.json");
    config.RefreshIntervalMin.Should().Be(30);
    config.RefreshIntervalMax.Should().Be(300);
    config.NotificationThresholds.Should().BeEquivalentTo(new[] { 70, 90 });
}

[Test, Category("Unit")]
public void JsonUsageParser_Parses100Responses_UnderThreshold()
{
    var sw = Stopwatch.StartNew();
    for (var i = 0; i < 100; i++)
        _parser.TryParse(_validJsonFixture, "ClaudeCode");
    sw.Stop();

    sw.ElapsedMilliseconds.Should().BeLessThan(100);
}
```

---

### [ ] Task 4 — Unit-тесты расчёта окон и агрегации

Описание: тесты для `UsageWindowCalculator` и агрегации history buckets.

- [ ] Subtask 4.1: Расчёт countdown и процентов (resetAt в прошлом/будущем, limit=null/0)
- [ ] Subtask 4.2: Граничные случаи: used > limit, overflow, null значения
- [ ] Subtask 4.3: Агрегация history buckets (day/week/month) из `usage_snapshot_history`
- [ ] Subtask 4.4: Агрегация по provider/model (группировка и суммы)
- [ ] Subtask 4.5: Тесты со смешанными таймзонами

```csharp
[Test, Category("Unit")]
public void GetCountdown_WhenResetInPast_ReturnsZero()
{
    var now = new DateTimeOffset(2026, 1, 17, 12, 0, 0, TimeSpan.Zero);
    var resetAt = now.AddMinutes(-5);
    UsageWindowCalculator.GetCountdown(resetAt, now).Should().Be(TimeSpan.Zero);
}
```

---

### [ ] Task 5 — Unit-тесты уведомлений, debounce и адаптивного polling

Описание: покрытие `NotificationService`, механизмов защиты от спама и адаптивного интервала обновления.

- [ ] Subtask 5.1: Пороговые уведомления (дефолт 70/90 + кастомные значения)
- [ ] Subtask 5.2: Cooldown между уведомлениями одного типа
- [ ] Subtask 5.3: Сброс состояния при новом окне/новом периоде
- [ ] Subtask 5.4: Уведомления для разных provider/model изолированы
- [ ] Subtask 5.5: Debounce ручного refresh (не чаще 10s)
- [ ] Subtask 5.6: Адаптивный polling — расчёт интервала в пределах min/max (30–300s)
- [ ] Subtask 5.7: Back-off при ошибках провайдера (увеличение интервала)
- [ ] Subtask 5.8: Возврат к нормальному интервалу после восстановления провайдера

```csharp
[Test, Category("Unit")]
public void AdaptivePolling_IncreasesInterval_OnProviderError()
{
    var scheduler = new PollingScheduler(minInterval: 30, maxInterval: 300);

    scheduler.ReportError();
    scheduler.CurrentInterval.Should().BeGreaterThan(30);

    scheduler.ReportError();
    scheduler.CurrentInterval.Should().BeGreaterThan(60);
}

[Test, Category("Unit")]
public void AdaptivePolling_ResetsInterval_OnSuccess()
{
    var scheduler = new PollingScheduler(minInterval: 30, maxInterval: 300);
    scheduler.ReportError();
    scheduler.ReportError();

    scheduler.ReportSuccess();
    scheduler.CurrentInterval.Should().Be(30);
}
```

---

### [ ] Task 6 — Интеграционные тесты HTTP API

Описание: тесты endpoint-ов `UsageBar.Api` через `WebApplicationFactory`.

- [ ] Subtask 6.1: `/health` доступен без токена
- [ ] Subtask 6.2: `/api/status` требует `Authorization: Bearer` (401 без токена)
- [ ] Subtask 6.3: `/api/status` возвращает валидную модель ответа
- [ ] Subtask 6.4: `/api/refresh` инициирует обновление и уважает debounce
- [ ] Subtask 6.5: Ошибки провайдера корректно маппятся в `status=error`

```csharp
[Test, Category("Integration")]
public async Task Status_RequiresToken()
{
    var response = await _client.GetAsync("/api/status");
    response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
}
```

---

### [ ] Task 7 — Интеграционные тесты SQLite, миграций и backward compatibility

Описание: проверка реальной БД, репозиториев и совместимости данных между версиями.

- [ ] Subtask 7.1: Автосоздание директории и БД при старте
- [ ] Subtask 7.2: Создание таблиц и индексов (idempotent)
- [ ] Subtask 7.3: Запись/чтение usage snapshot и history
- [ ] Subtask 7.4: Миграции обновляют схему без потерь
- [ ] Subtask 7.5: Конкурентные записи (несколько refresh подряд)
- [ ] Subtask 7.6: Миграция данных v1.0 → v1.1 сохраняет историю usage
- [ ] Subtask 7.7: Откат миграции (если поддерживается) или graceful degradation

```csharp
[Test, Category("Integration")]
public async Task Migration_PreservesHistoryData()
{
    // Создаём БД версии 1.0
    await _migrator.ApplyAsync("1.0");
    await _repo.InsertSnapshotHistoryAsync(new UsageSnapshotRow { ... });

    // Мигрируем на 1.1
    await _migrator.ApplyAsync("1.1");

    // Данные сохранены
    var history = await _repo.GetSnapshotHistoryAsync();
    history.Should().NotBeEmpty();
}
```

---

### [ ] Task 8 — Интеграционные тесты sidecar lifecycle, CLI и IPC edge cases

Описание: проверка полного цикла запуска sidecar, базовых CLI-команд и устойчивости IPC.

- [ ] Subtask 8.1: `usagebar serve` печатает JSON `{"port":12345,"token":"..."}`
- [ ] Subtask 8.2: Запросы к API по полученному port/token
- [ ] Subtask 8.3: Корректное завершение по сигналу/kill
- [ ] Subtask 8.4: Auto-restart sidecar при падении (в пределах retry policy)
- [ ] Subtask 8.5: `usagebar status --json` валидный JSON
- [ ] Subtask 8.6: `usagebar refresh` меняет `UpdatedAt`
- [ ] Subtask 8.7: Таймаут и retry при недоступности sidecar (IPC resilience)
- [ ] Subtask 8.8: Graceful degradation при ошибках IPC — UI показывает cached данные
- [ ] Subtask 8.9: CLI форматы вывода `--waybar`, `--polybar`, `--i3blocks` валидны (**зависит от Фазы 8, Task 7** — форматы реализуются там; тесты условные, пропускаются если форматы не реализованы)

```bash
# Пример smoke-интеграции
usagebar serve &
# Парсинг PORT и TOKEN из stdout
curl -H "Authorization: Bearer $TOKEN" http://127.0.0.1:$PORT/api/status
```

```csharp
[Test, Category("Integration")]
public async Task IPC_RetriesOnTimeout()
{
    // Sidecar отвечает с задержкой > timeout
    _mockSidecar.ResponseDelay = TimeSpan.FromSeconds(10);

    var result = await _client.GetStatusAsync(timeout: TimeSpan.FromSeconds(2));

    // Должен вернуть cached данные или graceful error
    result.IsCached.Should().BeTrue();
}

[Test, Category("Integration")]
[Description("Зависит от Фазы 8, Task 7. Пропускается если форматы не реализованы.")]
public void Cli_WaybarFormat_IsValid()
{
    // Условный тест — пропускаем если флаг --waybar не поддерживается
    var helpOutput = RunCli("status", "--help");
    if (!helpOutput.Contains("--waybar"))
    {
        Assert.Ignore("Waybar format not implemented yet (Phase 8, Task 7)");
        return;
    }

    var output = RunCli("status", "--waybar");
    var waybar = JsonSerializer.Deserialize<WaybarOutput>(output);

    waybar.Text.Should().NotBeNullOrEmpty();
    waybar.Tooltip.Should().NotBeNullOrEmpty();
    waybar.Class.Should().BeOneOf("normal", "warning", "critical");
}
```

---

### [ ] Task 9 — E2E тесты UI, tooltip, tray-индикации и Linux fallback

Описание: автоматизированные сценарии, близкие к поведению пользователя, включая специфику Linux DE.

**🎨 Использовать:** `frontend-design` skill

- [ ] Subtask 9.1: Настроить `tauri-driver` + Playwright
- [ ] Subtask 9.2: Тест открытия/закрытия popup по клику tray
- [ ] Subtask 9.3: Тест auto-close при потере фокуса
- [ ] Subtask 9.4: Сценарии UI-состояний: loading/error/empty/success
- [ ] Subtask 9.5: Проверка кнопки refresh и обновления таблицы
- [ ] Subtask 9.6: Проверка содержимого tooltip (used/limit/%, таймер reset)
- [ ] Subtask 9.7: Смена цвета/badge иконки tray при Warning (жёлтый) и Critical (красный)
- [ ] Subtask 9.8: Linux fallback — открытие через контекстное меню "Open Dashboard"
- [ ] Subtask 9.9: Linux fallback — `usagebar --show` открывает/показывает UI

```typescript
// Playwright E2E
test('tray icon changes color on warning threshold', async ({ page }) => {
  // Установить usage на 75%
  await mockProvider.setUsage({ used: 75, limit: 100 });
  await page.waitForTimeout(1000);

  const trayIcon = await getTrayIcon();
  expect(trayIcon.className).toContain('warning');
});

test('linux fallback: usagebar --show opens popup', async () => {
  await exec('usagebar --show');
  await page.waitForSelector('.popup-container');
  expect(await page.isVisible('.popup-container')).toBe(true);
});
```

---

### [ ] Task 10 — Кроссплатформенное тестирование и CI

Описание: стабильная стратегия запуска тестов на Windows/Linux и ручной QA.

- [ ] Subtask 10.1: CI matrix для `Unit` и `Integration` (Windows + Linux)
- [ ] Subtask 10.2: E2E запускаются отдельно (manual/nightly) и помечаются как flaky
- [ ] Subtask 10.3: Артефакты: логи тестов, скриншоты, видео Playwright
- [ ] Subtask 10.4: Документировать локальный запуск тестов в `README`/`docs`
- [ ] Subtask 10.5: Чек-лист ручных проверок (tray, popup, notifications, CLI, Linux DE fallback)

```yaml
# Идея для CI фильтрации
- name: Unit tests
  run: dotnet test --filter Category=Unit

- name: Integration tests
  run: dotnet test --filter Category=Integration

- name: Frontend unit tests
  run: npm run test:unit
```

---

### [ ] Task 11 — Unit-тесты Vue-компонентов (frontend)

Описание: покрытие критичных Vue-компонентов unit-тестами с использованием Vitest и Vue Test Utils.

**🎨 Использовать:** `frontend-design` skill

- [ ] Subtask 11.1: Настроить Vitest + Vue Test Utils в `src/frontend`
- [ ] Subtask 11.2: Тесты компонента графика (UsageChart) — рендеринг, переключение периодов day/week/month
- [ ] Subtask 11.3: Тесты таблицы провайдеров (ProviderTable) — отображение данных, сортировка, состояния
- [ ] Subtask 11.4: Тесты форматирования countdown/таймеров (utils/formatters)
- [ ] Subtask 11.5: Тесты компонента состояний (loading/error/empty) — корректный рендеринг
- [ ] Subtask 11.6: Тесты компонента настроек (SettingsPanel) — валидация, сохранение
- [ ] Subtask 11.7: Snapshot-тесты для основных компонентов (регрессия UI)

```typescript
// Vitest + Vue Test Utils
import { mount } from '@vue/test-utils'
import UsageChart from '@/components/UsageChart.vue'

describe('UsageChart', () => {
  it('renders line chart with correct data', () => {
    const wrapper = mount(UsageChart, {
      props: { data: mockHistoryData, period: 'day' }
    })
    expect(wrapper.find('.chart-container').exists()).toBe(true)
  })

  it('switches period when tab clicked', async () => {
    const wrapper = mount(UsageChart, {
      props: { data: mockHistoryData, period: 'day' }
    })
    await wrapper.find('[data-period="week"]').trigger('click')
    expect(wrapper.emitted('update:period')).toEqual([['week']])
  })
})

describe('formatCountdown', () => {
  it('formats hours and minutes correctly', () => {
    expect(formatCountdown(3600 + 1800)).toBe('1h 30m')
  })

  it('shows "< 1m" for small values', () => {
    expect(formatCountdown(30)).toBe('< 1m')
  })
})
```

```bash
# Запуск frontend тестов
cd src/frontend
npm run test:unit        # однократный запуск
npm run test:unit:watch  # watch режим
npm run test:unit:coverage  # с покрытием
```

---

## Сводка изменений относительно исходной версии

| Область | Было | Стало |
|---------|------|-------|
| Mock-провайдеры | — | Task 2.6, 2.7 |
| Конфигурация | — | Task 3.7, 3.8 |
| Performance | — | Task 3.9, 3.10 |
| Адаптивный polling | — | Task 5.6, 5.7, 5.8 |
| Миграции данных | Частично | Task 7.6, 7.7 |
| IPC edge cases | Частично | Task 8.7, 8.8 |
| CLI форматы | Только --json | Task 8.9 |
| Tooltip/tray | — | Task 9.6, 9.7 |
| Linux fallback | — | Task 9.8, 9.9 |
| Vue unit-тесты | — | Task 11 (новый) |

# Фаза 5. Мульти-провайдерность v1.1 (Cursor)

**Цель:** расширить список источников и поддержать провайдера с cookies-авторизацией.

**Результат:** Cursor отображается в общей таблице, есть базовые состояния авторизации, UI для подключения и понятные ошибки для пользователя.

**Риски/зависимости:** извлечение/валидность cookies, ограничения по rate-limit, изменяемость API провайдера, безопасное хранение credentials.

✅ **UI Implementation:** [ui-implementation-tasks.md](ui-implementation-tasks.md) — Компоненты 6, 8 (Settings full, Multi-Provider view)

---

## Список задач

Ниже — детальный план работ по Фазе 5 с задачами, подзадачами и примерами кода. Формулировки ориентированы на стек: **.NET sidecar + Tauri v2 + Vue UI**.

---

## Предусловия (из Фаз 1–4)

Перед началом Фазы 5 должны быть готовы:

**Обязательные (из Фаз 1-3):**
- [ ] Базовая архитектура провайдеров (`IUsageProvider` + реестр)
- [ ] HTTP API `/api/status` и общий `UsageSnapshotDto`
- [ ] Refresh pipeline (`PollingService`) и хранение снапшотов в SQLite
- [ ] UI таблица провайдеров + общая модель статусов (Provider Tabs)
- [ ] Уведомления и индикация состояния в tray (из Фазы 3)

**Опциональные (из Фазы 4) — НЕ блокирующие:**
- [ ] Таблица `usage_rollup` и `/api/history` API — **только если Cursor должен участвовать в графиках истории**

> **Уточнение зависимости от Фазы 4:**
> - **Без истории:** Фаза 5 может начаться сразу после Фазы 3. Cursor будет отображаться в статусе и табах, но без участия в графиках Dashboard.
> - **С историей:** Для отображения Cursor в графиках Dashboard необходимо сначала завершить Tasks 1-5 из Фазы 4 (схема rollup + API). В этом случае Task 4.4 из Фазы 5 интегрирует Cursor в `usage_rollup`.
>
> **Рекомендация:** начать Фазу 5 параллельно с Фазой 4, интегрировать историю Cursor после готовности `/api/history`.

**Верификация предусловий:** перед началом работы убедиться, что все обязательные пункты выполнены и протестированы.

---

### [ ] Task 0 — Исследование Cursor API (ПЕРВООЧЕРЕДНАЯ)

**Описание:** Прежде чем писать код, необходимо задокументировать реальное поведение Cursor API. Без этого невозможно корректно спланировать DTO, обработку ошибок и поддержку истории.

**Подзадачи:**
- [ ] Subtask 0.1: Получить реальный ответ `cursor.com/api/usage` через DevTools/cURL
- [ ] Subtask 0.2: Задокументировать структуру JSON ответа (все поля, типы, nullable)
- [ ] Subtask 0.3: Определить какие модели/лимиты возвращает API
- [ ] Subtask 0.4: Проверить поддержку диапазонов дат/агрегации (query params)
- [ ] Subtask 0.5: Зафиксировать rate limits (429 Retry-After, допустимая частота)
- [ ] Subtask 0.6: Определить время жизни cookie и механизм определения expiry
- [ ] Subtask 0.7: Создать файл `docs/cursor-api-research.md` с результатами

**Пример структуры документации:**
```markdown
# Cursor API Research

## Endpoint
GET https://cursor.com/api/usage

## Headers
Cookie: WorkosCursorSessionToken=...

## Response (200 OK)
```json
{
  "usage": { ... },
  "limits": { ... },
  "resetAt": "..."
}
```

## Rate Limits
- 429 возвращается при > N запросов в минуту
- Retry-After: X секунд

## Cookie Lifetime
- Срок действия: ~30 дней (уточнить)
- Признак истечения: 401 Unauthorized
```

**Критерий завершения:** документация создана, команда понимает структуру API.

---

### [ ] Task 1 — Зафиксировать стратегию авторизации Cursor и контракт конфигурации

**Описание:** Cursor требует cookies-авторизацию. Нужно определить, как пользователь передаёт cookie, какие поля храним в конфиге и какие состояния авторизации должны быть видны в UI/CLI.

**Зависимости:** Task 0 (нужно знать какие cookies требуются)

**Подзадачи:**
- [ ] Subtask 1.1: Зафиксировать источник auth для v1.1: **ручной cookie** через UI + опционально импорт из **Copy as cURL**
- [ ] Subtask 1.2: Определить обязательные cookie-ключи (например `WorkosCursorSessionToken`), закрепить на основе Task 0
- [ ] Subtask 1.3: Использовать **канонический `AuthState`** (определён в Фазе 6): `setup_required`, `not_logged_in`, `token_expired`, `token_refresh_failed`, `rate_limited`, `provider_unavailable`, `ok`. Для Cursor актуальны все кроме `token_refresh_failed` (cookies не refresh'ятся автоматически)
- [ ] Subtask 1.4: Описать конфиг провайдера Cursor (enabled, endpoint, auth reference)
- [ ] Subtask 1.5: Явно указать: **поддерживается один профиль/аккаунт**
- [ ] Subtask 1.6: Описать краткие user-facing подсказки (message/action) для UI и CLI

**Пример (JSON, конфиг провайдера Cursor):**
```json
{
  "providers": {
    "Cursor": {
      "enabled": true,
      "endpoint": "https://cursor.com/api/usage",
      "auth": {
        "credentialKey": "cursor_session"
      }
    }
  }
}
```

> **Примечание:** Cookie хранится в secure storage, не в plaintext конфиге. `credentialKey` — ссылка на запись в credential store.

**Пример (C#, модели конфигурации):**
```csharp
public enum CursorCookieSource { Manual, Curl }

public sealed record CursorProviderConfig(
    bool Enabled,
    string Endpoint,
    CursorAuthConfig Auth
);

public sealed record CursorAuthConfig(
    CursorCookieSource CookieSource,
    string CredentialKey  // ссылка на secure storage
);
```

---

### [ ] Task 2 — Реализовать загрузку cookies (Credential Provider) с безопасным хранением

**Описание:** создать компонент, который возвращает валидный cookie header для Cursor, с безопасным хранением и понятными ошибками при отсутствии/просрочке.

> **Каноническое место реализации Secure Storage.** Абстракция `ISecureStorage` и платформенные реализации (`WindowsCredentialStorage`, `LinuxSecretStorage`) создаются здесь и переиспользуются в Фазах 6 и 8.

**Подзадачи:**
- [ ] Subtask 2.1: Реализовать `ICredentialProvider` для Cursor (`GetCookieAsync`)
- [ ] Subtask 2.2: Реализовать `ISecureStorage` абстракцию для credential store
- [ ] Subtask 2.3: Реализовать `WindowsCredentialStorage` (Windows Credential Manager / DPAPI)
- [ ] Subtask 2.4: Реализовать `LinuxSecretStorage` (libsecret / файл с ограниченными правами)
- [ ] Subtask 2.5: Поддержать `cookieSource=manual` (сохранение через UI в secure storage)
- [ ] Subtask 2.6: Добавить `cookieSource=curl` — парсинг `Cookie:` из **Copy as cURL**
- [ ] Subtask 2.7: Добавить валидацию cookie (не пустой, минимальный набор ключей)
- [ ] Subtask 2.8: Возвращать структурированную ошибку при отсутствии cookie (AuthState = setup_required/not_logged_in)

**Пример (C#, ISecureStorage):**
```csharp
public interface ISecureStorage
{
    Task<string?> GetAsync(string key, CancellationToken ct);
    Task SetAsync(string key, string value, CancellationToken ct);
    Task DeleteAsync(string key, CancellationToken ct);
}

// Windows implementation
public class WindowsCredentialStorage : ISecureStorage
{
    public async Task<string?> GetAsync(string key, CancellationToken ct)
    {
        // Использовать CredentialManager или DPAPI
        // NuGet: AdysTech.CredentialManager или ручная P/Invoke
    }
}
```

**Пример (C#, Cookie header + ошибка):**
```csharp
public async Task<string> GetCookieAsync(CancellationToken ct)
{
    var cookie = await _secureStorage.GetAsync(_cfg.Auth.CredentialKey, ct);
    if (string.IsNullOrWhiteSpace(cookie))
        throw new ProviderAuthException(AuthState.SetupRequired, "Cursor cookie is missing. Please connect Cursor in Settings.");
    return cookie;
}

var request = new HttpRequestMessage(HttpMethod.Get, _cfg.Endpoint);
request.Headers.Add("Cookie", await _cookieProvider.GetCookieAsync(ct));
```

**Пример (C#, парсинг cURL → Cookie):**
```csharp
public static string? ExtractCookieFromCurl(string curl)
{
    // Ищем заголовок Cookie: '...'
    var match = Regex.Match(curl, @"-H\s+['\""](Cookie|cookie):\s*(?<cookie>[^'\""]+)['\""]");
    return match.Success ? match.Groups["cookie"].Value.Trim() : null;
}
```

---

### [ ] Task 3 — Cursor API клиент + парсинг ответа usage

**Описание:** реализовать HTTP-клиент, который обращается к `cursor.com/api/usage`, парсит ответ и конвертирует в общий формат usage/лимитов.

**Зависимости:** Task 0 (структура ответа API)

**Подзадачи:**
- [ ] Subtask 3.1: Описать DTO ответа на основе Task 0 (JsonPropertyName)
- [ ] Subtask 3.2: Нормализовать единицы usage в общие `UsedTokens/LimitTokens`
- [ ] Subtask 3.3: Сформировать `UsageSnapshot` для моделей Cursor (provider="Cursor")
- [ ] Subtask 3.4: Обработать нестабильные поля (null/отсутствие) без падения
- [ ] Subtask 3.5: Реализовать exponential backoff при временных ошибках
- [ ] Subtask 3.6: Обработать Retry-After заголовок при 429

**Пример (C#, HTTP + парсинг через JsonDocument):**
```csharp
using var resp = await _http.SendAsync(request, ct);

if (resp.StatusCode == (HttpStatusCode)429)
{
    var retryAfter = resp.Headers.RetryAfter?.Delta ?? TimeSpan.FromSeconds(60);
    throw new RateLimitedException(retryAfter);
}

resp.EnsureSuccessStatusCode();

using var doc = JsonDocument.Parse(await resp.Content.ReadAsStringAsync(ct));
var root = doc.RootElement;

// NOTE: имена полей из Task 0 документации
var used = root.GetProperty("usage").GetProperty("usedTokens").GetInt32();
var limit = root.GetProperty("usage").GetProperty("limitTokens").GetInt32();

return new ProviderSnapshot(
    Provider: "Cursor",
    Model: root.GetProperty("model").GetString() ?? "unknown",
    UsedTokens: used,
    LimitTokens: limit
);
```

**Пример (C#, Retry-After обработка):**
```csharp
public class RateLimitedException : Exception
{
    public TimeSpan RetryAfter { get; }
    public RateLimitedException(TimeSpan retryAfter) => RetryAfter = retryAfter;
}
```

---

### [ ] Task 4 — Интегрировать Cursor в pipeline обновления и storage

**Описание:** подключить Cursor как полноценный провайдер в PollingService и обеспечить сохранение его данных в SQLite.

**Зависимости:** Task 0.4 (поддержка агрегации API)

**Подзадачи:**
- [ ] Subtask 4.1: Зарегистрировать `CursorUsageProvider` в реестре провайдеров
- [ ] Subtask 4.2: Поддержать `enabled=false` для отключения Cursor
- [ ] Subtask 4.3: Сохранять snapshot Cursor в `usage_snapshot`
- [ ] Subtask 4.4: **Решение по истории** (на основе Task 0.4):
  - Если API поддерживает агрегаты → маппить в `usage_rollup`
  - Если API НЕ поддерживает → формировать историю из периодических снапшотов (каждый час)
- [ ] Subtask 4.5: Реализовать выбранную стратегию истории
- [ ] Subtask 4.6: Отразить ошибки Cursor в общем статусе `/api/status`
- [ ] Subtask 4.7: Добавить rate limit awareness в scheduler (не опрашивать чаще чем раз в N секунд)

**Пример (C#, регистрация провайдера):**
```csharp
IReadOnlyList<IUsageProvider> providers = new IUsageProvider[]
{
    new ClaudeCodeProvider(...),
    new CodexCliProvider(...),
    new CursorUsageProvider(cursorCfg, httpClient, cookieProvider)
};
```

**Пример (C#, сохранение snapshot):**
```csharp
await _snapshotRepo.UpsertAsync(new UsageSnapshot(
    provider: "Cursor",
    model: snapshot.Model,
    usedTokens: snapshot.UsedTokens,
    limitTokens: snapshot.LimitTokens,
    fetchedAtUtc: DateTimeOffset.UtcNow
));
```

**Пример (C#, формирование истории из снапшотов):**
```csharp
// Если API не даёт агрегатов — сохраняем периодические снапшоты
// и строим историю по ним
public async Task<IReadOnlyList<HistoryPoint>> GetHistoryFromSnapshotsAsync(
    string provider, DateTimeOffset from, DateTimeOffset to)
{
    var snapshots = await _snapshotRepo.GetRangeAsync(provider, from, to);
    return snapshots
        .GroupBy(s => s.FetchedAtUtc.Date)
        .Select(g => new HistoryPoint(g.Key, g.Max(s => s.UsedTokens)))
        .ToList();
}
```

---

### [ ] Task 5 — Карта ошибок/авторизации и UI-состояния для Cursor

**Описание:** сопоставить ошибки Cursor API с понятными состояниями и показать их в UI/CLI.

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
- [ ] Subtask 5.1: Добавить `AuthState` в `UsageSnapshotDto` (или отдельный `ProviderStatusDto`)
- [ ] Subtask 5.2: Маппинг HTTP кодов и сетевых ошибок:
  - `401/403` → `not_logged_in` или `token_expired`
  - `429` → `rate_limited` (+ сохранить Retry-After)
  - `5xx` → `provider_unavailable`
  - Network errors (DNS, timeout, connection refused) → `provider_unavailable`
- [ ] Subtask 5.3: UI badge + helper-text (что сделать пользователю)
- [ ] Subtask 5.4: В popup добавить action "Reconnect Cursor" при ошибках auth
- [ ] Subtask 5.5: Показывать время до retry при rate_limited

**Пример (C#, маппинг ошибок с сетевыми):**
```csharp
AuthState MapAuth(Exception? ex, HttpResponseMessage? resp)
{
    if (ex is HttpRequestException or TaskCanceledException)
        return AuthState.ProviderUnavailable;

    if (resp is null)
        return AuthState.ProviderUnavailable;

    return resp.StatusCode switch
    {
        HttpStatusCode.Unauthorized or HttpStatusCode.Forbidden => AuthState.NotLoggedIn,
        (HttpStatusCode)429 => AuthState.RateLimited,
        >= HttpStatusCode.InternalServerError => AuthState.ProviderUnavailable,
        _ => AuthState.Ok
    };
}
```

**Пример (Vue, badge состояния):**
```ts
const statusLabel = computed(() => {
  switch (snapshot.authState) {
    case 'setup_required': return 'Connect Cursor';
    case 'token_expired': return 'Session expired — reconnect';
    case 'rate_limited': return `Rate limited (retry in ${snapshot.retryAfterSec}s)`;
    case 'provider_unavailable': return 'Cursor unavailable';
    default: return 'OK';
  }
});
```

---

### [ ] Task 6 — UI диалог подключения Cursor

**Описание:** создать пользовательский интерфейс для подключения Cursor (ввод cookie), чтобы пользователю не нужно было редактировать JSON вручную.

**🎨 Использовать:** `frontend-design` skill

**Подзадачи:**
- [ ] Subtask 6.1: Создать модальный диалог "Connect Cursor" в Settings
- [ ] Subtask 6.2: Добавить пошаговую инструкцию (как получить cookie из DevTools)
- [ ] Subtask 6.3: Поле ввода cookie с кнопкой "Paste"
- [ ] Subtask 6.4: Кнопка "Paste from cURL" с автоматическим парсингом
- [ ] Subtask 6.5: Валидация введённого cookie (проверить формат)
- [ ] Subtask 6.6: Тестовый запрос к API для проверки валидности cookie
- [ ] Subtask 6.7: Сохранение в secure storage при успехе
- [ ] Subtask 6.8: Кнопка "Disconnect" для удаления сохранённого cookie

**Пример (Vue, диалог подключения):**
```vue
<template>
  <Modal v-model="isOpen" title="Connect Cursor">
    <div class="space-y-4">
      <Alert type="info">
        <ol class="list-decimal ml-4 space-y-1">
          <li>Open <a href="https://cursor.com" target="_blank">cursor.com</a> and log in</li>
          <li>Open DevTools (F12) → Network tab</li>
          <li>Refresh the page and find any request</li>
          <li>Right-click → Copy as cURL</li>
          <li>Paste below</li>
        </ol>
      </Alert>

      <Textarea
        v-model="curlInput"
        placeholder="curl 'https://cursor.com/...' -H 'Cookie: ...'"
        rows="4"
      />

      <div class="flex gap-2">
        <Button @click="parseCurl" :disabled="!curlInput">
          Extract Cookie
        </Button>
        <Button @click="testConnection" :loading="testing" :disabled="!cookie">
          Test Connection
        </Button>
      </div>

      <Alert v-if="testResult" :type="testResult.success ? 'success' : 'error'">
        {{ testResult.message }}
      </Alert>
    </div>

    <template #footer>
      <Button variant="secondary" @click="isOpen = false">Cancel</Button>
      <Button @click="save" :disabled="!connectionValid">Save</Button>
    </template>
  </Modal>
</template>
```

**Пример (API endpoint для тестирования cookie):**
```csharp
[HttpPost("providers/cursor/test-auth")]
public async Task<IActionResult> TestCursorAuth([FromBody] TestAuthRequest req)
{
    try
    {
        var result = await _cursorProvider.TestConnectionAsync(req.Cookie);
        return Ok(new { success = true, message = "Connection successful" });
    }
    catch (ProviderAuthException ex)
    {
        return Ok(new { success = false, message = ex.Message, authState = ex.State });
    }
}
```

---

### [ ] Task 7 — Тесты, CLI-вывод и документация

**Описание:** закрепить поведение Cursor через тесты и обновить пользовательские инструкции.

**Подзадачи:**
- [ ] Subtask 7.1: Unit-тесты для парсинга Cursor API ответа
- [ ] Subtask 7.2: Unit-тесты маппинга ошибок в `AuthState`
- [ ] Subtask 7.3: Unit-тесты для парсинга cURL → Cookie
- [ ] Subtask 7.4: Unit-тесты для secure storage (mock)
- [ ] Subtask 7.5: Интеграционный тест с мок-сервером (200/401/429/500/timeout)
- [ ] Subtask 7.6: Обновить CLI `usagebar status` (отображение authState + message)
- [ ] Subtask 7.7: Документация: README секция "Connecting Cursor"
- [ ] Subtask 7.8: Troubleshooting: частые проблемы (cookie expired, rate limit)

**Пример (xUnit, маппинг статусов):**
```csharp
[Theory]
[InlineData(HttpStatusCode.Unauthorized, AuthState.NotLoggedIn)]
[InlineData(HttpStatusCode.Forbidden, AuthState.NotLoggedIn)]
[InlineData((HttpStatusCode)429, AuthState.RateLimited)]
[InlineData(HttpStatusCode.InternalServerError, AuthState.ProviderUnavailable)]
public void MapAuthState_HttpCodes_ReturnsCorrectState(HttpStatusCode code, AuthState expected)
{
    var resp = new HttpResponseMessage(code);
    MapAuth(null, resp).Should().Be(expected);
}

[Fact]
public void MapAuthState_NetworkError_ReturnsUnavailable()
{
    var ex = new HttpRequestException("Connection refused");
    MapAuth(ex, null).Should().Be(AuthState.ProviderUnavailable);
}
```

**Пример (xUnit, парсинг cURL):**
```csharp
[Theory]
[InlineData("curl 'https://x.com' -H 'Cookie: WorkosCursorSessionToken=abc123'", "WorkosCursorSessionToken=abc123")]
[InlineData("curl 'https://x.com' -H \"cookie: token=xyz\"", "token=xyz")]
[InlineData("curl 'https://x.com'", null)]
public void ExtractCookieFromCurl_ParsesCorrectly(string curl, string? expected)
{
    CurlParser.ExtractCookie(curl).Should().Be(expected);
}
```

**Пример (CLI JSON фрагмент):**
```json
{
  "provider": "Cursor",
  "model": "gpt-4o",
  "usedTokens": 12345,
  "limitTokens": 50000,
  "authState": "ok",
  "message": null,
  "retryAfterSec": null
}
```

**Пример (CLI при ошибке):**
```json
{
  "provider": "Cursor",
  "model": null,
  "usedTokens": null,
  "limitTokens": null,
  "authState": "token_expired",
  "message": "Session expired. Please reconnect Cursor in Settings or run: usagebar connect cursor",
  "retryAfterSec": null
}
```

---

## Диаграмма зависимостей задач

```
Task 0 (API Research)
    │
    ├──► Task 1 (Auth Strategy)
    │        │
    │        └──► Task 2 (Credential Provider)
    │                 │
    │                 └──► Task 3 (API Client)
    │                          │
    │                          └──► Task 4 (Pipeline Integration)
    │                                   │
    └──────────────────────────────────►├──► Task 5 (Error Mapping)
                                        │
                                        └──► Task 6 (UI Dialog)
                                                 │
                                                 └──► Task 7 (Tests & Docs)
```

---

## Чеклист готовности фазы

- [ ] Task 0: API задокументирован в `docs/cursor-api-research.md`
- [ ] Task 1-2: Cookie безопасно хранится в OS credential store
- [ ] Task 3-4: Cursor отображается в `/api/status` и UI таблице
- [ ] Task 5: Все состояния ошибок имеют понятные сообщения
- [ ] Task 6: Пользователь может подключить Cursor через UI
- [ ] Task 7: Тесты проходят, документация обновлена

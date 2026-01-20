# Фаза 6. Мульти-провайдерность v1.2+ (Gemini CLI, Claude Web/API)

**Цель:** подключить OAuth-провайдеры и покрыть основные сценарии авторизации.

**Результат:** Gemini CLI и Claude Web/API дают usage в UI/CLI; есть стабильная обработка токенов и ошибок.

**Риски/зависимости:** сложность OAuth, срок жизни токенов, возможные изменения в механиках провайдеров, **отсутствие публичного OAuth у Claude (может потребоваться cookies-подход как у Cursor)**.

---

## Предусловия (из Фаз 1-5)

Перед началом Фазы 6 должны быть готовы:
- [ ] Базовая архитектура провайдеров (`IUsageProvider` + реестр)
- [ ] Общая модель статусов `AuthState` и отображение ошибок в UI/CLI
- [ ] Refresh pipeline (`PollingService`) + хранение snapshot/history
- [ ] Рабочие MVP-провайдеры (Claude Code, Codex) для проверки совместимости
- [ ] **Рабочий CursorProvider (cookies auth) как референс для Claude Web**

---

## Порядок выполнения задач

```
Task 0 (исследование)
    ↓
Task 1 (стратегия) → Task 2 (OAuth-слой)
                          ↓
              ┌───────────┴───────────┐
              ↓                       ↓
         Task 3 (Gemini creds)   Task 5 (Claude auth)
              ↓                       ↓
         Task 4 (Gemini usage)   Task 6 (Claude usage)
              └───────────┬───────────┘
                          ↓
                    Task 7 (интеграция)
```

**Параллельно:** Tasks 3-4 и Tasks 5-6 можно выполнять параллельно после завершения Task 2.

---

## Список задач

Ниже — детальный план работ по Фазе 6 с задачами, подзадачами и примерами кода. Формулировки ориентированы на стек: **.NET sidecar + Tauri v2 + Vue UI**.

---

### [ ] Task 0 — Исследование и валидация API endpoints (BLOCKER)

**Описание:** перед началом разработки необходимо исследовать реальные API и OAuth-механизмы провайдеров. Без этого Tasks 3-6 невозможны.

**Подзадачи:**
- [ ] Subtask 0.1: Проверить наличие публичного usage API у Gemini и документировать endpoint/формат
- [ ] Subtask 0.2: Определить источник данных Claude Web — OAuth или cookies (как Cursor)
- [ ] Subtask 0.3: Локализовать файлы OAuth-кредов Gemini CLI на Windows и Linux
- [ ] Subtask 0.4: Определить требуемые scopes для Gemini и Claude (если OAuth)
- [ ] Subtask 0.5: Создать spike/PoC для каждого провайдера (minimal HTTP request)
- [ ] Subtask 0.6: Задокументировать результаты исследования в `docs/providers/gemini.md` и `docs/providers/claude-web.md`

**Ожидаемый результат:**
- Документация с endpoint URLs, форматом ответов, примерами запросов
- Решение: OAuth vs cookies для каждого провайдера
- Go/No-go решение по каждому провайдеру

**Пример (структура документации):**
```markdown
# Gemini Usage API

## Endpoint
GET https://generativelanguage.googleapis.com/v1/usage (?)

## Auth
Bearer token from Gemini CLI credentials

## Response format
{
  "usage": [...],
  "limits": {...}
}

## Credentials location
- Linux: ~/.config/gemini/credentials.json (?)
- Windows: %APPDATA%\gemini\credentials.json (?)
```

---

### [ ] Task 1 — Зафиксировать OAuth-стратегию, конфигурацию и состояния для Gemini/Claude

**Описание:** определить, как проходит OAuth, какие данные храним в конфиге, какие состояния авторизации показываем пользователю.

**Подзадачи:**
- [ ] Subtask 1.1: Зафиксировать, что **Gemini CLI** получает usage через **API endpoint** с OAuth-токенами (без парсинга локальных логов)
- [ ] Subtask 1.2: Для Gemini использовать **OAuth-креды Gemini CLI** как основной источник (опциональный fallback: gcloud ADC)
- [ ] Subtask 1.3: Для **Claude Web** — определить подход на основе результатов Task 0:
  - Если OAuth доступен: loopback redirect + PKCE
  - Если только cookies: реализовать по аналогии с CursorProvider
  - Device-code — только как fallback для headless CLI
- [ ] Subtask 1.4: Зафиксировать **канонический** набор `AuthState` (используется во всех фазах):
  - `setup_required`, `not_logged_in`, `token_expired`, `token_refresh_failed`, `rate_limited`, `provider_unavailable`, `ok`
  - **Примечание:** Это единый источник истины для всех провайдеров (Фазы 5, 6, 8)
- [ ] Subtask 1.5: Описать схему конфигурации (`auth.mode`, `scopes`, `redirect_uri`, `pkce`, `tokenStore`) и user-facing подсказки

**Пример (JSON, конфиг провайдеров OAuth):**
```json
{
  "providers": {
    "Gemini": {
      "enabled": true,
      "auth": {
        "mode": "gemini_cli",
        "scopes": ["https://www.googleapis.com/auth/cloud-platform"],
        "tokenStore": "keychain"
      }
    },
    "ClaudeWeb": {
      "enabled": true,
      "auth": {
        "mode": "loopback_pkce | cookies",
        "clientId": "...",
        "redirectUri": "http://127.0.0.1:8765/callback",
        "scopes": ["usage:read"],
        "pkce": true,
        "tokenStore": "keychain"
      }
    }
  }
}
```

**Пример (C#, модель AuthState):**
```csharp
public enum AuthState
{
    Ok,
    SetupRequired,
    NotLoggedIn,
    TokenExpired,
    TokenRefreshFailed,
    RateLimited,
    ProviderUnavailable
}
```

---

### [ ] Task 2 — Реализовать общий OAuth-слой: токены, secure storage, refresh

**Описание:** сделать единый механизм хранения/обновления токенов, чтобы не дублировать логику в каждом провайдере.

> **Зависимость от Фазы 5:** Используется `ISecureStorage` (реализован в Task 2 Фазы 5). `ITokenStore` является обёрткой над `ISecureStorage` для OAuth-токенов.

**Подзадачи:**
- [ ] Subtask 2.1: Описать модель токена (`access_token`, `refresh_token`, `expires_at_utc`, `scope`)
- [ ] Subtask 2.2: Реализовать `ITokenStore` как обёртку над `ISecureStorage` (из Фазы 5)
- [ ] Subtask 2.3: Фолбек: защищённый JSON-файл (только если keychain недоступен)
- [ ] Subtask 2.4: Реализовать `OAuthClient` с refresh-логикой, retry/backoff
- [ ] Subtask 2.5: Маппинг ошибок refresh → `AuthState.TokenRefreshFailed`
- [ ] Subtask 2.6: **Реализовать lock/semaphore для предотвращения concurrent refresh requests**
- [ ] Subtask 2.7: **Обработка revocation — сброс токена и переход в `NotLoggedIn`**
- [ ] Subtask 2.8: **UI/CLI уведомление о необходимости повторной авторизации**
- [ ] Subtask 2.9: **Structured logging для auth events (login, refresh, error, revoke)**

**Пример (C#, модель токена + store):**
```csharp
public sealed record OAuthToken(
    string AccessToken,
    string? RefreshToken,
    DateTimeOffset ExpiresAtUtc,
    string Scope
);

public interface ITokenStore
{
    Task SaveAsync(string providerKey, OAuthToken token, CancellationToken ct);
    Task<OAuthToken?> LoadAsync(string providerKey, CancellationToken ct);
    Task ClearAsync(string providerKey, CancellationToken ct);
}
```

**Пример (C#, concurrent refresh protection):**
```csharp
private readonly SemaphoreSlim _refreshLock = new(1, 1);

public async Task<OAuthToken> GetValidTokenAsync(string providerKey, CancellationToken ct)
{
    var token = await _store.LoadAsync(providerKey, ct);
    if (token is null)
        throw new ProviderAuthException(AuthState.SetupRequired, "Token not found");

    if (token.ExpiresAtUtc > DateTimeOffset.UtcNow.AddMinutes(2))
        return token;

    // Prevent concurrent refresh requests
    await _refreshLock.WaitAsync(ct);
    try
    {
        // Re-check after acquiring lock (another thread might have refreshed)
        token = await _store.LoadAsync(providerKey, ct);
        if (token is not null && token.ExpiresAtUtc > DateTimeOffset.UtcNow.AddMinutes(2))
            return token;

        return await _oauthClient.RefreshAsync(providerKey, token!, ct);
    }
    finally
    {
        _refreshLock.Release();
    }
}
```

**Пример (C#, auth event logging):**
```csharp
_logger.LogInformation("Auth event: {Event} for provider {Provider}", "refresh_started", providerKey);
_logger.LogWarning("Auth event: {Event} for provider {Provider}, reason: {Reason}", "token_revoked", providerKey, reason);
```

---

### [ ] Task 3 — Gemini CLI: чтение OAuth-кредов CLI и получение access token

**Описание:** обеспечить доступ к Gemini usage API через OAuth-креды Gemini CLI (без парсинга локальных логов).

**Подзадачи:**
- [ ] Subtask 3.1: Найти/описать источник OAuth-кредов Gemini CLI (путь/формат) — **на основе Task 0**
- [ ] Subtask 3.2: Верифицировать наличие `refresh_token` и `client_id`
- [ ] Subtask 3.3: Обменять `refresh_token` на `access_token` через Google token endpoint
- [ ] Subtask 3.4: Опционально поддержать `auth.mode = gcloud_adc` как fallback
- [ ] Subtask 3.5: Отсутствие кредов → `AuthState.SetupRequired` + подсказка `gemini login`

**Пример (C#, загрузка кредов через абстракцию):**
```csharp
var creds = await _geminiCredSource.LoadAsync(ct);
if (string.IsNullOrWhiteSpace(creds.RefreshToken))
    throw new ProviderAuthException(AuthState.SetupRequired, "Gemini CLI creds missing refresh_token");
```

**Пример (C#, обмен refresh_token на access_token):**
```csharp
var form = new Dictionary<string, string>
{
    ["client_id"] = creds.ClientId,
    ["client_secret"] = creds.ClientSecret,
    ["refresh_token"] = creds.RefreshToken,
    ["grant_type"] = "refresh_token"
};

using var resp = await _http.PostAsync(tokenEndpoint, new FormUrlEncodedContent(form), ct);
resp.EnsureSuccessStatusCode();
```

---

### [ ] Task 4 — Gemini Usage Provider: запросы и нормализация данных (per-model)

**Описание:** реализовать клиент к usage-эндпоинту Gemini и конвертацию данных в общий `UsageSnapshot` с разбивкой по моделям.

**Подзадачи:**
- [ ] Subtask 4.1: Уточнить endpoint/формат ответа Gemini usage и наличие per-model данных — **на основе Task 0**
- [ ] Subtask 4.2: Реализовать `GeminiUsageClient` с Bearer token
- [ ] Subtask 4.3: Нормализовать единицы (tokens/credits) к `UsedTokens/LimitTokens` или `Units`
- [ ] Subtask 4.4: Обеспечить **разбивку по моделям** (если API агрегирован — вызвать per-model endpoints или выполнить доп. запросы)
- [ ] Subtask 4.5: Обработать 401/403/429/5xx через `AuthState`/`ProviderUnavailable`

**Пример (C#, HTTP запрос с Bearer token):**
```csharp
var token = await _tokenService.GetValidTokenAsync("Gemini", ct);
var req = new HttpRequestMessage(HttpMethod.Get, _cfg.Endpoint);
req.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token.AccessToken);

using var resp = await _http.SendAsync(req, ct);
```

**Пример (C#, маппинг ответа в snapshot):**
```csharp
return new UsageSnapshot(
    provider: "Gemini",
    model: modelName,
    usedTokens: used,
    limitTokens: limit,
    fetchedAtUtc: DateTimeOffset.UtcNow
);
```

---

### [ ] Task 5 — Claude Web/API: авторизация (OAuth или cookies)

**Описание:** подключить авторизацию для Claude Web/API. Подход определяется результатами Task 0.

**Подзадачи:**
- [ ] Subtask 5.1: **Определить источник данных Claude на основе Task 0** (OAuth vs cookies)
- [ ] Subtask 5.2: **Если cookies** — реализовать по аналогии с CursorProvider:
  - Извлечение session cookies из браузера
  - Валидация и refresh cookies
  - Хранение в secure storage
- [ ] Subtask 5.3: **Если OAuth** — реализовать loopback redirect + PKCE как основной flow
- [ ] Subtask 5.4: Добавить fallback device-code для headless CLI (если провайдер поддерживает)
- [ ] Subtask 5.5: Попытаться прочитать OAuth-креды Claude CLI (если они уже сохранены в keychain)
- [ ] Subtask 5.6: Эндпоинты sidecar для старта/завершения auth (например `POST /auth/claude/start`)
- [ ] Subtask 5.7: Сохранить токены/cookies в `ITokenStore` и поддержать refresh
- [ ] Subtask 5.8: Ошибки авторизации → `AuthState.NotLoggedIn` / `TokenExpired`

**Пример (C#, PKCE — если OAuth):**
```csharp
var codeVerifier = Pkce.GenerateCodeVerifier();
var codeChallenge = Pkce.GenerateCodeChallenge(codeVerifier);

var authUrl = QueryHelpers.AddQueryString(_cfg.AuthUrl, new Dictionary<string, string>
{
    ["response_type"] = "code",
    ["client_id"] = _cfg.ClientId,
    ["redirect_uri"] = _cfg.RedirectUri,
    ["code_challenge_method"] = "S256",
    ["code_challenge"] = codeChallenge,
    ["scope"] = string.Join(" ", _cfg.Scopes)
});
```

**Пример (C#, cookies — если как Cursor):**
```csharp
// Аналогично CursorProvider из Фазы 5
var cookies = await _cookieExtractor.ExtractAsync("claude.ai", ct);
if (cookies is null || !cookies.IsValid)
    throw new ProviderAuthException(AuthState.NotLoggedIn, "Claude session cookies not found");
```

---

### [ ] Task 6 — Claude Usage Provider: запросы и нормализация данных (per-model)

**Описание:** реализовать клиент к usage-эндпоинту Claude Web/API и нормализовать данные под общий формат с разбивкой по моделям.

**Подзадачи:**
- [ ] Subtask 6.1: Уточнить endpoint/формат usage и наличие per-model данных — **на основе Task 0**
- [ ] Subtask 6.2: Реализовать `ClaudeUsageClient` с Bearer token или cookies (в зависимости от Task 5)
- [ ] Subtask 6.3: Сопоставить лимиты/окна (5h, weekly) с данными Claude API
- [ ] Subtask 6.4: Обеспечить **разбивку по моделям** (если API агрегирован — использовать доп. запросы)
- [ ] Subtask 6.5: Обработать отсутствие лимитов (если нет limit в ответе)
- [ ] Subtask 6.6: Стабильная обработка ошибок: 401/403/429/5xx

**Пример (C#, обработка ошибок):**
```csharp
AuthState MapAuth(HttpStatusCode code) => code switch
{
    HttpStatusCode.Unauthorized or HttpStatusCode.Forbidden => AuthState.NotLoggedIn,
    (HttpStatusCode)429 => AuthState.RateLimited,
    >= HttpStatusCode.InternalServerError => AuthState.ProviderUnavailable,
    _ => AuthState.Ok
};
```

---

### [ ] Task 7 — Интеграция в pipeline, UI/CLI, тесты и документацию

**Описание:** подключить новые провайдеры к общему pipeline, обновить UI/CLI и зафиксировать тесты.

**Подзадачи:**
- [ ] Subtask 7.1: Зарегистрировать `GeminiUsageProvider` и `ClaudeWebUsageProvider` в реестре
- [ ] Subtask 7.2: Обновить `/api/status` и DTO (добавить `authState`, `message`, `actions`)
- [ ] Subtask 7.3: UI: кнопки `Connect Gemini` / `Connect Claude` + отображение ошибок (**🎨 Использовать:** `frontend-design` skill)
- [ ] Subtask 7.4: CLI: `usagebar auth gemini|claude` (открыть браузер, показать URL, статус)
- [ ] Subtask 7.5: Unit-тесты для токен-обновления и маппинга ошибок
- [ ] Subtask 7.6: Интеграционные тесты с мок-серверами OAuth/usage
- [ ] Subtask 7.7: Документация: шаги авторизации и troubleshooting
- [ ] Subtask 7.8: **Миграция конфигурации при обновлении версии (v1.1 → v1.2)**

**Пример (C#, регистрация провайдеров):**
```csharp
IReadOnlyList<IUsageProvider> providers = new IUsageProvider[]
{
    new ClaudeCodeProvider(...),
    new CodexCliProvider(...),
    new CursorUsageProvider(...),
    new GeminiUsageProvider(geminiCfg, tokenService, httpClient),
    new ClaudeWebUsageProvider(claudeCfg, tokenService, httpClient)
};
```

**Пример (Vue, кнопка подключения):**
```vue
<button @click="connect('gemini')">Connect Gemini</button>
<button @click="connect('claude')">Connect Claude</button>
```

**Пример (CLI, запуск auth):**
```bash
usagebar auth gemini
usagebar auth claude
```

**Пример (C#, миграция конфига):**
```csharp
public class ConfigMigrator
{
    public Config Migrate(Config old)
    {
        if (old.Version < new Version(1, 2))
        {
            // Add new provider sections
            old.Providers["Gemini"] ??= new ProviderConfig { Enabled = false };
            old.Providers["ClaudeWeb"] ??= new ProviderConfig { Enabled = false };
            old.Version = new Version(1, 2);
        }
        return old;
    }
}
```

---

## Критерии завершения фазы

- [ ] Task 0 завершён, все открытые вопросы закрыты
- [ ] Gemini CLI даёт usage в UI и CLI
- [ ] Claude Web/API даёт usage в UI и CLI (OAuth или cookies)
- [ ] Токены хранятся в secure storage (keychain/credential manager)
- [ ] Refresh токенов работает автоматически
- [ ] Ошибки авторизации отображаются понятно для пользователя
- [ ] Unit и интеграционные тесты проходят
- [ ] Документация по авторизации готова

---

## Открытые вопросы (закрыть в Task 0)

1) Точный endpoint и формат ответа usage для **Gemini API** (per-model поля, лимиты, units).
2) Точный endpoint и формат ответа usage для **Claude Web/API** (per-model поля, лимиты, окна).
3) Где именно хранит OAuth-креды **Gemini CLI** на Windows/Linux (путь/формат) и есть ли различия.
4) Какие официальные scopes требуются для чтения usage по Gemini/Claude.
5) **Есть ли у Claude публичный OAuth или только cookies-подход (как Cursor)?**

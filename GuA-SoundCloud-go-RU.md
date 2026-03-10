# RU
## GuA SoundCloud Wiki для Go

Добро пожаловать в официальную Wiki библиотеки **GuA SoundCloud SDK для Go**. Этот SDK предоставляет надежный и идиоматичный способ интеграции процесса авторизации SoundCloud OAuth 2.0 в ваши Go-приложения. На этой странице описаны следующие компоненты:

* [GetAuthURL() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go-RU#getauthurl-authsoundcloud)
* [ExchangeCodeForToken() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go-RU#exchangecodefortoken-authsoundcloud)
* [TokenResponse (Struct)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go-RU#tokenresponse-struct)
* [RefreshToken() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go-RU#refreshtoken-authsoundcloud)
* [SignOut() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go-RU#signout-authsoundcloud)

---

### GetAuthURL() (AuthSoundCloud)

Метод вызывается на инициализированном экземпляре `AuthSoundCloud`.

<details>
<summary>Подробное описание значений инициализации:</summary>

* **ClientID** — ваш Client ID, который можно найти в [списке ваших приложений](https://soundcloud.com/you/apps).
* **ClientSecret** — ваш Client Secret, доступный в [списке ваших приложений](https://soundcloud.com/you/apps).
* **RedirectURI** — ваш зарегистрированный Redirect URI из [списка приложений](https://soundcloud.com/you/apps).

</details>

Метод `GetAuthURL()` является точкой входа в процесс авторизации. Поскольку Go часто используется в бэкенде или CLI-инструментах, эта функция генерирует URL и необходимые данные PKCE, которые вам нужно обработать самостоятельно.

<details>
<summary>Что делает функция:</summary>

1. **Генерация PKCE (Proof Key for Code Exchange)**:

* Создает уникальный `CodeVerifier` (криптографически безопасную случайную строку) и производный от него `CodeChallenge`.
* Это гарантирует безопасность обмена: только ваш экземпляр приложения сможет получить токен по коду.

2. **Генерация State**:

* Создает случайную строку `State` для предотвращения CSRF-атак.

3. **Сборка URL авторизации**:

* Собирает ссылку на `https://secure.soundcloud.com/authorize`, подставляя ваши параметры `client_id`, `redirect_uri`, `response_type=code`, `code_challenge` и `state`.

4. **Возврат AuthData**:

* Вместо открытия браузера (что зависит от среды выполнения), функция возвращает структуру `AuthData`, содержащую URL и значения, которые вам нужно сохранить на время редиректа.

</details>

**Пример использования:**

```go
scAuth := auth.NewAuth("ваш_client_ID", "ваш_client_secret", "ваш_redirect_uri")

authData, err := scAuth.GetAuthURL()
if err != nil {
    log.Fatal(err)
}

// Перенаправьте пользователя по адресу authData.URL
// Сохраните authData.CodeVerifier и authData.State для следующего шага

```

---

### ExchangeCodeForToken() (AuthSoundCloud)

Функция принимает: `code` (string), `codeVerifier` (string).

<details>
<summary>Подробное описание передаваемых значений:</summary>

* **code** — временный код авторизации, полученный из параметров запроса после редиректа SoundCloud.
* **codeVerifier** — уникальная строка, сгенерированная на предыдущем шаге (`GetAuthURL`). Она должна совпадать с той, что использовалась для создания challenge.

</details>

Метод `ExchangeCodeForToken()` — это финальный этап процесса OAuth 2.0 PKCE. Он обменивает временный код на постоянный токен доступа.

<details>
<summary>Что делает функция:</summary>

1. **Проверка PKCE**:

* Включает `code_verifier` в запрос, чтобы доказать, что запрос на обмен исходит от того же приложения, которое инициировало авторизацию.

2. **Безопасный POST-запрос**:

* Отправляет `POST` запрос на `https://secure.soundcloud.com/oauth/token` в формате `application/x-www-form-urlencoded`.

3. **Обработка ответа**:

* Парсит JSON-ответ в структуру `TokenResponse`.
* Если сервер возвращает статус, отличный от 200 OK, функция возвращает ошибку с описанием.

</details>

**Пример использования:**

```go
// code: получен из редиректа пользователя
// verifier: извлечен из вашего временного хранилища (сессия/кэш)
tokenResponse, err := scAuth.ExchangeCodeForToken(code, verifier)
if err != nil {
    log.Fatalf("Ошибка обмена: %v", err)
}

fmt.Println("Access Token:", tokenResponse.AccessToken)

```

---

### TokenResponse (Struct)

Это модель, возвращаемая функциями `ExchangeCodeForToken` и `RefreshToken`. Она содержит основные данные, необходимые для выполнения авторизованных запросов к API SoundCloud.

<details>
<summary>Подробное описание полей:</summary>

* **AccessToken** (string) — токен для запросов к API. Используйте его в заголовке как `Authorization: OAuth <token>`.
* **ExpiresIn** (int) — время жизни токена в секундах.
* **RefreshToken** (string) — токен для получения нового access токена, когда текущий истечет.
* **Scope** (string) — права доступа, предоставленные пользователем.
* **TokenType** (string) — обычно "Bearer".

</details>

Объект `TokenResponse` автоматически заполняется данными из JSON-ответа сервера авторизации SoundCloud.

<details>
<summary>Для чего нужна структура:</summary>

1. **JSON Mapping**:

* Сопоставляет ключи сервера (например, `access_token`) с экспортируемыми полями Go с помощью тегов структур.

2. **Готовность к хранению**:

* Структуру легко сериализовать в JSON для сохранения в базе данных или кэше сессий.

</details>

**Пример использования:**

```go
if tokenResponse != nil {
    saveToDatabase(tokenResponse.AccessToken, tokenResponse.RefreshToken)
}

```

---

### RefreshToken() (AuthSoundCloud)

Функция принимает: `refreshToken` (string).

<details>
<summary>Подробное описание передаваемого значения:</summary>

* **refreshToken** — строка refresh-токена, которую вы сохранили при предыдущем обмене или обновлении.

</details>

Метод `RefreshToken()` используется для получения нового токена доступа, когда текущий истекает, не заставляя пользователя снова проходить через браузерную авторизацию.

<details>
<summary>Что делает функция:</summary>

1. **Создание запроса на обновление**:

* Подготавливает POST-запрос с параметром `grant_type=refresh_token`.

2. **Аутентификация**:

* Подписывает запрос вашими `client_id` и `client_secret`.

3. **Обновление данных**:

* Возвращает новый `TokenResponse` с обновленным `access_token` и, возможно, новым `refresh_token`.

</details>

**Пример использования:**

```go
newToken, err := scAuth.RefreshToken(savedRefreshToken)
if err != nil {
    log.Println("Пользователю нужно войти заново:", err)
}

```

---

### SignOut() (AuthSoundCloud)

Функция принимает: `accessToken` (string).

<details>
<summary>Подробное описание передаваемого значения:</summary>

* **accessToken** — текущий токен доступа пользователя, который должен быть аннулирован.

</details>

Метод `SignOut()` используется для безопасного завершения сессии на сервере SoundCloud.

<details>
<summary>Что делает функция:</summary>

1. **Подготовка запроса**:

* Упаковывает `access_token` в JSON-тело запроса.

2. **Отзыв сессии**:

* Отправляет POST-запрос на `https://secure.soundcloud.com/sign-out`.

3. **Обработка статуса**:

* Возвращает `true`, если статус ответа `200 OK` или `401 Unauthorized` (последнее означает, что токен уже недействителен, что также считается успехом выхода).

</details>

**Пример использования:**

```go
success, err := scAuth.SignOut(token)
if success {
    deleteLocalSession()
}

```
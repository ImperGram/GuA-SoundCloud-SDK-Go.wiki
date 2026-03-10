# EN
## GuA SoundCloud Wiki for Go

Welcome to the official wiki for the **GuA SoundCloud SDK for Go**. This library provides a robust, idiomatic way to integrate SoundCloud's OAuth 2.0 flow into your Go applications. This page describes the following components:

* [GetAuthURL() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go#getauthurl-authsoundcloud)
* [ExchangeCodeForToken() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go#exchangecodefortoken-authsoundcloud)
* [TokenResponse (Struct)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go#tokenresponse-struct)
* [RefreshToken() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go#refreshtoken-authsoundcloud)
* [SignOut() (AuthSoundCloud)](https://github.com/ImperGram/GuA-SoundCloud-SDK-Go/wiki/GuA-SoundCloud-go#signout-authsoundcloud)

---

### GetAuthURL() (AuthSoundCloud)

The method is called on an initialized `AuthSoundCloud` instance.

<details>
<summary>Detailed description of the initialization values:</summary>

* **ClientID** - your client ID value, available in [your app list](https://soundcloud.com/you/apps).
* **ClientSecret** - your client secret value, available in [your app list](https://soundcloud.com/you/apps).
* **RedirectURI** - your registered redirect URI, available in [your app list](https://soundcloud.com/you/apps).

</details>

The `GetAuthURL()` method is the entry point to the authorization process. Since Go is often used in backends or CLI tools, this function generates the URL and the necessary PKCE data for you to handle.

<details>
<summary>What the function does:</summary>

1. **Generate PKCE (Proof Key for Code Exchange)**:

* Creates a unique `CodeVerifier` (a cryptographically secure random string) and its derivative, `CodeChallenge`.
* This ensures a secure exchange where only your application instance can claim the token.

2. **Generate State**:

* Creates a random `State` string to prevent CSRF attacks.

3. **Construct Authorize URL**:

* Assembles the link to `https://secure.soundcloud.com/authorize` with your `client_id`, `redirect_uri`, `response_type=code`, `code_challenge`, and `state`.

4. **Return AuthData**:

* Instead of launching a browser (which is environment-specific), it returns an `AuthData` struct containing the URL and the values you need to persist during the redirect.

</details>

**Usage example:**

```go
scAuth := auth.NewAuth("your_client_ID", "your_client_secret", "your_redirect_uri")

authData, err := scAuth.GetAuthURL()
if err != nil {
    log.Fatal(err)
}

// Redirect your user to authData.URL
// Store authData.CodeVerifier and authData.State for the next step

```

---

### ExchangeCodeForToken() (AuthSoundCloud)

The function accepts: `code` (string), `codeVerifier` (string).

<details>
<summary>Detailed description of each passed value:</summary>

* **code** - the temporary authorization code received from the SoundCloud redirect URL query parameters.
* **codeVerifier** - the unique string generated in the previous step (`GetAuthURL`). This must match the one used to create the challenge.

</details>

The `ExchangeCodeForToken()` method is the final step of the OAuth 2.0 PKCE process. It exchanges the temporary code for a permanent access token.

<details>
<summary>What the function does:</summary>

1. **Verify PKCE**:

* It includes the `code_verifier` in the request to prove the exchange request is legitimate.

2. **Secure POST Request**:

* Sends a `POST` request to `https://secure.soundcloud.com/oauth/token` using `application/x-www-form-urlencoded` format.

3. **Handle Response**:

* Parses the JSON response into a `TokenResponse` struct.
* If the server returns a non-200 status code, it returns a formatted error.

</details>

**Usage example:**

```go
// code: received from the user's redirect
// verifier: retrieved from your temporary storage (session/cache)
tokenResponse, err := scAuth.ExchangeCodeForToken(code, verifier)
if err != nil {
    log.Fatalf("Exchange failed: %v", err)
}

fmt.Println("Access Token:", tokenResponse.AccessToken)

```

---

### TokenResponse (Struct)

This is the model returned by the `ExchangeCodeForToken` and `RefreshToken` functions. It contains the essential data needed to make authorized requests to the SoundCloud API.

<details>
<summary>Detailed description of each field:</summary>

* **AccessToken** (string) - The token used for API requests. Include it as `Authorization: OAuth <token>`.
* **ExpiresIn** (int) - The lifetime of the token in seconds.
* **RefreshToken** (string) - A token used to obtain a new access token when the current one expires.
* **Scope** (string) - The permissions granted by the user.
* **TokenType** (string) - Typically "Bearer".

</details>

The `TokenResponse` object is automatically unmarshaled from the SoundCloud OAuth server's JSON response.

<details>
<summary>What the struct does:</summary>

1. **JSON Mapping**:

* Maps raw keys like `access_token` and `refresh_token` to Go-style exported fields using struct tags.

2. **Persistence Ready**:

* Designed to be serialized to JSON or stored in a database for session management.

</details>

**Usage example:**

```go
if tokenResponse != nil {
    saveToDatabase(tokenResponse.AccessToken, tokenResponse.RefreshToken)
}

```

---

### RefreshToken() (AuthSoundCloud)

The function accepts: `refreshToken` (string).

<details>
<summary>Detailed description of the passed value:</summary>

* **refreshToken** - the refresh token string you saved during the previous token exchange.

</details>

The `RefreshToken()` method obtains a new access token without requiring the user to re-authorize through the browser.

<details>
<summary>What the function does:</summary>

1. **Create Refresh Request**:

* Prepares a POST request with `grant_type=refresh_token`.

2. **Authentication**:

* Authenticates the request using your `client_id` and `client_secret`.

3. **Update Tokens**:

* Returns a new `TokenResponse` containing a fresh `access_token` and potentially a new `refresh_token`.

</details>

**Usage example:**

```go
newToken, err := scAuth.RefreshToken(savedRefreshToken)
if err != nil {
    log.Println("User needs to log in again:", err)
}

```

---

### SignOut() (AuthSoundCloud)

The function accepts: `accessToken` (string).

<details>
<summary>Detailed description of the passed value:</summary>

* **accessToken** - the user's current access token to be invalidated.

</details>

The `SignOut()` method securely terminates the session on the SoundCloud server.

<details>
<summary>What the function does:</summary>

1. **Prepare Request**:

* Encodes the `access_token` into a JSON body.

2. **Revoke Session**:

* Sends a POST request to `https://secure.soundcloud.com/sign-out`.

3. **Status Handling**:

* Returns `true` if the status is `200 OK` or `401 Unauthorized` (the latter implies the token is already gone).

</details>

**Usage example:**

```go
success, err := scAuth.SignOut(token)
if success {
    deleteLocalSession()
}

```
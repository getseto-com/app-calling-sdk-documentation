# Obtaining a Calling JWT From Your Backend

Use this guide when you need a Calling JWT for `activateUser()` or `activateAdmin()`.

This flow is shared by both the Flutter SDK and the Web SDK.

## Why this is a backend flow

The Calling JWT is issued by the App Calling API `POST /api/auth/token` endpoint.
That endpoint requires your tenant `ApiKey` and `ApiSecret`.

Your backend must call this endpoint on behalf of your app because `ApiSecret` is sensitive.

Never expose `ApiSecret` in a frontend application, browser bundle, mobile app, desktop app, or any other client-side code.

## Required flow

1. Your frontend authenticates with your own backend.
2. Your backend decides which App Calling role the current user should use: `user` or `admin`.
3. Your backend calls the App Calling API `POST /api/auth/token` endpoint with `ApiKey`, `ApiSecret`, `UserId`, and `Role`.
4. The App Calling API returns a Calling JWT.
5. Your backend returns only the Calling JWT, and optionally its expiry, to the frontend.
6. Your frontend passes that JWT to the SDK using `activateUser(jwt)` or `activateAdmin(jwt)`.

## Endpoint

- Method: `POST`
- Path: `/api/auth/token`
- Caller: your backend only
- Content-Type: `application/json`

Use the API base URL corresponding to the one your SDK is using. The base URL must not end with `/api`.

## Request body

The auth endpoint expects this JSON shape:

```json
{
  "ApiKey": "your-tenant-api-key",
  "ApiSecret": "your-tenant-api-secret",
  "UserId": "user-123",
  "Role": "user"
}
```

### Fields

- `ApiKey`: Your tenant API key.
- `ApiSecret`: Your tenant API secret. Store this only on your backend.
- `UserId`: The unique user identity that should be embedded into the JWT.
- `Role`: Must be `user` or `admin`.

The token role must match the SDK activation method:

- Use a `user` token with `activateUser(jwt)`.
- Use an `admin` token with `activateAdmin(jwt)`.

## cURL example

This example is intentionally language-independent so you can implement the same backend call in any stack.

```bash
curl --request POST "${APP_CALLING_API_BASE_URL}/api/auth/token" \
  --header "Content-Type: application/json" \
  --data "{\"ApiKey\":\"your-tenant-api-key\",\"ApiSecret\":\"your-tenant-api-secret\",\"UserId\":\"user-123\",\"Role\":\"user\"}"
```

Example admin token request:

```bash
curl --request POST "${APP_CALLING_API_BASE_URL}/api/auth/token" \
  --header "Content-Type: application/json" \
  --data "{\"ApiKey\":\"your-tenant-api-key\",\"ApiSecret\":\"your-tenant-api-secret\",\"UserId\":\"admin-1\",\"Role\":\"admin\"}"
```

## Response

Successful responses return JSON like this:

```json
{
  "Token": "eyJhbGciOi...",
  "ExpiresIn": 3600
}
```

- `Token` is the access JWT. Pass this exact value to the SDK as `jwt` or use it immediately as a Bearer token on protected API requests.
- `ExpiresIn` is 3,600 seconds (60 minutes). The JWT includes a session ID (`sid`) and a unique token ID (`jti`).

Do not send the `ApiSecret` to the frontend. Only return the issued JWT and any metadata you want the client to know, such as the expiry time.

## Frontend usage

After your backend returns the token, use it in the SDK:

```ts
await AppCalling.activateUser(jwt);
```

```ts
await AppCalling.activateAdmin(jwt);
```

```dart
await AppCalling.activateUser(jwt);
```

```dart
await AppCalling.activateAdmin(jwt);
```

### Recommended SDK integration

Give the SDK a function that obtains a fresh JWT from your backend for the currently signed-in application user. Register it during initialization to support cold starts, and optionally override it for a specific activation.

```dart
Future<String> fetchCallingJwt() => myBackend.getCallingJwt();

await AppCalling.initialize(
  const AppCallingConfig(environment: AppEnvironment.uat),
  onTokenRequired: fetchCallingJwt,
);
await AppCalling.activateUser(
  await fetchCallingJwt(),
  onTokenRequired: fetchCallingJwt,
);
// The same named argument works with AppCalling.activateAdmin().
```

```ts
const fetchCallingJwt = () => myBackend.getCallingJwt();

await AppCalling.initialize({
  environment: 'Uat',
  onTokenRequired: fetchCallingJwt,
});
await AppCalling.activateAdmin(await fetchCallingJwt(), {
  onTokenRequired: fetchCallingJwt,
});
// The same options argument works with AppCalling.activateUser().
```

During activation the SDK enrolls a refresh token and keeps using the original access JWT. It refreshes credentials five minutes before access expiry while active, before authenticated requests as needed, and on resume or restoration. The SDK retries a request once if the API rejected it specifically for access expiry. Rotation preserves the existing call, device registration, and LiveKit connection.

A refresh token expires after 30 days without a successful refresh. Each successful rotation starts a new 30-day window, so an active session has no absolute lifetime limit. After the window closes, the optional callback can establish a new session for the same tenant, user, and role. The callback also supports an initial JWT that has expired or was issued before the session migration. Without a successful callback, obtain a fresh JWT and call the appropriate activation method again. Flutter exposes restoration and refresh authentication failures through `authenticationError` and `error$`. Web exposes the latest such failure through `getAuthenticationError()`.

If your application has already restored a session for the signed-in user, it can continue using that session. A fresh JWT is needed for a new activation.

The SDK calls the callback only when it needs a new JWT. An unavailable or failed callback surfaces `AuthenticationException` with SDK code `AUTH_REQUIRED`. A temporary failure keeps the stored credentials and allows another attempt on a later app resume or initialization after a 30-second cooldown shared by engines or tabs using the same credentials. The SDK holds the authentication lock until the callback settles. Explicit logout, remote revocation, refresh-token reuse, and credentials whose session row has been deleted require explicit activation with a fresh JWT.

### Restoration, incoming calls, and logout

- Initialization can restore stored sessions with an expired access JWT. Flutter uses platform secure storage and refreshes as needed for incoming call actions. The original incoming-call deadline and permission flow still apply, including over the lock screen. An expired or revoked session stops making its device reachable. Other eligible sessions remain reachable according to the tenant's device policy.
- Web uses origin-scoped IndexedDB and Web Locks to share and rotate browser credentials across tabs. These browser APIs require a supported secure context for persistent sharing. When either API is unavailable, credentials stay in page memory. Treat the web origin and its scripts as trusted because same-origin scripts can access browser-managed SDK credentials.
- Call `await sdk.deactivate()` on logout. It cleans up the call and device, clears local credentials, and requests server revocation. If the server cannot be reached, the call rejects and local credentials are still cleared. For remote invalidation, use `POST /api/auth/revoke-user` from your backend. Backgrounding, locking the screen, ordinary disposal, and changes in tab visibility allow the session to be restored later.

## Direct API integration

Call `POST /api/auth/token` with the existing request and pass `Authorization: Bearer <Token>` on protected requests. Request a fresh JWT before the 60-minute expiry and use it for subsequent requests, including the usual `POST /api/device/heartbeat` for the same device. When both sessions are unenrolled and the tenant, user and role match, the heartbeat binds an already active device with active presence to the newer session. Regular JWT renewal requires no additional registration or presence activation.

Initial activation and reactivation still use the presence activation endpoint, which applies the tenant's `SingleDevice`, `MultiDevice`, or `SingleDevicePerPlatform` policy. A heartbeat leaves deactivated devices and revoked or deleted associations ineligible. Session enrollment is optional for direct consumers. Clients that enroll can use `/api/auth/refresh` to rotate credentials within the same session.

## Session endpoints

Use HTTPS and the same API base URL as token issuance. Authentication responses are marked private to the caller with `Cache-Control: no-store`.

| POST endpoint | Authentication and request | Success |
| --- | --- | --- |
| `/api/auth/token` | Customer backend sends `ApiKey`, `ApiSecret`, `UserId`, `Role` | `{ "Token": "...", "ExpiresIn": 3600 }` |
| `/api/auth/session` | Send the initial access JWT in `Authorization: Bearer …`. Empty body. Enroll once per initial JWT. | `{ "RefreshToken": "...", "RefreshExpiresAt": "<UTC ISO 8601>" }`. Continue using the same access JWT. |
| `/api/auth/refresh` | Send `{ "RefreshToken": "...", "RequestId": "..." }`. Omit the Authorization header. `RequestId` is optional. | `{ "Token": "...", "ExpiresIn": 3600, "RefreshToken": "...", "RefreshExpiresAt": "<UTC ISO 8601>" }` |
| `/api/auth/revoke` | Send a valid access JWT as Bearer with an empty body, or omit Authorization and send `{ "RefreshToken": "...", "RequestId": "..." }`. Refresh credentials let you revoke after access expiry. | `{ "Success": true, "Message": "", "Data": null }`. Repeating revocation with the same still-recognized credential is safe. |
| `/api/auth/revoke-user` | Customer backend sends `{ "ApiKey": "...", "ApiSecret": "...", "UserId": "..." }`. The API limits revocation to that tenant. | `{ "Success": true, "Message": "", "Data": null }` |

Always replace both stored credentials together after a successful rotation. For optional lost-response recovery, generate a private, random, 32-byte base64url `RequestId` without padding and save it with the current refresh token before sending the request. Retry with that exact pair within two minutes. The API can return the original rotation response while the successor is still current. Use the JWT's `exp` claim for its original expiry. The replay keeps the original sliding expiry. Other reuse of the immediately previous token revokes the session. Older tokens and unrecognized hashes are rejected as invalid and leave the session unchanged. If the first enrollment response is lost, explicitly activate with a newly issued JWT.

### Authentication errors

The API returns the existing `ErrorCode`, `ErrorState`, and `Message` fields.

| HTTP | ErrorCode | Meaning |
| --- | --- | --- |
| 401 | 1001 | Missing or invalid authentication credentials |
| 401 | 1017 | Access JWT expired. SDKs can refresh and retry once. |
| 401 | 1018 | Refresh session expired. Obtain a fresh JWT. |
| 401 | 1019 | Authentication session revoked. Explicitly authenticate again. |
| 401 | 1020 | A legacy JWT must be replaced with a newly issued Calling JWT. |
| 401 | 1021 | Immediately previous refresh token reused outside the permitted retry. The session was revoked. |
| 400 | 1006 | Refresh enrollment is unavailable for this JWT. |
| 422 | 1003 or 1004 | Invalid input or missing required value. |

### Customer migration

Upgrade the SDK and coordinate the rollout with your App Calling API operator. Cached legacy access JWTs are rejected at API cutover. Your backend can keep the existing token endpoint integration and issue fresh JWTs as users return. Older SDK releases can use newly issued JWTs for up to 60 minutes, but cannot refresh automatically, recover an expired access JWT on incoming calls, or request server-side revocation on logout. Upgrade them to keep long-running calls and incoming-call availability supported after access expiry. Direct API clients should update their renewal schedule to the reported `ExpiresIn`.

## Security notes

- Keep `ApiKey` and `ApiSecret` in secure server-side configuration.
- Do not generate Calling JWTs in browser or mobile code.
- Do not hardcode `ApiSecret` into app binaries, JavaScript bundles, or source code shipped to users.
- Your backend should validate the signed-in user before requesting a Calling JWT for that identity.

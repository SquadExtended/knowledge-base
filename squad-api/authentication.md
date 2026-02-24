# EOS Authentication

To interact with Squad's backend, your application must first authenticate with Epic Online Services (EOS) by impersonating the game client. This is a multi-step process that uses a Steam session ticket as proof of game ownership.

### The Handshake Flow

1.  **Get a Steam Session Ticket:** Using a headless Steam client (like `steam-user`), log in and request an auth session ticket for Squad (AppID `393380`). This ticket is a cryptographic proof that you are a legitimate user.

2.  **Exchange Ticket for EOS Token:** Send a `POST` request to the EOS OAuth endpoint. This trades your Steam ticket for a temporary EOS Bearer token.

**Endpoint**
```
https://api.epicgames.dev/auth/v1/oauth/token
```

**Required Headers**
*   `Authorization`: A `Basic` auth header containing the game's hardcoded client ID and secret.
*   `Content-Type`: `application/x-www-form-urlencoded`

**Request Body**
The body must contain these specific fields:
*   `grant_type`: `external_auth`
*   `external_auth_type`: `steam_session_ticket`
*   `external_auth_token`: The Steam ticket from Step 1, converted to a hex string.
*   `deployment_id`: `5dee4062a90b42cd98fcad618b6636c2` (This is Squad's specific ID).

A successful exchange will return a JSON object containing an `access_token`. This token must be included as a `Bearer` token in the `Authorization` header for all subsequent API calls.
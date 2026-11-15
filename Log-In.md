## Authentication: POST `/v1/auth/login`

Authenticate your account by sending a JSON payload with your login credentials.

### Request

* **Method:** `POST`
* **Endpoint:** `[https://api.codetorch.net/v1/auth/login](https://api.codetorch.net/v1/auth/login)`
* **Content-Type:** `application/json`

#### Example Payload

```json
{
  "identifier": "CodeTorch",
  "password": "correcthorsebatterystaple"
}

```

*NOTE: This is not the real password of CodeTorch*

---

### Response

A successful request returns an access token along with any achievement progress gained:

```json
{
  "access_token": "abcdefghijklmnop...",
  "achievement_progress_gained": null
}

```

> **Important:** Save the `access_token` from the response body! You must include it in the headers of subsequent authenticated requests. Additionally, the server automatically sets a `refresh_token` cookie under the `.codetorch.net` domain.
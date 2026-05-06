# Authentication

Magni uses JWT bearer tokens. There is no token expiry by default.

---

## First-time setup

### Check if setup is needed

```
GET /api/auth/setup-required
```

**Response**
```json
{ "required": true }
```

Returns `true` if no users exist yet. Use this on app launch to decide whether to show setup vs login.

---

### Create the first account

```
POST /api/auth/setup
```

Only works when `setup-required` returns `true`. Blocked once any user exists.

**Body**
```json
{
  "email": "admin@example.com",
  "password": "minimum8chars",
  "display_name": "Sauron"
}
```

**Response** — `201 Created`
```json
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

---

## Login

```
POST /api/auth/login
```

**Body**
```json
{
  "email": "admin@example.com",
  "password": "yourpassword"
}
```

**Response** — `200 OK`
```json
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

**Errors**
- `401` — Invalid credentials
- `403` — Account disabled

---

## Get current user

```
GET /api/auth/me
```

**Headers** — `Authorization: Bearer <token>`

**Response**
```json
{
  "id": "uuid",
  "email": "admin@example.com",
  "display_name": "Sauron",
  "created_at": "2026-05-01T00:00:00Z"
}
```

---

## Mobile client flow

```
App launch
  → GET /api/auth/setup-required
  → if required: show setup screen → POST /api/auth/setup → store token
  → if not required: show login screen → POST /api/auth/login → store token
  → all subsequent requests: Authorization: Bearer <stored_token>
```

Store the token in the platform's secure storage:
- iOS: `SecureStore` (Expo) or Keychain
- Android: `SecureStore` (Expo) or Keystore

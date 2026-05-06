# Mobile App Guide

This guide covers everything needed to connect a React Native / Expo mobile app to the Magni server.

---

## Connection requirements

- Server must be running HTTPS (self-signed cert for local, Let's Encrypt for production)
- iOS requires HTTPS for all non-localhost connections by default (App Transport Security)
- Android requires HTTPS for API level 28+ (Android 9+) by default

For local development with a self-signed cert, see [trusting the cert on devices](https://github.com/AshenKeep/Magni/wiki/Home#trust-on-devices).

---

## App startup flow

```
1. Load stored server URL and token from secure storage
2. If no token: show login/setup screen
3. GET /api/auth/setup-required
   → true:  show setup screen
   → false: show login screen
4. On login success: store token securely
5. All API calls: Authorization: Bearer <token>
6. On 401 response: clear token, redirect to login
```

---

## Recommended storage (Expo)

```js
import * as SecureStore from 'expo-secure-store';

// Store
await SecureStore.setItemAsync('magni_token', token);
await SecureStore.setItemAsync('magni_server_url', 'https://your-server:8443');

// Read
const token = await SecureStore.getItemAsync('magni_token');
const baseUrl = await SecureStore.getItemAsync('magni_server_url');
```

---

## Base API client

```ts
const BASE = await SecureStore.getItemAsync('magni_server_url');

async function request<T>(path: string, init?: RequestInit): Promise<T> {
  const token = await SecureStore.getItemAsync('magni_token');
  const res = await fetch(`${BASE}/api${path}`, {
    ...init,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...init?.headers,
    },
  });
  if (!res.ok) {
    const err = await res.json().catch(() => ({ detail: 'Request failed' }));
    throw new Error(err.detail ?? 'Unknown error');
  }
  if (res.status === 204) return undefined as T;
  return res.json();
}
```

---

## Key flows

### Start a workout from a template

```
1. POST /api/templates/{id}/start  → { workout_id }
2. PATCH /api/workouts/{workout_id} { started_at: now().toISOString() }
3. Navigate to logger screen with workout_id
4. For each set: PATCH /api/workouts/{workout_id}/sets/{set_id} { is_done: true, reps: X, weight_kg: Y }
5. On finish: PATCH /api/workouts/{workout_id} { ended_at: now(), duration_seconds: elapsed }
```

### Start a blank workout

```
1. POST /api/workouts/ { title, started_at }
2. POST /api/workouts/{id}/sets for each exercise/set added
3. PATCH /api/workouts/{id} { ended_at, duration_seconds } on finish
```

### Calendar / schedule

```
GET /api/workouts/?from_date=<day_start>&to_date=<day_end>&limit=200
```

A workout with `ended_at: null` and no sets = **planned** (show differently).
A workout with `ended_at` set = **completed**.

---

## Multi-user

The server fully supports multiple users. Each user's data is isolated. The mobile app just needs to:
- Store the token per user (or per server URL + user combo)
- Handle 401 by clearing the token and re-prompting login
- No changes needed on the server side

---

## Planned additions (before app release)

- `GET /api/sync?since=<timestamp>` — delta sync endpoint for offline support
- Device registration for push notifications
- Refresh tokens

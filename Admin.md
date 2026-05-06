# Admin

All admin endpoints require authentication. There is currently no role distinction — any logged-in user can access admin endpoints. Role-based access is planned for a future release.

---

## User management

### List users

```
GET /api/admin/users
```

**Response** — array
```json
[
  {
    "id": "uuid",
    "email": "user@example.com",
    "display_name": "Sauron",
    "is_active": true,
    "created_at": "2026-05-01T00:00:00Z"
  }
]
```

---

### Create user

```
POST /api/admin/users
```

**Body**
```json
{
  "email": "newuser@example.com",
  "display_name": "Gandalf",
  "password": "minimum8chars"
}
```

**Response** — `201 Created` — user object

**Errors**
- `400` — Email already registered
- `422` — Password too short (min 8 chars)

---

### Toggle user active/disabled

```
PATCH /api/admin/users/{user_id}/toggle-active
```

Disabled users cannot log in (`403` on login attempt).

**Response**
```json
{ "email": "user@example.com", "is_active": false }
```

---

### Delete user

```
DELETE /api/admin/users/{user_id}
```

**Response** — `204 No Content`

**Errors**
- `400` — Cannot delete your own account
- `404` — User not found

---

### Reset password

```
POST /api/admin/users/reset-password
```

**Body**
```json
{
  "email": "user@example.com",
  "new_password": "newpassword123"
}
```

**Response**
```json
{ "status": "ok" }
```

---

## Backup

### Get backup status

```
GET /api/admin/backup/status
```

**Response**
```json
{
  "last_backup_at": "2026-05-06T02:00:00Z",
  "last_backup_size_bytes": 45000,
  "backup_count": 7,
  "schedule": "0 2 * * *",
  "retention_days": 30,
  "include_media": false
}
```

---

### Trigger backup

```
POST /api/admin/backup/run
```

**Body** (optional)
```json
{ "include_media": true }
```

**Response**
```json
{ "filename": "magni_backup_2026-05-06T02-00-00.tar.gz", "size_bytes": 45000 }
```

---

### List backups

```
GET /api/admin/backup/list
```

**Response** — array
```json
[
  {
    "filename": "magni_backup_2026-05-06T02-00-00.tar.gz",
    "size_bytes": 45000,
    "created_at": "2026-05-06T02:00:00Z"
  }
]
```

---

### Restore backup

```
POST /api/admin/backup/restore/{filename}
```

Restores the database from the named backup file. **Overwrites current data.**

**Response**
```json
{ "status": "restored", "filename": "magni_backup_..." }
```

---

### Delete backup

```
DELETE /api/admin/backup/{filename}
```

**Response** — `204 No Content`

---

### Get/update backup settings

```
GET  /api/admin/backup/settings
PATCH /api/admin/backup/settings
```

**PATCH body** (all optional)
```json
{
  "retention_days": 30,
  "include_media": false
}
```

---

## API keys

### List configured keys

```
GET /api/admin/api-keys
```

Returns provider names with masked previews. Never returns full keys.

---

### Save API key

```
POST /api/admin/api-keys
```

**Body**
```json
{
  "provider": "ascendapi",
  "api_key": "your-key-here"
}
```

**Providers:** `ascendapi`, `workoutx`

---

### Delete API key

```
DELETE /api/admin/api-keys/{provider}
```

**Response** — `204 No Content`

# Exercises

The exercise library is shared across all users (not user-scoped). Exercises can be seeded from external APIs or created manually.

---

## List exercises

```
GET /api/exercises/?limit=100&offset=0&search=bench&muscle_group=chest
```

| Param | Type | Notes |
|---|---|---|
| `limit` | int | Default 100, max 500 |
| `offset` | int | Pagination |
| `search` | string | Name search |
| `muscle_group` | string | Filter by category |

**Response** — array of [ExerciseResponse](#exerciseresponse)

---

## Get exercise

```
GET /api/exercises/{exercise_id}
```

**Response** — [ExerciseResponse](#exerciseresponse)

---

## Create exercise (manual)

```
POST /api/exercises/
```

**Body**
```json
{
  "name": "Barbell Back Squat",
  "muscle_group": "legs",
  "muscle_groups": "[\"legs\",\"glutes\"]",
  "secondary_muscles": "[\"core\",\"lower back\"]",
  "equipment": "barbell",
  "notes": "Keep chest up",
  "instructions": "Step 1...",
  "gif_url": "https://example.com/squat.gif"
}
```

**Response** — `201 Created` — [ExerciseResponse](#exerciseresponse)

---

## Update exercise

```
PATCH /api/exercises/{exercise_id}
```

**Response** — [ExerciseResponse](#exerciseresponse)

---

## Upload exercise image

```
POST /api/exercises/{exercise_id}/upload-image
Content-Type: multipart/form-data
```

Accepts PNG, JPG, GIF, WEBP up to 5MB. Saved to server media storage.

**Form field:** `file`

**Response**
```json
{ "gif_url": "/media/exercises/manual_<id>.jpg" }
```

---

## ExerciseResponse

```json
{
  "id": "uuid",
  "name": "Barbell Back Squat",
  "muscle_group": "legs",
  "muscle_groups": "[\"legs\",\"glutes\"]",
  "secondary_muscles": "[\"core\",\"lower back\"]",
  "equipment": "barbell",
  "notes": null,
  "instructions": null,
  "gif_url": "https://cdn.example.com/squat.gif",
  "video_url": null,
  "source": "ascendapi",
  "ascendapi_id": "abc123",
  "workoutx_id": null,
  "created_at": "2026-05-01T00:00:00Z"
}
```

---

## Muscle group categories

```
chest · back · shoulders · arms · legs · glutes · core · cardio · full body · other
```

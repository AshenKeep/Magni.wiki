# Workouts

All workout endpoints are scoped to the authenticated user. Users cannot see each other's workouts.

---

## List workouts

```
GET /api/workouts/?limit=20&offset=0&from_date=<ISO>&to_date=<ISO>
```

| Param | Type | Default | Notes |
|---|---|---|---|
| `limit` | int | 20 | Max 500 |
| `offset` | int | 0 | Pagination |
| `from_date` | ISO datetime | — | Filter start (inclusive) |
| `to_date` | ISO datetime | — | Filter end (inclusive) |

**Response** — array of [WorkoutResponse](#workoutresponse)

**Mobile tip:** For a calendar view, pass `from_date` and `to_date` as local-midnight boundaries. For activity feed, omit date filters and paginate with `limit`/`offset`.

---

## Get workout

```
GET /api/workouts/{workout_id}
```

**Response** — [WorkoutResponse](#workoutresponse)

---

## Create workout

```
POST /api/workouts/
```

**Body**
```json
{
  "title": "Workout 6 May",
  "started_at": "2026-05-06T09:00:00Z"
}
```

`started_at` defaults to now if omitted.

**Response** — `201 Created` — [WorkoutResponse](#workoutresponse)

---

## Update workout

```
PATCH /api/workouts/{workout_id}
```

All fields optional. Send only what changed.

**Body**
```json
{
  "title": "Leg Day",
  "started_at": "2026-05-06T09:00:00Z",
  "ended_at": "2026-05-06T10:15:00Z",
  "duration_seconds": 4500,
  "notes": "Felt strong today"
}
```

**Response** — [WorkoutResponse](#workoutresponse)

---

## Finish a workout

Patch with `ended_at` and `duration_seconds`:

```json
{
  "ended_at": "2026-05-06T10:15:00Z",
  "duration_seconds": 4500
}
```

---

## Delete workout

```
DELETE /api/workouts/{workout_id}
```

**Response** — `204 No Content`

---

## Save workout as template

```
POST /api/workouts/{workout_id}/save-as-template
```

Converts a completed workout into a reusable template.

**Response**
```json
{ "template_id": "uuid" }
```

---

## WorkoutResponse

```json
{
  "id": "uuid",
  "title": "Leg Day",
  "started_at": "2026-05-06T09:00:00Z",
  "ended_at": "2026-05-06T10:15:00Z",
  "duration_seconds": 4500,
  "notes": null,
  "avg_heart_rate": null,
  "calories_burned": null,
  "sets": [ /* WorkoutSetResponse array */ ]
}
```

A workout with `ended_at: null` and empty `sets` is a **planned** workout (scheduled from a template). A workout with `ended_at: null` and sets present is **in progress**.

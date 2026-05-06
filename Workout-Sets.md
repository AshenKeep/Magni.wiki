# Workout Sets

Sets belong to a workout and record the actual logged data per exercise.

---

## Add set to workout

```
POST /api/workouts/{workout_id}/sets
```

**Body**
```json
{
  "exercise_id": "uuid",
  "set_number": 1,
  "log_type": "strength",
  "reps": 10,
  "weight_kg": 60.0,
  "duration_seconds": null,
  "distance_m": null,
  "pace_seconds_per_km": null,
  "incline_pct": null,
  "laps": null,
  "avg_heart_rate": null,
  "calories": null,
  "rpe": null,
  "notes": null
}
```

**`log_type` values:**
- `strength` — reps, weight_kg, rpe
- `cardio` — duration_seconds, distance_m, pace_seconds_per_km, incline_pct, laps, avg_heart_rate, calories
- `mobility` — duration_seconds, rpe, notes

**Response** — `201 Created` — [WorkoutSetResponse](#workoutsetresponse)

---

## Update set

```
PATCH /api/workouts/{workout_id}/sets/{set_id}
```

All fields optional. Send only what changed — including `is_done` to mark a set complete.

**Body**
```json
{
  "reps": 8,
  "weight_kg": 62.5,
  "is_done": true
}
```

**Response** — [WorkoutSetResponse](#workoutsetresponse)

---

## Delete set

```
DELETE /api/workouts/{workout_id}/sets/{set_id}
```

**Response** — `204 No Content`

---

## WorkoutSetResponse

```json
{
  "id": "uuid",
  "exercise_id": "uuid",
  "set_number": 1,
  "log_type": "strength",
  "reps": 10,
  "weight_kg": 60.0,
  "duration_seconds": null,
  "distance_m": null,
  "pace_seconds_per_km": null,
  "incline_pct": null,
  "laps": null,
  "avg_heart_rate": null,
  "calories": null,
  "is_done": true,
  "rpe": null,
  "notes": null,
  "logged_at": "2026-05-06T09:15:00Z"
}
```

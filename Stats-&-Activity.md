# Stats & Activity

---

## Daily stats

Returns per-day activity data (Garmin sync or manual entry) for the last N days.

```
GET /api/stats/daily?days=30
```

| Param | Default | Notes |
|---|---|---|
| `days` | 30 | Number of days to return |

**Response** — array, newest first
```json
[
  {
    "date": "2026-05-06",
    "steps": 8420,
    "active_calories": 380,
    "resting_hr": 58,
    "sleep_hours": 7.5,
    "active_minutes": 45,
    "floors": 12
  }
]
```

All fields except `date` may be `null` if no data was recorded for that day.

---

## Dashboard summary

```
GET /api/stats/dashboard
```

**Response**
```json
{
  "total_workouts": 42,
  "workouts_this_week": 3,
  "current_streak_days": 5,
  "avg_workout_duration_seconds": 3240,
  "steps_today": 6200,
  "resting_hr_today": 57,
  "calories_today": 290
}
```

Garmin fields (`steps_today`, `resting_hr_today`, `calories_today`) are `null` if no Garmin data is configured.

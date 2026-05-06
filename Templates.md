# Templates

Templates are reusable workout plans. Starting a template creates a new workout pre-populated with the template's exercises and target sets.

---

## List templates

```
GET /api/templates/
```

**Response** — array of [TemplateResponse](#templateresponse)

---

## Get template

```
GET /api/templates/{template_id}
```

**Response** — [TemplateResponse](#templateresponse)

---

## Create template

```
POST /api/templates/
```

**Body**
```json
{
  "name": "Push Day A",
  "notes": "Chest, shoulders, triceps"
}
```

**Response** — `201 Created` — [TemplateResponse](#templateresponse)

---

## Update template

```
PATCH /api/templates/{template_id}
```

**Body**
```json
{
  "name": "Push Day A (heavy)",
  "notes": "Updated notes"
}
```

**Response** — [TemplateResponse](#templateresponse)

---

## Delete template

```
DELETE /api/templates/{template_id}
```

**Response** — `204 No Content`

---

## Add exercise to template

```
POST /api/templates/{template_id}/exercises
```

**Body**
```json
{
  "exercise_id": "uuid",
  "log_type": "strength",
  "order": 0,
  "notes": "2 min rest",
  "sets": [
    {
      "set_number": 1,
      "log_type": "strength",
      "target_reps": 10,
      "target_weight_kg": 60.0
    },
    {
      "set_number": 2,
      "log_type": "strength",
      "target_reps": 10,
      "target_weight_kg": 60.0
    }
  ]
}
```

**Response** — `201 Created` — [TemplateExerciseResponse](#templateexerciseresponse)

---

## Update exercise in template

```
PATCH /api/templates/{template_id}/exercises/{te_id}
```

**Body** — all optional
```json
{
  "log_type": "strength",
  "notes": "Pause at bottom",
  "sets": [ /* replaces all sets */ ]
}
```

**Response** — [TemplateExerciseResponse](#templateexerciseresponse)

---

## Remove exercise from template

```
DELETE /api/templates/{template_id}/exercises/{te_id}
```

**Response** — `204 No Content`

---

## Start workout from template

Creates a new workout pre-populated with sets from the template.

```
POST /api/templates/{template_id}/start
```

**Response** — `201 Created`
```json
{ "workout_id": "uuid" }
```

After receiving `workout_id`, PATCH the workout's `started_at` to the intended start time (or `now()` when the user actually begins).

---

## TemplateResponse

```json
{
  "id": "uuid",
  "name": "Push Day A",
  "notes": "Chest, shoulders, triceps",
  "created_at": "2026-05-01T00:00:00Z",
  "exercises": [
    {
      "id": "uuid",
      "exercise_id": "uuid",
      "log_type": "strength",
      "order": 0,
      "notes": "2 min rest",
      "sets": [
        {
          "id": "uuid",
          "set_number": 1,
          "log_type": "strength",
          "target_reps": 10,
          "target_weight_kg": 60.0,
          "target_duration_seconds": null,
          "target_distance_m": null,
          "target_pace_seconds_per_km": null,
          "target_incline_pct": null,
          "target_laps": null,
          "target_avg_heart_rate": null,
          "target_calories": null,
          "notes": null
        }
      ]
    }
  ]
}
```

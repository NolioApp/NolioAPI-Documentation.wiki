# Research API Documentation


---

## Base URL

```
https://www.nolio.io/api/research/
```

*(Throughout the doc we show paths relative to the base URL.)*

---

## Authentication

| Header             | Example                       |
| ------------------ | ----------------------------- |
| `Bearer` | `Bearer: abcd1234…` |

Every request **must** include a valid research token.  Unauthenticated requests return **401 Unauthorized**.

---

## Throttling

All routes are protected by a throttle.  If the limit is exceeded you will receive **429 Too Many Requests** with a `Retry-After` header.

---

## Date range parameters

Endpoints that list events support two optional **query‑string** parameters:

| Parameter | Format       | Description                                         |
| --------- | ------------ | --------------------------------------------------- |
| `from`    | `YYYY-MM-DD` | Start date (inclusive).                             |
| `to`      | `YYYY-MM-DD` | End date (inclusive).  Cannot be after research end |

If either date is badly formatted the API returns **400**.

Example:

```bash
GET /trainings/42/?from=2025-01-01&to=2025-01-31
```

---

## Standard response codes

| Code | Meaning                             |
| ---- | ----------------------------------- |
| 200  | Success (GET)                       |
| 201  | Created / updated / deleted         |
| 400  | Bad request (malformed JSON, etc.)  |
| 401  | Missing or invalid token            |
| 403  | Permission denied (wrong user/team) |
| 404  | Not found                           |
| 429  | Rate limit hit                      |

---

## Endpoint quick reference

| Method | Path                                               | Purpose                            |
| ------ | -------------------------------------------------- | ---------------------------------- |
| GET    | `/participants/`                                   | List all participant IDs           |
| GET    | `/groups/`                                         | List groups with members           |
| POST   | `/update/groups/`                                  | Bulk‑assign participants to groups |
| POST   | `/create/message/`                                 | Send message(s) to athletes/groups |
| GET    | `/trainings/{user_id}/`                            | Completed trainings                |
| GET    | `/competitions/{user_id}/`                         | Completed competitions             |
| GET    | `/notes/{user_id}/`                                | Athlete notes                      |
| GET    | `/planned/notes/{user_id}/`                        | Planned athletes notes             |
| GET    | `/training/{pk}/streams/`                          | Data streams for a workout         |
| GET    | `/metrics/{user_id}/`                              | User metrics                       |
| POST   | `/create/training/planned/{user_id}/`              | Create a planned training          |
| POST   | `/create/competition/planned/{user_id}/`           | Create a planned competition       |
| POST   | `/create/note/planned/{user_id}/`                  | Create a planned note              |
| POST   | `/create/trainingplan/`                            | Create a training plan             |
| POST   | `/update/training/planned/{user_id}/`              | Update a planned training          |
| POST   | `/update/competition/planned/{user_id}/`           | Update a planned competition       |
| POST   | `/update/note/planned/{user_id}/`                  | Update a planned note              |
| POST   | `/update/trainingplan/{user_id}/{plan_id}/`        | Update a training plan             |
| POST   | `/delete/training/planned/{user_id}/`              | Delete a planned training          |
| POST   | `/delete/competition/planned/{user_id}/{plan_id}/` | Delete a planned competition       |
| POST   | `/delete/note/planned/{user_id}/{plan_id}/`        | Delete a planned note              |
| POST   | `/delete/trainingplan/{user_id}/{plan_id}/`        | Delete a training plan             |

Detailed behaviour for each route is documented below.

---

## 1. Participants

### `GET /participants/`

Returns every athlete involved in the research project.

```json
{
  "participants": [
    { "nolio_id": 123 },
    { "nolio_id": 456 }
  ]
}
```

---

## 2. Groups

### `GET /groups/`

```json
{
  "groups": [
    {
      "id": 1,
      "name": "Control",
      "participants": [123, 456]
    }
  ]
}
```

### `POST /update/groups/`

Assign / remove users in bulk.

Exemple of body of POST to send

```json
{
  "users": [123,456],   // required – participant IDs
  "groups": [1,3]       // required – group IDs
}
```

Returns **201** with empty body.

---

## 3. Achieved & planned calendar events

Replace `{user_id}` with the athlete’s Nolio ID.

### Shared query parameters

`from`, `to` (see **Date range** section).

### Shared response format

```json
{
  "event": [ /* list of event objects */ ]
}
```

Each object mirrors the regular Nolio JSON but **user / sport_user / is_competition** fields are stripped.

### Endpoints

| Completed                      | Planned                                             |
| ------------------------------ | --------------------------------------------------- |
| `GET /trainings/{user_id}/`    | `GET /planned/trainings/{user_id}/` *[disabled]*    |
| `GET /competitions/{user_id}/` | `GET /planned/competitions/{user_id}/` *[disabled]* |
| `GET /notes/{user_id}/`        | `GET /planned/notes/{user_id}/`                     |

*(The planned training & competition GET endpoints are currently not enabled.)*

---

## 4. Streams

### `GET /training/{pk}/streams/`

Returns data streams from a specific workout.

```json
{
  "streams": [
    {
      "name": "heart_rate",
      "data": [126,128,130,...],
      "unit": "bpm"
    },
    {
      "name": "distance",
      "data": [0,3.1,6.2,...],
      "unit": "m"
    }
  ]
}
```

---

## 5. Metrics

### `GET /metrics/{user_id}/`

Returns metrics of the athlete.  **Response schema is identical to the Nolio “user meta” API.**

---

## 6. CRUD on planned items

All create / update / delete endpoints accept and return the canonical Nolio JSON for the corresponding model.  Only the minimal fields required by the public API are necessary – extra fields are ignored.

See [Planned workout create](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Planned-workout-create)

1. **Create** → `/create/{type}/planned/{user_id}/` – returns `{ "id": <new_id> }`
2. **Update** → `/update/{type}/planned/{user_id}/` – returns full object
3. **Delete** → `/delete/{type}/planned/{user_id}/` – returns **201** empty body

where `{type}` is one of `training`, `competition`, `note`.

---

## 7. Training Plans

| Action | Path                                             |
| ------ | ------------------------------------------------ |
| Create | `POST /create/trainingplan/`                     |
| Update | `POST /update/trainingplan/{user_id}/{plan_id}/` |
| Delete | `POST /delete/trainingplan/{user_id}/{plan_id}/` |

`plan_id` is returned by the create endpoint.

`plan_id` can then be passed to /create/{type}/planned

---

## 8. Messaging

### `POST /create/message/`

Send messages from the team manager to athletes or groups.

Body parameters:

| Field               | Type   | Required | Notes                      |
| ------------------- | ------ | -------- | -------------------------- |
| `content_message`   | string | ✓        | Message body               |
| `read_only`         | bool   |          | Defaults to `false`        |
| `send_individually` | bool   |          | `true` → 1 thread per user |
| `ids_to`            | int[]  | (1)      | Participant IDs            |
| `ids_group_to`      | int[]  | (1)      | Group IDs                  |

*(1) Exactly **one** of `ids_to` or `ids_group_to` must be provided.*

Returns **201** empty body.

---

## Changelog

| Date       | Version | Notes                |
| ---------- | ------- | -------------------- |
| 2025‑05‑07 | 1.0     | First public release |

---

© Nolio 2025

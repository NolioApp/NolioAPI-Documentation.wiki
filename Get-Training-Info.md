#### Endpoint:
  - **/get/training/info/**
  - HTTP Method: **GET**

Returns the full detail of a single achieved workout: general info (same fields as the [Training](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Training-Object) retrieving map), tags, laps, and streams sample-by-sample.

Parameters :

    id: integer, required (nolio_id of the workout)

`nolio_id` can be retrieved through the [/get/training/](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Retrieve-Workouts) endpoint.

#### Access

You can read a workout if you are its owner, or the coach of its owner. There is no `athlete_id` parameter on this endpoint — access is resolved from the workout's owner directly. If you are not allowed to read the workout, the endpoint returns `400 Invalid training_id`.

Example:
```
Production:
https://www.nolio.io/api/get/training/info/?id=4998195
```

#### Returns

A JSON object containing:

* All the fields of the [Training retrieving map](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Training-Object#training-map-for-retrieving) (including `zones`). Planned (`planned_*`) fields are **not** included on this endpoint.
* `tags`: array of strings — the workout tags.
* `laps`: array of lap objects (connector laps).
* `streams`: array of per-sample objects (see below).

#### Laps map

`laps` come from the connector / device laps. Note `start` and `end` are **stream indices**, not timestamps.

| Field | Type | Unit | Comment |
|-------|------|------|---------|
| name | String |  | Lap name |
| start | Integer |  | Start index in the streams |
| end | Integer |  | End index in the streams |
| distance | Float | meters | Lap distance |
| duration | Integer | seconds | Lap duration |

> Note: this is a **different** structure from the `custom_laps` returned by [/get/training/streams/](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Retrieve-Streams-Workout). Connector laps (`laps`) carry stream indices (`start`/`end`); custom laps (`custom_laps`) carry `order`/`comment`/`metadata`.

#### Streams format

Unlike [/get/training/streams/](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Retrieve-Streams-Workout) — which returns one parallel array per stream — this endpoint returns `streams` as an **array of per-sample objects**, one object per data point. The `time` stream is the reference for the number of samples.

```json
{
  "nolio_id": 4998195,
  "name": "CaP - Fartleck Trail",
  "sport": "Running",
  "sport_id": 2,
  "date_start": "2021-04-04",
  "date_end": "",
  "hour_start": "08:15:00",
  "description": "The place to be",
  "duration": 4109,
  "distance": 11.97,
  "rpe": 5,
  "elevation_gain": 250,
  "elevation_loss": 240,
  "load_foster": 342.41,
  "load_coggan": 68.48,
  "is_competition": false,
  "kilojoules": 0,
  "avg_watt": 0,
  "max_watt": 0,
  "feeling": 4,
  "file_url": "<file_url>",
  "rest_hr_user": 50,
  "max_hr_user": 190,
  "np": 0,
  "ftp": 305.0,
  "rftp": 0,
  "weight": 66.0,
  "critical_power": 303.0,
  "wbal": 22000.0,
  "zones": {
    "heartrate": [
      {"min": 120, "max": 140, "duration": 1800}
    ]
  },
  "tags": ["intervals", "trail"],
  "laps": [
    {"name": "Lap 1", "start": 0, "end": 412, "distance": 1000, "duration": 240}
  ],
  "streams": [
    {"time": 0, "distance": 0,   "cadence": 0,  "pace": 0,    "heartrate": 109, "altitude": 120},
    {"time": 1, "distance": 2.7, "cadence": 84, "pace": 2.74, "heartrate": 112, "altitude": 120}
  ]
}
```

#### Stream keys

The per-sample objects may contain the following keys (a key is omitted from a sample when that stream has no value at that index):

| Key | Unit | Comment |
|-----|------|---------|
| time | seconds |  |
| distance | meters |  |
| heartrate | bpm |  |
| watts | W |  |
| cadence | rpm or ppm |  |
| pace | meters per second |  |
| altitude | meters |  |
| gps |  | `[latitude, longitude]` |
| torque | N.m | Bike-type sports only (the sport's `is_bike` sub-type), and only when both watts and cadence are present (computed from watts + cadence) |
| wbal | J | Only when the workout has power data |
| left_balance | % | Only when the workout has power data |
| left_power_phase_start | ° | Power pedal phase, only when the workout has power data |
| left_power_phase_end | ° | Power pedal phase, only when the workout has power data |
| left_power_phase_peak_start | ° | Power pedal phase, only when the workout has power data |
| left_power_phase_peak_end | ° | Power pedal phase, only when the workout has power data |
| right_power_phase_start | ° | Power pedal phase, only when the workout has power data |
| right_power_phase_end | ° | Power pedal phase, only when the workout has power data |
| right_power_phase_peak_start | ° | Power pedal phase, only when the workout has power data |
| right_power_phase_peak_end | ° | Power pedal phase, only when the workout has power data |

### Specific status code

* `400` Bad request — invalid `id`, the workout does not exist, or you are not allowed to read it.

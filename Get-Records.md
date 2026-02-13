# Get Records

**You need a special authorization to use this endpoint, ask it to contact@nolio.io**

**This endpoint has an additional rate limit of 10 requests per minute.**

## Endpoint:

- **/get/records/**
- HTTP Method: **GET**

## Parameters

| Parameter | Required | Type | Description |
|-----------|----------|------|-------------|
| `cat` | **yes** | string | Record category. One of: `ppr` (power), `phrr` (heart rate), `par` (pace), `ptr` (torque), `pvar` (vertical ascent speed), `pcadr` (cadence) |
| `from` | no | string | Start date, format `YYYY-MM-DD` |
| `to` | no | string | End date, format `YYYY-MM-DD` |
| `sports` | no | string | Comma-separated sport IDs (e.g. `9,23`). If omitted, all sports with records are returned |
| `items` | no | string | Comma-separated durations in seconds or distances in meters (e.g. `300,1200` for 5min and 20min). If omitted, all available items are returned |
| `record_type` | no | string | `time` (best power over a duration) or `distance` (best power over a distance). If omitted, both are returned |
| `athlete_id` | no | int | For coaches: retrieve records of a managed athlete |

## Examples

```
Best 5min and 20min power records in 2025, cycling (sport_id=9):
https://www.nolio.io/api/get/records/?cat=ppr&items=300,1200&from=2025-01-01&to=2025-12-31&sports=9

All heart rate records, running:
https://www.nolio.io/api/get/records/?cat=phrr&sports=1

Pace records over 10km and half-marathon distances:
https://www.nolio.io/api/get/records/?cat=par&items=10000,21097&record_type=distance

Records of a managed athlete (coach access):
https://www.nolio.io/api/get/records/?cat=ppr&athlete_id=456
```

## Returns

A JSON array of record objects. Each record contains:

| Field | Type | Description |
|-------|------|-------------|
| `id` | int | Record ID |
| `value` | float | Record value (watts, bpm, sec/km, etc.) |
| `date` | string | Date of the record (`YYYY-MM-DD`) |
| `cat` | string | Record category (same as the `cat` parameter) |
| `record_type` | string | `time` or `distance` |
| `inner_val` | int | Duration (seconds) or distance (meters) of the item. *Only present if available* |
| `training_id` | int | ID of the associated training. *Only present if available* |
| `training_name` | string | Name of the associated training. *Only present if available* |
| `sport_id` | int | Sport ID. *Only present if available* |
| `sport_name` | string | Sport name. *Only present if available* |

### Example response

```json
[
  {
    "id": 12345,
    "value": 320,
    "date": "2025-06-15",
    "cat": "ppr",
    "record_type": "time",
    "inner_val": 300,
    "training_id": 5678,
    "training_name": "Cycling - Col du Galibier",
    "sport_id": 9,
    "sport_name": "Cyclisme"
  },
  {
    "id": 12346,
    "value": 280,
    "date": "2025-09-01",
    "cat": "ppr",
    "record_type": "time",
    "inner_val": 1200,
    "training_id": 5890,
    "training_name": "Long ride",
    "sport_id": 9,
    "sport_name": "Cyclisme"
  }
]
```

## Errors

- `400` - Missing or invalid `cat` parameter
- `400` - Invalid date format for `from` or `to`
- `400` - Invalid `sports` or `items` format (must be comma-separated integers)
- `400` - Invalid `record_type` (must be `time` or `distance`)
- `400` - Invalid `athlete_id` or not authorized to access this athlete
- `400` - Not authorized (missing `can_export_training` permission)
- `429` - Rate limit exceeded (10 requests/minute, plus standard hourly and daily limits)

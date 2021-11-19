**You need a special authorization to use this endpoint, ask it to contact@nolio.io**

#### Endpoint:
  - **/get/user/meta/**
  - HTTP Method: **GET**

Parameters :

* limit: integer, optional, default = 15 : maximum number of values returned for each metrics type
* from: string, optional, date format: "YYYY-MM-DD" : get all workouts after this date
* to: string, optional, date format: "YYYY-MM-DD", can be combined with from : get all workouts before this date


Example:
```
Production:
https://www.nolio.io/api/get/user/meta/?limit=20
```

Returns: An athlete’s metadata (goals & metrics)

See [Training](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Training-Object)

**Date** are in **YYYT-MM-JJ** format

```json
{
  "goals": [
    {
      "name": "Goal 1",
      "date_start": "2021-07-18",
      "duration": 0,
      "distance": 0
    },
    {
      "name": "Goal 2",
      "date_start": "2021-11-03",
      "duration": 0,
      "distance": 0
    }
  ],
  "weight": {
    "unit": "kg",
    "data": [
      {
        "2020-10-20": 66.0,
        "2020-06-26": 66.0,
        "2020-06-25": 66.0,
        "2019-03-24": 66.5,
        "2019-01-21": 68.0,
        "2019-01-06": 67.0
      }
    ]
  },
  "hrmax": {
    "unit": "bpm",
    "data": [
      {
        "2021-03-25": 190.0,
        "2019-01-06": 188.0
      }
    ]
  },
  "sleep": {
    "unit": "hh:mm:ss",
    "data": [
      {
        "2021-03-01": 25200.0,
        "2019-01-06": 28800.0
      }
    ]
  },
  "hrrest": {
    "unit": "bpm",
    "data": [
      {
        "2020-05-25": 50.0,
        "2020-05-23": 45.0,
        "2020-05-21": 49.0,
        "2020-05-19": 52.0,
        "2020-05-16": 55.0,
        "2020-05-15": 52.0,
        "2019-04-06": 56.0,
        "2019-04-03": 52.0
      }
    ]
  },
  "aerobicspeed": {
    "unit": "km/h",
    "data": [
      {
        "2021-03-29": 18.0
      }
    ]
  },
  "maxaerobicpower": {
    "unit": "W",
    "data": [
      {
        "2021-03-29": 360.0
      }
    ]
  },
  "ftp": {
    "unit": "W",
    "data": [
      {
        "2020-06-30": 305.0,
        "2019-12-24": 230.0,
        "2019-12-20": 169.0
      }
    ]
  },
  "criticalpowercycling": {
    "unit": "W",
    "data": [
      {
        "2020-11-19": 303.0
      }
    ]
  },
  "wbalcycling": {
    "unit": "J",
    "data": [
      {
        "2020-11-19": 22000.0
      }
    ]
  },
  "hrmaxcycling": {
    "unit": "bpm",
    "data": [
      {
        "2021-03-29": 180.0
      }
    ]
  }
}
```
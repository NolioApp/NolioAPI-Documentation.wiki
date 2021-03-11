* [Training map](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Trainings-Object#training-map)
* [Sport map](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Trainings-Object#sport-map)
* [Feeling map](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Trainings-Object#feeling-map)
* [RPE map](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Trainings-Object#rpe-map)

# Training map

| Parameter      | Type    | Unit         | Required |
|----------------|---------|--------------|----------|
| id_partner     | Integer |              | true     |
| sport_id       | Integer |              | true     |
| name           | String  |              | true     |
| date_start     | Date    |              | true     |
| description    | String  |              |          |
| duration       | Integer | seconds      |          |
| sensation      | Integer | from 1 to 5  |          |
| rpe            | Integer | from 1 to 10 |          |
| distance       | Integer | kilometers   |          |
| elevation_gain | Integer | meters       |          |

# Sport map
| Nolio Sport          | Sport Id |
|----------------------|----------|
| XC ski - Classic     | 3        |
| XC ski - Skating     | 4        |
| Roller ski - Classic | 5        |
| Roller ski - Skating | 6        |
| Ski Mountaineering   | 7        |
| Climbing             | 8        |
| Bodybuilding         | 10       |
| Other                | 12       |
| Road cycling         | 14       |
| Mountain cycling     | 15       |
| Hiking               | 16       |
| Virtual ride         | 18       |
| Swimming             | 19       |
| Strength             | 20       |
| Stretching           | 21       |
| Running              | 23       |
| Treadmill            | 24       |
| Kayaking - Sea       | 26       |
| Kayaking - River     | 27       |
| Elliptical trainer   | 28       |
| Walking sticks       | 29       |
| Yoga                 | 30       |
| Canoe - Sea          | 31       |
| Canoe - River        | 32       |
| Rowing               | 33       |
| Orienteering race    | 34       |
| Track cycling        | 35       |
| CX cycling           | 36       |
| Squash               | 37       |
| Biathlon             | 38       |
| Walking              | 45       |
| Stand up paddle      | 51       |
| Trail running        | 52       |
| OCR running          | 53       |
| Tennis               | 59       |

# Feeling map

| 1 | Very weak |
|---|-----------|
| 2 | Weak      |
| 3 | Normal    |
| 4 | Good      |
| 5 | Strong    |

# Rpe map

| 1  | Very easy |
|----|-----------|
| 2  | Easy      |
| 3  | Easy      |
| 4  | Moderate  |
| 5  | Moderate  |
| 6  | Hard      |
| 7  | Hard      |
| 8  | Very hard |
| 9  | Very hard |
| 10 | All out   |
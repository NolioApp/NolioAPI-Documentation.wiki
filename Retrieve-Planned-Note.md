#### Endpoint:
  - **/get/planned/note/**
  - HTTP Method: **GET**

Retrieve planned notes (the planned Calendar counterpart of [/get/note/](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Retrieve-Note)). Returns the notes planned for the athlete, including the ones planned at group level.

Parameters :

    note_type: string, optional, filter specific note type, see below
    id: int, optional. if you already have a planned note id you can put here to get only that note
    limit: integer, optional, default = 30 : maximum number of notes returned
    from: string, optional, date format: "YYYY-MM-DD" : get all notes after this date
    to: string, optional, date format: "YYYY-MM-DD", can be combined with from : get all notes before this date
    athlete_id: integer, optional, default = current user. can be used to retrieve data from one of your managed athletes, you can retrieve the ids with the [Get Athletes](https://github.com/NolioApp/NolioAPI-Documentation/wiki/User-Get-Athletes) route


Returned notes are ordered from the last one. Private notes are excluded.


Example:
```
Production:
https://www.nolio.io/api/get/planned/note/?from=2021-04-03&to=2021-04-04&limit=2&note_type=blessure
```
## Possible note type

    'blessure'
    'dispo'
    'inconfort'
    'goal'
    'indispo'
    'malade'
    'menstruel'
    'repos'


Returns: an athlete's planned notes
```json
[{
"nolio_id": 819948,
"name": "Covid19",
"type": "Malade",
"date_start": "2024-10-28",
"date_end": "",
"hour_start": "",
"description": "",
"sick_type": "Covid19"
}]
```

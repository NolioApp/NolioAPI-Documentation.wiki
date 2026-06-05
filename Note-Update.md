Update a note in the achieved Calendar

#### Endpoint:
  - **/update/note/**
  - HTTP Method: **POST**

The note to update is identified by the `(id_partner, your application)` couple.

Example:
```
Production:
https://www.nolio.io/api/update/note/
```
Parameters :

* id_partner: integer, required.
* name: string, optional.
* date_start: string, optional. date of the note. YYYY-MM-DD format
* description: string, optional.
* athlete_id: integer, optional. If provided, the note will be updated for the specified athlete (you must be their coach). You can retrieve athlete ids with the [Get Athletes](https://github.com/NolioApp/NolioAPI-Documentation/wiki/User-Get-Athletes) route.

> The note type is not settable through the API (see [Note Create](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Note-Create)).

Example:
```json
  {
    "id_partner": 1,
    "name": "Updated note",
    "date_start": "2024-10-28",
    "description": "New comment"
  }
```

### Response
A JSON containing the note data that was updated

### Specific status code

* 400 Bad request

  * Note doesn't exist

Update a note in the planned Calendar

#### Endpoint:
  - **/update/planned/note/**
  - HTTP Method: **POST**

The planned note to update is identified by the `(id_partner, your application)` couple.

Example:
```
Production:
https://www.nolio.io/api/update/planned/note/
```
Parameters :

* id_partner: integer, required.
* name: string, optional.
* date_start: string, optional. date of the note. YYYY-MM-DD format
* description: string, optional.
* plan_id: integer, optional. Attach the planned note to an existing applied plan.
* athlete_id: integer, optional. If provided, the planned note will be updated for the specified athlete (you must be their coach). You can retrieve athlete ids with the [Get Athletes](https://github.com/NolioApp/NolioAPI-Documentation/wiki/User-Get-Athletes) route.

> The note type is not settable through the API (see [Note Create](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Note-Create)).

Example:
```json
  {
    "id_partner": 1,
    "name": "Rest day (updated)",
    "date_start": "2024-11-02",
    "description": "Light mobility only"
  }
```

### Response
A JSON containing the planned note data that was updated

### Specific status code

* 400 Bad request

  * Planned note doesn't exist

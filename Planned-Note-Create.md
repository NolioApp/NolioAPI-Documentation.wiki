Create a note in the planned Calendar

#### Endpoint:
  - **/create/planned/note/**
  - HTTP Method: **POST**

Example:
```
Production:
https://www.nolio.io/api/create/planned/note/
```
Parameters :

* id_partner: integer, required.
* name: string, required.
* date_start: string, required. date of the note. YYYY-MM-DD format
* description: string, optional.
* plan_id: integer, optional. Attach the planned note to an existing applied plan.
* athlete_id: integer, optional. If provided, the planned note will be created for the specified athlete (you must be their coach). You can retrieve athlete ids with the [Get Athletes](https://github.com/NolioApp/NolioAPI-Documentation/wiki/User-Get-Athletes) route.

> The note type is not settable through the API: planned notes created via the API are typeless (see [Note Create](https://github.com/NolioApp/NolioAPI-Documentation/wiki/Note-Create)).

Example:
```json
  {
    "id_partner": 1,
    "name": "Rest day",
    "date_start": "2024-11-02",
    "description": "No training, full recovery"
  }
```

### Response
A JSON containing the planned note data that was created

### Specific status code

* 201 Created — the planned note was created successfully (the response body is the created note data).

* 400 Bad request

  * A planned note already exists for this `id_partner`

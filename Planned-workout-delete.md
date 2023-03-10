Delete training planned
#### Endpoint:
  - **/delete/planned/training/**
  - HTTP Method: **POST**

Example:
```
Production:
https://www.nolio.io/api/delete/planned/training/
```
Parameters :

* id_partner: integer, required. 

Example:
```json
  {
    "id_partner": 1
  }
```

### Response
Http 200 on success

### Specific status code

* 400 Bad request
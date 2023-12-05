# Research Project API Documentation

## Overview

The "Research Project" API is designed to manage participants, trainings, competitions, and metrics in a sports research context. It offers functionalities for creating, retrieving, updating, and deleting information related to these domains.

## Security and Authentication

To interact with the "Research Project" API, it is necessary to include an authentication header in every request. This mechanism ensures that only authorized users can access the API features.

### API Secret Key

Each request to the API must include an `Authorization` header containing the research team's secret key. This process is managed by the `research_token` decorator, which validates the secret key for each request.

#### Example of Authentication Header:

```bash
curl -X GET https://www.nolio.io/api/research/participants/ \
    -H "Authorization: Bearer YOUR_SECRET_KEY"
```


### Participants
- **GET `/api/research/participants/`**  
  Retrieves the list of participants.

### Trainings
- **GET `/api/research/trainings/<int:user_id>/`**  
  Retrieves trainings for a specific user.

- **GET `/api/research/training/<int:pk>/streams/`**  
  Retrieves data streams for a specific training.

### Competitions
- **GET `/api/research/competitions/<int:user_id>/`**  
  Retrieves competitions for a specific user.

### Metrics
- **GET `/api/research/metrics/<int:user_id>/`**  
  Retrieves metrics for a specific user.

### Planned Trainings and Competitions
- **POST `/api/research/create/training/planned/<int:user_id>/`**  
  Creates a planned training for a user.  
  - **Body Parameters:**  
    - `id_partner`: Integer, required.  
    - `name`: String, required.  
    - `sport_id`: Integer, required.  
    - `date_start`: Date in YYYY-MM-DD format, required.  
    - `plan_id`: Integer, optional.

- **POST `/api/research/update/training/planned/<int:user_id>/`**  
  Updates a planned training for a user.  
  - **Body Parameters:** Similar to create endpoint.

- **POST `/api/research/delete/training/planned/<int:user_id>/`**  
  Deletes a planned training for a user.  
  - **Body Parameters:**  
    - `id_partner`: Integer, required.

### Training Plans
- **POST `/api/research/create/trainingplan/`**  
  Creates a training plan.  
  - **Body Parameters:**  
    - `name`: String, required.

- **POST `/api/research/update/trainingplan/<int:user_id>/<int:plan_id>/`**  
  Updates a training plan.  
  - **Body Parameters:**  
    - `name`: String, required.

- **POST `/api/research/delete/trainingplan/<int:user_id>/<int:plan_id>/`**  
  Deletes a training plan.

Note: A training plan allows grouping several planned training sessions under the same entity. It starts with creating a plan, then injecting the plan's ID into the desired planned sessions using the planned session update endpoint. Deleting a training plan will remove all the planned sessions associated with that plan.

### Create a planned workout
To create a planned workout, you can use the following `curl` command:

```bash
curl -X POST https://www.nolio.io/api/research/create/training/planned/<user_id>/ \
    -H "Content-Type: application/json" \
    -d '{
        "id_partner": 42,
        "name": "Workout name",
        "sport_id": 23,
        "date_start": "2023-12-01",
        "plan_id": 42
    }'
```
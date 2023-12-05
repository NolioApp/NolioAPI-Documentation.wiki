# Documentation API "Research Project"

## Overview

L'API "Research Project" est conçue pour gérer les participants, les entraînements, les compétitions, et les métriques dans un contexte de recherche sportive. Elle offre des fonctionnalités pour créer, récupérer, mettre à jour, et supprimer des informations liées à ces domaines.

## API Endpoints

### Participants
- **GET `/api/research/participants/`**  
  Récupère la liste des participants.

### Trainings
- **GET `/api/research/trainings/<int:user_id>/`**  
  Obtient les entraînements d'un utilisateur spécifique.
  
- **GET `/api/research/training/<int:pk>/streams/`**  
  Récupère les flux de données d'un entraînement spécifique.

### Competitions
- **GET `/api/research/competitions/<int:user_id>/`**  
  Obtient les compétitions d'un utilisateur spécifique.

### Metrics
- **GET `/api/research/metrics/<int:user_id>/`**  
  Récupère les métriques pour un utilisateur spécifique.

### Planned Trainings and Competitions
- **POST `/api/research/create/training/planned/<int:user_id>/`**  
  Crée un entraînement planifié pour un utilisateur.
  
- **POST `/api/research/create/competition/planned/<int:user_id>/`**  
  Crée une compétition planifiée pour un utilisateur.

- **POST `/api/research/update/training/planned/<int:user_id>/`**  
  Met à jour un entraînement planifié pour un utilisateur.

- **POST `/api/research/delete/training/planned/<int:user_id>/`**  
  Supprime un entraînement planifié pour un utilisateur.

### Training Plans
- **POST `/api/research/create/trainingplan/`**  
  Crée un plan d'entraînement.

- **POST `/api/research/update/trainingplan/<int:user_id>/<int:plan_id>/`**  
  Met à jour un plan d'entraînement.

- **POST `/api/research/delete/trainingplan/<int:user_id>/<int:plan_id>/`**  
  Supprime un plan d'entraînement.

## Exemple d'utilisation

### Créer un entraînement planifié
Pour créer un entraînement planifié, vous pouvez utiliser la commande `curl` suivante :

```bash
curl -X POST http://127.0.0.1:8000/api/research/create/training/planned/103/ \
    -H "Content-Type: application/json" \
    -d '{
        "id_partner": 43,
        "name": "COUCOU43",
        "sport_id": 23,
        "date_start": "2023-12-01",
        "plan_id": 55289
    }'

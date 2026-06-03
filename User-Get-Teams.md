#### Endpoint:
  - **/get/teams/**
  - HTTP Method: **GET**

Returns the team hierarchy (teams → groups → sub-groups → users + managers) for
every team where the authenticated user is a manager.

A team manager has admin rights over the whole team, so all of its groups are
returned regardless of group-level managers. Archived groups are excluded.

Groups are nested: each top-level group carries its sub-groups under
`sub_groups` (Nolio supports a single nesting level). Sub-groups expose their
users only — managers live at the parent-group level.

A top-level group's `users` list includes the members of its sub-groups, so a
sub-group member appears both in the parent's `users` and in the sub-group's
`users`. De-duplicate on `nolio_id` if you need a flat, unique member list.

Parameters : none

Example:
```
Production:
https://www.nolio.io/api/get/teams/
```

Returns: team hierarchy

```json
[{
  "team_id": 10,
  "team_name": "Team Triathlon Pro",
  "managers": [
    {"nolio_id": 1, "name": "Vincent Luis"}
  ],
  "managers_assistant": [
    {"nolio_id": 2, "name": "Ugo Ferrari"}
  ],
  "groups": [
    {
      "group_id": 100,
      "group_name": "Élite",
      "users": [
        {"nolio_id": 5, "name": "Léo Bergère"}
      ],
      "managers": [
        {"nolio_id": 1, "name": "Vincent Luis"}
      ],
      "sub_groups": [
        {
          "group_id": 101,
          "group_name": "Élite - Natation",
          "users": [
            {"nolio_id": 5, "name": "Léo Bergère"}
          ]
        }
      ]
    }
  ]
}]
```

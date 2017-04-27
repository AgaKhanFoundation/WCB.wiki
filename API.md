# Participants

1. [Register](#register-participant)

## Register

```
POST /participant
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| fbid | string | **Required.** The Facebook ID of the participant. |

### Response

```
Status: 201 Created
{
    "id": 1,
    "createdAt": "...",
    "updatedAt": "..."
}
```

# Teams

1. [List teams](#list-teams)
2. [Get team](#get-team)
3. [Create team](#create-team)
4. [Edit team](#edit-team)
5. [Delete team](#delete-team)

## List teams

```
GET /teams
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "name": "team1",
    "createdAt": "...",
    "updatedAt": "..."
  }
]
```

## Get team

```
GET /teams/:id
```

### Response

```
Status: 200 OK
{
    "id": 1,
    "name": "team1",
    "createdAt": "...",
    "updatedAt": "..."
}
```

## Create team

```
POST /teams
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the team. |

### Response

```
Status: 201 Created
{
    "id": 1,
    "name": "team1",
    "createdAt": "...",
    "updatedAt": "..."
}
```

## Edit team

```
PATCH /teams/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the team. |

### Response

```
Status: 200 OK
[
    1
]
```

## Delete team

```
DELETE /teams/:id
```

### Response

```
Status: 204 No Content
```
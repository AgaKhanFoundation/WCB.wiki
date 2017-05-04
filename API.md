# Endpoints

* [Participants](#participants)
* [Teams](#teams)

***

# Participants

1. [Get participant](#get-participant)
2. [Create participant](#create-participant)
3. [Delete participant](#delete-participant)

## Get participant

```
GET /participants/:fbid
```

### Response

```
Status: 200 OK
{
    "id": 1,
    "fbid": "p1"
}
```

## Create participant

```
POST /participants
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
    "fbid": "p1"
}
```

## Delete participant

```
DELETE /participants/:fbid
```

### Response

```
Status: 204 No Content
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
    "name": "team1"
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
    "name": "team1"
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
    "name": "team1"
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
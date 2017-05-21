1. [Get participant](#get-participant)
2. [Create participant](#create-participant)
3. [Edit participant](#edit-participant)
4. [Delete participant](#delete-participant)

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

## Edit participant

```
PATCH /participants/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| fbid | string | The Facebook ID of the participant. |
| team_id | integer | The team of the participant. |
| event_id | integer | The event of the participant. |
| source_id | integer | The source of the participant. |
| cause_id | integer | The cause of the participant. |

### Response

```
Status: 200 OK
[1]
```

## Delete participant

```
DELETE /participants/:fbid
```

### Response

```
Status: 204 No Content
```

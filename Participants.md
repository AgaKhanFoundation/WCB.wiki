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

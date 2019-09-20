1. [List commitment pairs by participant](#list-commitment-pairs-by-participant)
2. [List commitment pairs by event](#list-commitment-pairs-by-event)
3. [Create commitment pair](#create-commitment-pair)
4. [Edit commitment pair](#edit-commitment-pair)
5. [Delete commitment pair](#delete-commitment-pair)

## List commitment pairs by participant

```
GET /commitments/participant/:participant
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "participant_id": 1,
    "event_id": 1,
    "commitment": 100000
  }
]
```

## List commitment pairs by event

```
GET /commitments/event/:event
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "participant_id": 1,
    "event_id": 1,
    "commitment": 100000
  }
]
```

## Create commitment pair

```
POST /commitments
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| participant_id | integer | **Required.** The participant_id of the commitment pair. |
| event_id | integer | **Required.** The event_id of the commitment pair. |
| commitment | integer | **Required.** The number of steps the participant is committing to for this event. |

### Response

```
Status: 201 Created
{
  "id": 1,
  "participant_id": 1,
  "event_id": 1,
  "commitment": 100000
}
```

## Edit commitment pair

```
PATCH /commitments/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| participant_id | integer | The participant_id of the commitment pair. |
| event_id | integer | The event_id of the commitment pair. |
| commitment | integer | The number of steps the participant is committing to for this event. |

### Response

```
Status: 200 OK
[1]
```

## Delete commitment pair

```
DELETE /commitments/:id
```

### Response

```
Status: 204 No Content
```

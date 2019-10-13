1. [List events](#list-events)
2. [Get event](#get-event)
3. [Create event](#create-event)
4. [Edit event](#edit-event)
5. [Delete event](#delete-event)

## List events

```
GET /events
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "name": "e1",
    "description": "E1.",
    "start_date": "2017-02-01T00:00:00.000Z",
    "end_date": "2017-12-31T00:00:00.000Z",
    "team_limit": 1,
    "team_building_start": "2017-01-01T00:00:00.000Z",
    "team_building_end": "2017-01-31T00:00:00.000Z",
    "default_steps": 1000000,
    "locality_id": 1,
    "cause_id": 1,
    "cause": {
      "id": 1,
      "name": "c1"
    },
    "locality": {
      "id": 1,
      "name": "l1"
    }
  }
]
```

## Get event

```
GET /events/:id
```

### Response

```
Status: 200 OK
{
  "id": 1,
  "name": "e1",
  "description": "E1.",
  "start_date": "2017-02-01T00:00:00.000Z",
  "end_date": "2017-12-31T00:00:00.000Z",
  "team_limit": 1,
  "team_building_start": "2017-01-01T00:00:00.000Z",
  "team_building_end": "2017-01-31T00:00:00.000Z",
  "default_steps": 1000000,
  "locality_id": 1,
  "cause_id": 1,
  "cause": {
    "id": 1,
    "name": "c1"
  },
  "locality": {
    "id": 1,
    "name": "l1"
  }
}
```

## Create event

```
POST /events
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the event. |
| description | string | **Required.** The description of the event. |
| start_date | date | **Required.** The start date of the event. |
| end_date | date | **Required.** The end date of the event. |
| team_limit | integer | **Required.** The team size limit of the event. |
| team_building_start | date | **Required.** The date at which team building may start of the event. |
| team_building_end | date | **Required.** The date at which team building must end of the event. |
| default_steps | integer | **Required.** The default number of steps that each participant will commit to for this event. |

### Response

```
Status: 201 Created
{
  "id": 1,
  "name": "e1",
  "description": "E1.",
  "start_date": "2017-02-01T00:00:00.000Z",
  "end_date": "2017-12-31T00:00:00.000Z",
  "team_limit": 1,
  "team_building_start": "2017-01-01T00:00:00.000Z",
  "team_building_end": "2017-01-31T00:00:00.000Z"
  "default_steps": 1000000,
}
```

## Edit event

```
PATCH /events/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the event. |
| description | string | The description of the event. |
| start_date | date | The start date of the event. |
| end_date | date | The end date of the event. |
| team_limit | integer | The team size limit of the event. |
| team_building_start | date | The date at which team building may start of the event. |
| team_building_end | date | The date at which team building must end of the event. |
| default_steps | integer | The default number of steps that each participant will commit to for this event. |
| cause_id | integer | The cause_id of the event. |
| locality_id | integer | The locality_id of the event. |

### Response

```
Status: 200 OK
[1]
```

## Delete event

```
DELETE /events/:id
```

### Response

```
Status: 204 No Content
```

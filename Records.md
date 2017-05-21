1. [Get record](#get-record)
2. [Create record](#create-record)
3. [Delete record](#delete-record)

## Get record

```
GET /records/:id
```

### Response

```
Status: 200 OK
{
  "id": 1,
  "date": "2017-02-01T00:00:00.000Z",
  "distance": 1,
  "participant_id": 1,
  "source_id": 1,
  "source": {
    "id": 1,
    "name": "s1"
  }
}
```

## Create record

```
POST /records
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| date | date | **Required.** The date of the record. |
| distance | integer | **Required.** The distance of the record. |
| participant_id | integer | **Required.** The participant_id of the record. |
| source_id | integer | **Required.** The source_id of the record. |

### Response

```
Status: 201 Created
{
  "id": 1,
  "date": "2017-02-01T00:00:00.000Z",
  "distance": "1",
  "participant_id": "1",
  "source_id": "1"
}
```

## Delete record

```
DELETE /records/:id
```

### Response

```
Status: 204 No Content
```

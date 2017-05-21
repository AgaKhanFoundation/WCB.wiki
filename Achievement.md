1. [List achievements](#list-achievements)
2. [Get achievement](#get-achievement)
3. [Create achievement](#create-achievement)
4. [Edit achievement](#edit-achievement)
5. [Delete achievement](#delete-achievement)

## List achievements

```
GET /achievement
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "name": "a1",
    "distance": 1,
    "teams": [
      {
        "id": 1,
        "name": "t1"
      }
    ]
  }
]
```

## Get achievement

```
GET /achievement/:id
```

### Response

```
Status: 200 OK
{
  "id": 1,
  "name": "a1",
  "distance": 1,
  "teams": [
    {
      "id": 1,
      "name": "t1"
    }
  ]
}
```

## Create achievement

```
POST /achievement
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the achievement. |
| distance | integer | **Required.** The distance of the achievement. |

### Response

```
Status: 201 Created
{
  "id": 2,
  "name": "a2",
  "distance": "2"
}
```

## Edit achievement

```
PATCH /achievements/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the achievement. |
| distance | integer | The distance of the achievement. |

### Response

```
Status: 200 OK
[1]
```

## Delete achievement

```
DELETE /achievements/:id
```

### Response

```
Status: 204 No Content
```

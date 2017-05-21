1. [List localities](#list-localities)
2. [Get locality](#get-locality)
3. [Create locality](#create-locality)
4. [Edit locality](#edit-locality)
5. [Delete locality](#delete-locality)

## List localities

```
GET /localities
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "name": "l1"
  }
]
```

## Get locality

```
GET /localities/:id
```

### Response

```
Status: 200 OK
{
  "id": 1,
  "name": "l1"
}
```

## Create locality

```
POST /localities
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the locality. |

### Response

```
Status: 201 Created
{
  "id": 1,
  "name": "l1"
}
```

## Edit locality

```
PATCH /localities/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the locality. |

### Response

```
Status: 200 OK
[1]
```

## Delete locality

```
DELETE /localities/:id
```

### Response

```
Status: 204 No Content
```

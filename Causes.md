1. [List causes](#list-causes)
2. [Get cause](#get-cause)
3. [Create cause](#create-cause)
4. [Edit cause](#edit-cause)
5. [Delete cause](#delete-cause)

## List causes

```
GET /causes
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "name": "c1"
  }
]
```

## Get cause

```
GET /causes/:id
```

### Response

```
Status: 200 OK
{
  "id": 1,
  "name": "c1"
}
```

## Create cause

```
POST /causes
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the cause. |

### Response

```
Status: 201 Created
{
  "id": 1,
  "name": "c1"
}
```

## Edit cause

```
PATCH /causes/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the cause. |

### Response

```
Status: 200 OK
[1]
```

## Delete cause

```
DELETE /causes/:id
```

### Response

```
Status: 204 No Content
```

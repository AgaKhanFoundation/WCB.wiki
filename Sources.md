1. [List sources](#list-sources)
2. [Get source](#get-source)
3. [Create source](#create-source)
4. [Edit source](#edit-source)
5. [Delete source](#delete-source)

## List sources

```
GET /sources
```

### Response

```
Status: 200 OK
[
  {
    "id": 1,
    "name": "s1"
  }
]
```

## Get source

```
GET /sources/:id
```

### Response

```
Status: 200 OK
{
  "id": 1,
  "name": "s1"
}
```

## Create source

```
POST /sources
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the source. |

### Response

```
Status: 201 Created
{
  "id": 1,
  "name": "s1"
}
```

## Edit source

```
PATCH /sources/:id
```

### Parameters

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the source. |

### Response

```
Status: 200 OK
[1]
```

## Delete source

```
DELETE /sources/:id
```

### Response

```
Status: 204 No Content
```

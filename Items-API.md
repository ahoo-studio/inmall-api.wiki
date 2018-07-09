# 7. Items

## 7.1 Get data items in bag


## 7.4 Add item in bag

## 7.5 Add default item  (backend)
    POST /api/v1/item/add
### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| itemName |Name of a item|No |
| itemDetail |Detail of a item|Yes |
| itemEffect |Effect of this item|Yes |
| coin |Coins that player get|No |
| diamond |Diamonds that player get|No |
| isActive |Can interact or not|Yes |
| itemOrder |Orfer  of this item|Yes |
| itemAssetModel |Path of this item's model asset|No |
| itemAssetImageSlot |Path of Image slot asset|No |
| itemAssetVersion |Version of this item asset|No |
| itemCategoryId |Id of this item category|No |
### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

## 7.6 Update default item (backend)
    POST /api/v1/item/update
### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| itemId |ID of this item|No |
| itemName |Name of this item|No |
| itemDetail |Detail of this item|Yes |
| itemEffect |Effect of this item|Yes |
| coin |Price of this item in coins|No |
| diamond |Price of this item in diamonds|No |
| isActive |Can interact or not|Yes |
| itemOrder |Order of this item |Yes |
| itemAssetModel |Path of this item model asset|No |
| itemAssetImageSlot |Path of Image slot asset|No |
| itemAssetVersion |Version of this item asset|No |
| itemCategoryId |Id of this item category|No |
### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

## [...] 7.7 Add default category item  (backend)
    POST /api/v1/categoryItemDefault/add
### Body parameters:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| itemCategoryName |Name of this item category|No | admin
| itemCategoryOrder |Order of this item category|Yes | admin
### Returns:
```javascript
{
    "data": {
        "id": "5b433c30aaea3c124c983cdb",
        "itemCategoryName": "new categoryItems",
        "itemCategoryOrder": 1,
        "createAt": "2018-07-09T10:42:56.579Z",
        "lastModified": "2018-07-09T10:39:21.686Z"
    },
    "isSuccess": true
}
```

## [...] 7.8 Update default category item  (backend)
    POST /api/v1/categoryItemDefault/update/{id: string}
### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| itemCategoryName |Name of this item category|No | admin
| itemCategoryOrder |Order of this item category|Yes | admin
### Returns:
```javascript
{
    "data": {
        "id": "5b433c30aaea3c124c983cdb",
        "itemCategoryName": "new categoryItems",
        "itemCategoryOrder": 10,
        "createAt": "2018-07-09T10:42:56.579Z",
        "lastModified": "2018-07-09T10:48:13.326Z"
    },
    "isSuccess": true
}
```
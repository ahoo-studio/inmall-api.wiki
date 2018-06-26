# 7. Items

## 7.1 Get data items in bag

## 7.2 Get data Coupon password

## 7.3 Scan Coupon

## 7.4 Add item in bag

## 7.5 Add default item  (backend)
    POST /api/v1/itemDefault/add
###### Query parameters:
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
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

## 7.6 Update default item (backend)
    POST /api/v1/itemDefault/update
###### Query parameters:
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
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

## 7.7 Add default category item  (backend)
    POST /api/v1/categoryItemDefault/add
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| itemCategoryName |Name of this item category|No |
| itemCategoryOrder |Order of this item category|Yes |
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

## 7.8 Update default category item  (backend)
    POST /api/v1/categoryItemDefault/update
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| itemCategoryId |ID of this item category|No |
| itemCategoryName |Name of this item category|No |
| itemCategoryOrder |Order of this item category|Yes |
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```
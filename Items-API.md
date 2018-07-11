# 7. Items

## 7.1 Get items in bag
POST /api/v1/itemPlayer/{playerId:string}
### Returns:
```javascript
{
    "data": {
         "itemPlayer": [
         {
                "id": "5b44a66baaea3c28ecf7a51a",
                "playerId": "5b2ca882bdfdd84f1fa5fe44",
                "itemId": "5b444820aaea3c175828cbac",
                "count": 2,
                "isCoupon": false,
                "CouponGirfId": "",
                "couponHashKey": "test",
                "couponQRImage": "",
                "couponPassword": "1234",
                "createAt": "2018-07-10T12:28:27.197Z",
                "lastModified": "2018-07-10T12:28:27.197Z"
            },
            {
                "id": "5b44a738aaea3c22c02773b6",
                "playerId": "5b2ca882bdfdd84f1fa5fe44",
                "itemId": "5b444820aaea3c175828cbac",
                "count": 2,
                "isCoupon": false,
                "CouponGirfId": "",
                "couponHashKey": "test",
                "couponQRImage": "",
                "couponPassword": "1234",
                "createAt": "2018-07-10T12:31:52.62Z",
                "lastModified": "2018-07-10T12:31:52.62Z"
            }
         ],
        "pageIndex": 0,
        "pageLimit": 10,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## 7.2 Add item in bag
 POST /api/v1/itemPlayer/add
### Body parameters:
| Field | Description | Optional |
| --- | -------------|---|
| playerId |PlayerId of a Playr|No |
| itemId|Id itemId of a item|No |
| count|count of itemPlayer|No|
| couponGiftId|couponGiftId|yes |
| couponHasKey|couponHasKey|yes |
| couponQRImage|couponQRImage|yes |
| couponpassword|couponQRImage|yes |
### Returns:
```javascript
{
    "data": {
        "id": "5b458ee6aaea3c282ca11efd",
        "playerId": "5b306dbdbdfdd84f1fae8b40",
        "itemId": "5b444820aaea3c175828cbac",
        "count": 2,
        "isCoupon": false,
        "CouponGirfId": "",
        "couponHashKey": "test",
        "couponQRImage": "https://github.com/ahoo-studio/inmall-api/wiki/Items-API",
        "couponPassword": "1234",
        "createAt": "2018-07-11T05:00:22.425Z",
        "lastModified": "2018-07-11T05:00:22.425Z"
    },
    "isSuccess": true
}
```

## 7.5 Add default item  (backend)
    POST /api/v1/itemPlayer/{playerId: string}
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
    "data": {
        "id": "5b446d88aaea3c18e0354478",
        "itemName": "newItemName",
        "itemDetail": "newItemDetail",
        "itemEffect": "newItemEffect",
        "coin": 1,
        "diamond": 1,
        "isActive": false,
        "itemOrder": 1,
        "itemAssetModel": "newItemAssetModel",
        "itemAssetImageSlot": "newAssetImageSlot",
        "itemAssetVersion": "1.0.1",
        "itemCategoryId": "5b443ce1aaea3c3bd0bb710a",
        "createAt": "2018-07-10T08:25:44.612Z",
        "lastModified": "2018-07-10T08:25:44.612Z"
    },
    "isSuccess": true
}
```

## 7.6 Update default item (backend)
    POST /api/v1/item/{id: string}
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
    "data": {
        "id": "5b446e87aaea3c36240d2ab1",
        "itemName": "ItemName",
        "itemDetail": "ItemDetail",
        "itemEffect": "ItemEffect",
        "coin": 2,
        "diamond": 2,
        "isActive": true,
        "itemOrder": 2,
        "itemAssetModel": "ItemAssetModel",
        "itemAssetImageSlot": "AssetImageSlot",
        "itemAssetVersion": "1.0.1",
        "itemCategoryId": "5b443ce1aaea3c3bd0bb710a",
        "createAt": "2018-07-10T08:29:59.319Z",
        "lastModified": "2018-07-10T08:27:18.305Z"
    },
    "isSuccess": true
}
```

## [x] 7.7 Add default category item  (backend)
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

## [x] 7.8 Update default category item  (backend)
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
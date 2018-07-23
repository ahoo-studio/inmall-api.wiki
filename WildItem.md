# 7A WildItem
## [x] 7A.1 Get WildItem byZone
    GET /api/v1/wildItem/byZone
### Query parameters:
| Field | Description | Optional |Default|Auth|
| --- | -------------|---|---|---|
| zoneTypeId|zoneTypeId of a ZoneType|No ||Yes|
| id|Mall Id or Shop Id|No ||Yes|
| limit|Maimum of number of Item|Yes |5|Yes|
### Returns:
```javascript
{
    "data": {
        "items": [
            {
                "_id": "5b4c416eaaea3c2af4a34c98",
                "count": 6,
                "createAt": "2018-07-16T06:55:42.714Z",
                "expiredDateTime": "2018-01-01T00:00:00Z",
                "isAtive": false,
                "isGoldenMinutes": false,
                "isReachDateTime": false,
                "item": {
                    "_id": "5b482e7caaea3c2b44158ede",
                    "coin": 1,
                    "createAt": "2018-07-18T16:35:12.303Z",
                    "diamond": 0,
                    "isActive": false,
                    "itemAssetImageSlot": "",
                    "itemAssetModel": "ItemAssetModel",
                    "itemAssetVersion": "1.0.1",
                    "itemCategoryId": "5b443ce1aaea3c3bd0bb710a",
                    "itemDetail": "tt",
                    "itemEffect": "",
                    "itemName": "nameItem",
                    "itemOrder": 0,
                    "lastModified": "2018-07-20T08:07:28.136Z"
                },
                "itemId": "5b482e7caaea3c2b44158ede",
                "toMallFloor": "5b473213aaea3c185c17127d",
                "toShop": "5b34bbe41a58da6a606c9c89",
                "zoneTypeId": 3
            },
            {
                "_id": "5b4c41c3aaea3c2af4a34c99",
                "count": 2,
                "createAt": "2018-07-16T06:57:07.399Z",
                "expiredDateTime": "2018-01-01T00:00:00Z",
                "isAtive": true,
                "isGoldenMinutes": true,
                "isReachDateTime": true,
                "item": {
                    "_id": "5b482e7caaea3c2b44158ede",
                    "coin": 1,
                    "createAt": "2018-07-18T16:35:12.303Z",
                    "diamond": 0,
                    "isActive": false,
                    "itemAssetImageSlot": "",
                    "itemAssetModel": "ItemAssetModel",
                    "itemAssetVersion": "1.0.1",
                    "itemCategoryId": "5b443ce1aaea3c3bd0bb710a",
                    "itemDetail": "tt",
                    "itemEffect": "",
                    "itemName": "nameItem",
                    "itemOrder": 0,
                    "lastModified": "2018-07-20T08:07:28.136Z"
                },
                "itemId": "5b482e7caaea3c2b44158ede",
                "toMallFloor": "5b473213aaea3c185c17127d",
                "toShop": "5b34bbe41a58da6a606c9c89",
                "zoneTypeId": 3
            },
            {
                "_id": "5b4c41cfaaea3c2af4a34c9a",
                "count": 5,
                "createAt": "2018-07-16T06:57:19.605Z",
                "expiredDateTime": "2018-01-01T00:00:00Z",
                "isAtive": true,
                "isGoldenMinutes": false,
                "isReachDateTime": true,
                "item": {
                    "_id": "5b482e7caaea3c2b44158ede",
                    "coin": 1,
                    "createAt": "2018-07-18T16:35:12.303Z",
                    "diamond": 0,
                    "isActive": false,
                    "itemAssetImageSlot": "",
                    "itemAssetModel": "ItemAssetModel",
                    "itemAssetVersion": "1.0.1",
                    "itemCategoryId": "5b443ce1aaea3c3bd0bb710a",
                    "itemDetail": "tt",
                    "itemEffect": "",
                    "itemName": "nameItem",
                    "itemOrder": 0,
                    "lastModified": "2018-07-20T08:07:28.136Z"
                },
                "itemId": "5b482e7caaea3c2b44158ede",
                "toMallFloor": "5b473213aaea3c185c17127d",
                "toShop": "5b34bbe41a58da6a606c9c89",
                "zoneTypeId": 3
            }
        ],
        "limit": 5
    },
    "isSuccess": true
```
## [x] 7A.2 Pick WildItem in bag
    POST /api/v1/wildItem/pick
## Forms body:
| Field | Description | Optional |
| --- | -------------|---|
| wildItemId|wildItemId of a Item |Yes |
| playerId|playerId of a player |Yes |
### Returns:
```javascript
{
    "data": {
        "id": "5b4c50e4aaea3c1e14d6369c",
        "playerId": "5b306dbdbdfdd84f1fae8b44",
        "itemId": "5b482e7caaea3c2b44158ede",
        "count": 6,
        "isCoupon": false,
        "CouponGirfId": "",
        "couponHashKey": "",
        "couponQRImage": "",
        "couponPassword": "",
        "createAt": "2018-07-16T08:01:40.5Z",
        "lastModified": "0001-01-01T00:00:00Z",
        "item": {
            "id": "5b482e7caaea3c2b44158ede",
            "itemName": "name",
            "itemDetail": "detail",
            "itemEffect": "effect",
            "coin": 1,
            "diamond": 1,
            "isActive": false,
            "itemOrder": 1,
            "itemAssetModel": "ItemAssetModel",
            "itemAssetImageSlot": "AssetImageSlot",
            "itemAssetVersion": "1.0.1",
            "itemCategoryId": "5b433691aaea3c2550326abb",
            "itemCategory": {
                "id": "5b433691aaea3c2550326abb",
                "itemCategoryName": "kaewTest",
                "itemCategoryOrder": 1,
                "createAt": "2018-07-09T10:18:57.043Z",
                "lastModified": "2018-07-09T10:18:57.043Z"
            },
            "createAt": "2018-07-13T04:45:48.533Z",
            "lastModified": "2018-07-13T07:37:40.306Z"
        }
    },
    "isSuccess": true
}
```
## [x] 7A.3 Add WildItem (Backend)
    POST /api/v1/wildItem/
### Json Body parameters:
| Field | Description | Optional |
| --- | -------------|---|
| itemId|itemId of a Item |Yes |
| zoneTypeId|zoneTypeId of a ZoneType|Yes |
| toShop|toShop of a Shops|yes |
| toMallFloor|toMallFloor of a mallFloor| yes |
| connt|Count| no |
| expiredDateTime| expiredDateTime | yes |
| startDateTime| startDateTime| yes |
| isReachDateTime| isReachDateTime| yes |
| isAtive| isAtive| yes |
| isGoldenMinutes| isGoldenMinutes| yes |
### Returns:
```javascript
{
    "data": [
        {
            "id": "5b4c413faaea3c2af4a34c97",
            "itemId": "5b482e7caaea3c2b44158ede",
            "zoneTypeId": 2,
            "toShop": "5b34bbe41a58da6a606c9c89",
            "toMallFloor": "5b473213aaea3c185c17127d",
            "count": 5,
            "expiredDateTime": "2018-01-01T00:00:00Z",
            "startDateTime": "0001-01-01T00:00:00Z",
            "isReachDateTime": false,
            "isAtive": false,
            "isGoldenMinutes": false,
            "createAt": "2018-07-16T06:54:55.129Z",
            "lastModified": "0001-01-01T00:00:00Z"
        },
        {
            "id": "5b4c416eaaea3c2af4a34c98",
            "itemId": "5b482e7caaea3c2b44158ede",
            "zoneTypeId": 3,
            "toShop": "5b34bbe41a58da6a606c9c89",
            "toMallFloor": "5b473213aaea3c185c17127d",
            "count": 6,
            "expiredDateTime": "2018-01-01T00:00:00Z",
            "startDateTime": "0001-01-01T00:00:00Z",
            "isReachDateTime": false,
            "isAtive": false,
            "isGoldenMinutes": false,
            "createAt": "2018-07-16T06:55:42.714Z",
            "lastModified": "0001-01-01T00:00:00Z"
        }
    ],
    "isSuccess": true
}
```

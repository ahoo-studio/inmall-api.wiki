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
        "limit": 5,
        "monsters": [
            {
                "_id": "5b34c0edbdfdd84f1fc77da9",
                "count": 5,
                "createAt": "2018-06-28T11:10:01.806Z",
                "expiredDateTime": "0001-01-01T00:00:00Z",
                "isActive": false,
                "isGoldenMinutes": false,
                "isReachDateTime": true,
                "lastModified": "2018-06-28T11:10:01.806Z",
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "monsterDefault": {
                    "_id": "5b332284bdfdd84f1fbd6793",
                    "createAt": "2018-06-27T05:41:51.71Z",
                    "lastModified": "2018-06-27T08:23:49.71Z",
                    "mDefaultAssetImageSlot": "1",
                    "mDefaultAssetModel": "1",
                    "mDefaultAssetVersion": 1,
                    "mDefaultGroupId": 1,
                    "mDefaultGroupLevel": 1,
                    "mDefaultJobCategories": [
                        0
                    ],
                    "mDefaultJobLevel": 1,
                    "mDefaultName": "mon-1",
                    "mDefaultTextDetail": "bobo",
                    "mDefaultTypeId": 1
                },
                "startDateTime": "0001-01-01T00:00:00Z",
                "toMallFloor": "5b34bc381a58da6a606c9c8e",
                "toShop": "5b34bbe41a58da6a606c9c89",
                "zoneTypeId": 2
            },
            {
                "_id": "5b34d268bdfdd84f1fc82a7f",
                "count": 10,
                "createAt": "2018-06-28T12:24:37.512Z",
                "expiredDateTime": "0001-01-01T00:00:00Z",
                "isActive": false,
                "isGoldenMinutes": false,
                "isReachDateTime": true,
                "lastModified": "2018-06-28T12:24:37.512Z",
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "monsterDefault": {
                    "_id": "5b332284bdfdd84f1fbd6793",
                    "createAt": "2018-06-27T05:41:51.71Z",
                    "lastModified": "2018-06-27T08:23:49.71Z",
                    "mDefaultAssetImageSlot": "1",
                    "mDefaultAssetModel": "1",
                    "mDefaultAssetVersion": 1,
                    "mDefaultGroupId": 1,
                    "mDefaultGroupLevel": 1,
                    "mDefaultJobCategories": [
                        0
                    ],
                    "mDefaultJobLevel": 1,
                    "mDefaultName": "mon-1",
                    "mDefaultTextDetail": "bobo",
                    "mDefaultTypeId": 1
                },
                "startDateTime": "0001-01-01T00:00:00Z",
                "toMallFloor": "5b34bc381a58da6a606c9c8e",
                "toShop": "5b34bbe41a58da6a606c9c89",
                "zoneTypeId": 2
            }
        ],
        "query": {
            "toMallFloor": "5b34bc381a58da6a606c9c8e",
            "zoneTypeId": 2
        }
    },
    "isSuccess": true
}
```
## [x] 7A.2 Pick WildItem in Bug
    POST /api/v1/wildItem/pick
### Json Body parameters:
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
## [x] 7A.3 Add WildItem
    POST /api/v1/wildItem/
### Json Body parameters:
| Field | Description | Optional |
| --- | -------------|---|
| itemId|itemId of a Item |Yes |
| zoneTypeId|zoneTypeId of a ZoneType|Yes |
| toShop|toShop of a Shops|yes |
| toMallFloor|toMallFloor of a mallFloor| yes |
| connt|Count| no] |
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

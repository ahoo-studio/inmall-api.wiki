# 5. Monsters

## [x] 5.1 Get wild monster by zoneType
    GET /api/v1/wildMonster/byZone
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| zoneTypeId |ID of the zone's type | No |  | Yes
| id | Mall Id or Shop Id | No |  | Yes
| limit |Maimum of number of monster| Yes | 5 | Yes
### Returns:
```json
{
    "data": {
        "limit": 3,
        "monsters": [
            {
                "id": "5b34c069bdfdd84f1fc77c7f",
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "toShop": "5b34bbe41a58da6a606c9c89",
                "toMallFloor": "5b34bc381a58da6a606c9c8e",
                "count": 0,
                "zoneTypeId": 1,
                "expiredDateTime": "0001-01-01T00:00:00Z",
                "startDateTime": "0001-01-01T00:00:00Z",
                "isReachDateTime": true,
                "isActive": false,
                "isGoldenMinutes": false,
                "createAt": "2018-06-28T11:07:49.92Z",
                "lastModified": "2018-06-28T11:07:49.92Z"
            }
        ]
    },
    "isSuccess": true
}
```

## [x] 5.2 Pick New monster to bag
    POST /api/v1/wildMonster/pick
### Forms body:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| wildMonsterId |Wild Monster's ID|No | Yes
| playerId |Player's ID|No | Yes

### Returns:
```json
{
    "data": {
        "monster": {
            "_id": "5b35ee0508371345dc8e4dff",
            "channelId": 0,
            "createAt": "2018-06-29T08:29:57.696Z",
            "lastModified": "2018-06-29T08:29:57.696Z",
            "mDefaultId": "5b332284bdfdd84f1fbd6793",
            "mPlayerFoodAddCode": "",
            "mPlayerFoodAddSec": 0,
            "mPlayerHabit": 0,
            "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
            "mPlayerName": "",
            "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
            "mPlayerStatusHappiness": 0,
            "mPlayerStatusHunger": 0,
            "mPlayerStatusTreat": 0,
            "monstersDefault": [
                {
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
                }
            ],
            "playerId": "5b2ca882bdfdd84f1fa5fe44"
        }
    },
    "isSuccess": true
}
```


## [x] 5.3 Get data Monster info
    GET /api/v1/monster/info
### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| mPlayerId |ID of the monster of this player|No | Yes
### Returns:
```json
{
    "data": {
        "_id": "5b35ee0508371345dc8e4dff",
        "channelId": 0,
        "createAt": "2018-06-29T08:29:57.696Z",
        "lastModified": "2018-06-29T08:29:57.696Z",
        "mDefaultId": "5b332284bdfdd84f1fbd6793",
        "mPlayerFoodAddCode": "",
        "mPlayerFoodAddSec": 0,
        "mPlayerHabit": 0,
        "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
        "mPlayerName": "",
        "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
        "mPlayerStatusHappiness": 0,
        "mPlayerStatusHunger": 0,
        "mPlayerStatusTreat": 0,
        "monstersDefault": [
            {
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
            }
        ],
        "playerId": "5b2ca882bdfdd84f1fa5fe44"
    },
    "isSuccess": true
}
```

## [x] 5.4.1 Update data monster food
    POST /api/v1/monster/food/{mPlayerId: string}
### Form data:
| Field | Description | Optional |
| --- | -------------|---|
| mPlayerStatusFood |Add food's Code to monster|Yes |
| mPlayerFoodDatetime |Add time in seconds to this monster|Yes |
### Returns:
```json
{
    "data": {
        "id": "5b35ee0508371345dc8e4dff",
        "playerId": "5b2ca882bdfdd84f1fa5fe44",
        "mPlayerName": "",
        "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
        "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
        "mPlayerHabit": 0,
        "mPlayerStatusFood": 1,
        "mPlayerStatusHappiness": 0,
        "mPlayerStatusHealth": 0,
        "mPlayerFoodDatetime": "2018-07-05T12:20:53.907Z",
        "mPlayerHappinessDatetime": "0001-01-01T00:00:00Z",
        "mPlayerHealthDatetime": "0001-01-01T00:00:00Z",
        "mDefaultId": "5b332284bdfdd84f1fbd6793",
        "channelId": "",
        "createAt": "2018-06-29T08:29:57.696Z",
        "lastModified": "2018-07-05T12:16:00.156Z"
    },
    "isSuccess": true
}
```

## [x] 5.4.2 Update data monster happy
    POST /api/v1/monster/happy/{mPlayerId: string}
### Form data:
| Field | Description | Optional | Auth
| --- | ------------- | --- | --- |
| mPlayerStatusHappiness |-|Yes | Yes
| mPlayerHappinessDatetime |-|Yes | Yes

### Returns:
```json
{
    "data": {
        "id": "5b35ee0508371345dc8e4dff",
        "playerId": "5b2ca882bdfdd84f1fa5fe44",
        "mPlayerName": "",
        "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
        "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
        "mPlayerHabit": 0,
        "mPlayerStatusFood": 1,
        "mPlayerStatusHappiness": 3,
        "mPlayerStatusHealth": 0,
        "mPlayerFoodDatetime": "2018-07-06T04:26:57.683Z",
        "mPlayerHappinessDatetime": "2018-07-06T04:34:02.408Z",
        "mPlayerHealthDatetime": "0001-01-01T00:00:00Z",
        "mDefaultId": "5b332284bdfdd84f1fbd6793",
        "channelId": "",
        "createAt": "2018-06-29T08:29:57.696Z",
        "lastModified": "2018-07-06T04:29:07.766Z"
    },
    "isSuccess": true
}
```

## [x] 5.4.3 Update data monster health
    POST /api/v1/monster/health/{mPlayerId: string}
### Form data:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| mPlayerStatusHealth |-|Yes | Yes
| mPlayerHealthDatetime |-|Yes | Yes
### Returns:
```json
{
    "data": {
        "id": "5b35ee0508371345dc8e4dff",
        "playerId": "5b2ca882bdfdd84f1fa5fe44",
        "mPlayerName": "",
        "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
        "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
        "mPlayerHabit": 0,
        "mPlayerStatusFood": 5,
        "mPlayerStatusHappiness": 3,
        "mPlayerStatusHealth": 10,
        "mPlayerFoodDatetime": "2018-07-06T04:43:16.614Z",
        "mPlayerHappinessDatetime": "2018-07-06T04:34:02.408Z",
        "mPlayerHealthDatetime": "2018-07-06T04:49:03.933Z",
        "mDefaultId": "5b332284bdfdd84f1fbd6793",
        "channelId": "",
        "createAt": "2018-06-29T08:29:57.696Z",
        "lastModified": "2018-07-06T04:44:09.326Z"
    },
    "isSuccess": true
}
```

## [x] 5.5 Get data Monsters in bag
    GET /api/v1/monster/inbag/{playerId : string}?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| playerId |Player's ID|No | - | Yes
| page |Current page of monster in bag|Yes | 0 | Yes
| limit |Maximum page of the bag|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "monsters": [
            {
                "_id": "5b3db647083713eb63be397e",
                "channelId": 0,
                "createAt": "2018-07-05T06:10:15.464Z",
                "joinChannels": [],
                "lastModified": "2018-07-05T06:10:15.464Z",
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "mPlayerFoodAddCode": "",
                "mPlayerFoodAddSec": 0,
                "mPlayerHabit": 0,
                "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
                "mPlayerName": "",
                "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
                "mPlayerStatusHappiness": 0,
                "mPlayerStatusHunger": 0,
                "mPlayerStatusTreat": 0,
                "playerId": "5b2ca882bdfdd84f1fa5fe44"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 5,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [x] 5.6 Get data default monster info
    GET /api/v1/monsterDefault/info/{id: string}
### Url Parameters:
| Field | Description | Optional | Auth
| --- | -------------| --- | --- |
| id |Default monster's ID of a player|No | Yes
### Returns:
```json
{
    "data": {
        "id": "5b332284bdfdd84f1fbd6793",
        "mDefaultName": "mon-1",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0
        ],
        "mDefaultJobLevel": 1,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 1,
        "mDefaultTextDetail": "bobo",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "createAt": "2018-06-27T05:41:51.71Z",
        "lastModified": "2018-06-27T08:23:49.71Z"
    },
    "isSuccess": true
}
```

## [x] 5.7 Get data default monsters list
    GET /api/v1/monsterDefault?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| page |Current page of monsters list|Yes | 0 |
| limit |Maximum page of monsters list|Yes | 10 |
### Returns:
```json
{
    "data": {
        "monsters": [
            {
                "id": "5b332284bdfdd84f1fbd6793",
                "mDefaultName": "mon-1",
                "mDefaultTypeId": 1,
                "mDefaultJobCategories": [
                    0
                ],
                "mDefaultJobLevel": 1,
                "mDefaultGroupId": 1,
                "mDefaultGroupLevel": 1,
                "mDefaultTextDetail": "bobo",
                "mDefaultAssetModel": "1",
                "mDefaultAssetImageSlot": "1",
                "mDefaultAssetVersion": 1,
                "createAt": "2018-06-27T05:41:51.71Z",
                "lastModified": "2018-06-27T08:23:49.71Z"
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

## [x] 5.8 Add default monsters  (backend)
    POST /api/v1/monsterDefault/add
### JSON body:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultName |Name of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster|No |
| mDefaultGroupId |Group's ID of this default monster|No |
| mDefaultGroupLevel |Group's level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
### Returns:
```json
{
    "data": {
        "id": "5b3dba2c083713ffc0c12788",
        "mDefaultName": "mon-2",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0
        ],
        "mDefaultJobLevel": 1,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 1,
        "mDefaultTextDetail": "bobo",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "createAt": "2018-07-05T06:26:52.578Z",
        "lastModified": "2018-07-05T06:26:52.578Z"
    },
    "isSuccess": true
}
```

## [x] 5.9 Update default monsters (backend)
    POST /api/v1/monsterDefault/{id: string}
### JSON body:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultName |Name of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster	|No |
| mDefaultGroupId |Group’s ID of this default monster|No |
| mDefaultGroupLevel |Group’s level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |

### Returns:
```json
{
    "data": {
        "id": "5b332284bdfdd84f1fbd6793",
        "mDefaultName": "mon-1",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0
        ],
        "mDefaultJobLevel": 1,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 1,
        "mDefaultTextDetail": "bobo",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "createAt": "2018-06-27T05:41:51.71Z",
        "lastModified": "2018-06-27T08:23:49.71Z"
    },
    "isSuccess": true
}
```

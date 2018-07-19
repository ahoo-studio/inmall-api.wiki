# 5. Monsters

## [x] 5.1 Get Player Monster info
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

## [x] 5.2.1 Update data monster food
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

## [x] 5.2.2 Update data monster happy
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

## [x] 5.2.3 Update data monster health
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

## [x] 5.3 Get Player Monsters in bag
    GET /api/v1/monster/inbag/{playerId : string}?page=0&limit=10&fields=mDefaultId
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| playerId |Player's ID|No | - | Yes
| page |Current page of monster in bag|Yes | 0 | Yes
| limit |Maximum page of the bag|Yes | 10 | Yes
| fields | Fields selection [mDefaultId]|Yes | - | Yes
### Returns:
```json
{
    "data": {
        "monsters": [
            {
                "_id": "5b4710930837139ebc444bae",
                "createAt": "2018-07-12T08:25:55.263Z",
                "joinChannels": [],
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "mPlayerFoodDatetime": "0001-01-01T00:00:00Z",
                "mPlayerHabit": 0,
                "mPlayerHappinessDatetime": "0001-01-01T00:00:00Z",
                "mPlayerHealthDatetime": "0001-01-01T00:00:00Z",
                "mPlayerName": "",
                "mPlayerStatusFood": 0,
                "mPlayerStatusHappiness": 0,
                "mPlayerStatusHealth": 0,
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
                "playerId": "5b2ca882bdfdd84f1fa5fe44"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 1,
        "pages": 189,
        "paging": {
            "next": "/api/v1/monster/inbag/5b2ca882bdfdd84f1fa5fe44?page=1&limit=1",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [x] 5.4 Get Player Monsters in channel.
    GET /api/v1/monster/inChannel/{playerId : string}?page=0&limit=10&fields=mDefaultId
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| playerId |Player's ID|No | - | Yes
| page |Current page of monster in bag|Yes | 0 | Yes
| limit |Maximum page of the bag|Yes | 10 | Yes
| fields | Fields selection [mDefaultId]|Yes | - | Yes
### Returns:
```json
{
    "data": {
        "monsters": [
            {
                "_id": "5b4710930837139ebc444bae",
                "createAt": "2018-07-12T08:25:55.263Z",
                "joinChannels": {
                    "_id": "5b3a13d0083713cebe481416",
                    "channelId": "5b3a13d0083713cebe481415",
                    "createAt": "2018-07-02T12:00:16.637Z",
                    "joinDateTime": "2018-07-02T12:00:16.637Z",
                    "mPlayerId": "5b4710930837139ebc444bae",
                    "playerId": "5b306dbdbdfdd84f1fae8b40"
                },
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "mPlayerFoodDatetime": "0001-01-01T00:00:00Z",
                "mPlayerHabit": 0,
                "mPlayerHappinessDatetime": "0001-01-01T00:00:00Z",
                "mPlayerHealthDatetime": "0001-01-01T00:00:00Z",
                "mPlayerName": "",
                "mPlayerStatusFood": 0,
                "mPlayerStatusHappiness": 0,
                "mPlayerStatusHealth": 0,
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
                "playerId": "5b2ca882bdfdd84f1fa5fe44"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [x] 5.5 Get All Player Monsters.
    GET /api/v1/monster/all/{playerId : string}?page=0&limit=10&fields=mDefaultId
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| playerId |Player's ID|No | - | Yes
| page |Current page of monster in bag|Yes | 0 | Yes
| limit |Maximum page of the bag|Yes | 10 | Yes
| fields | Fields selection [mDefaultId]|Yes | - | Yes
### Returns:
```json
{
    "data": {
        "monsters": [
            {
                "_id": "5b473243083713659d1b6cce",
                "createAt": "2018-07-12T10:49:39.678Z",
                "lastModified": "0001-01-01T00:00:00Z",
                "mDefaultId": "5b332284bdfdd84f1fbd6793",
                "mPlayerFoodDatetime": "0001-01-01T00:00:00Z",
                "mPlayerHabit": 0,
                "mPlayerHappinessDatetime": "0001-01-01T00:00:00Z",
                "mPlayerHealthDatetime": "0001-01-01T00:00:00Z",
                "mPlayerLastDateTime": "0001-01-01T00:00:00Z",
                "mPlayerName": "",
                "mPlayerNewDateTime": "0001-01-01T00:00:00Z",
                "mPlayerStatusFood": 0,
                "mPlayerStatusHappiness": 0,
                "mPlayerStatusHealth": 0,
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
                "playerId": "5b2ca882bdfdd84f1fa5fe44"
            }
        ],
        "pageIndex": 10,
        "pageLimit": 1,
        "pages": 180,
        "paging": {
            "next": "/api/v1/monster/all/5b2ca882bdfdd84f1fa5fe44?page=11&limit=1",
            "previous": "/api/v1/monster/all/5b2ca882bdfdd84f1fa5fe44?page=9&limit=1"
        }
    },
    "isSuccess": true
}
```

## [x] 5.6 Get default monster info
    GET /api/v1/monsterDefault/info/{id: string}
### Url Parameters:
| Field | Description | Optional | Auth
| --- | -------------| --- | --- |
| id | Default monster's ID of a player|No | Yes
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

## [x] 5.7 Update default monster info
    POST /api/v1/monsterDefault/info/{id: string}
### Url Parameters:
| Field | Description | Optional | Auth
| --- | -------------| --- | --- |
| id | Default monster's ID of a player|No | Yes
### JSON body:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultName |Name of default monster|Yes |
| mDefaultTypeId |ID of default monster|Yes |
| mDefaultJobCategory |Job Category of this default monster|Yes |
| mDefaultJobLevel |Job level of this default monster|Yes |
| mDefaultGroupId |Group's ID of this default monster|Yes |
| mDefaultGroupLevel |Group's level of this default monster|Yes |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|Yes |
| mDefaultAssetVersion |Version of this monster asset|Yes |
### Returns:
```json
{
    "data": {
        "id": "5b3dba2c083713ffc0c12788",
        "mDefaultName": "mon",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0
        ],
        "mDefaultJobLevel": 2,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 5,
        "mDefaultTextDetail": "gg",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "createAt": "2018-07-05T06:26:52.578Z",
        "lastModified": "2018-07-17T10:47:27.164Z"
    },
    "isSuccess": true
}
```

## [x] 5.8 Get default monsters list
    GET /api/v1/monsterDefault?page=0&limit=10&?sort=mDefaultGroupLevel:-1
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

## [x] 5.9 Add default monster  (backend)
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

## [x] 5.10 Update default monster (backend)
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

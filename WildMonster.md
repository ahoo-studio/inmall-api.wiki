# 5A WildMonster

## [x] 5A-1 Get wild monster by zoneType (Attach monsterDefault)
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
        "limit": 5,
        "monsters": [
            {
                "_id": "5b34c069bdfdd84f1fc77c7f",
                "count": 0,
                "createAt": "2018-06-28T11:07:49.92Z",
                "expiredDateTime": "0001-01-01T00:00:00Z",
                "isActive": false,
                "isGoldenMinutes": false,
                "isReachDateTime": true,
                "lastModified": "2018-06-28T11:07:49.92Z",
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
                "zoneTypeId": 1
            }
        ]
    },
    "isSuccess": true
}
```

## [x] 5A-2 Pick New monster to bag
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
            "_id": "5b4710930837139ebc444bae",
            "createAt": "2018-07-12T08:25:55.263Z",
            "mDefaultId": "5b332284bdfdd84f1fbd6793",
            "mPlayerFoodDatetime": "0001-01-01T00:00:00Z",
            "mPlayerHabit": 0,
            "mPlayerHappinessDatetime": "0001-01-01T00:00:00Z",
            "mPlayerHealthDatetime": "0001-01-01T00:00:00Z",
            "mPlayerName": "",
            "mPlayerStatusFood": 0,
            "mPlayerStatusHappiness": 0,
            "mPlayerStatusHealth": 0,
            "monstersDefault": {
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
    },
    "isSuccess": true
}
```

## [x] 5A-3 Add wildMonster  (backend)
    POST /api/v1/wildMonster/add
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| * All fields |- | No | admin
### Returns:
```json
{
    "data": [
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
        },
        {
            "id": "5b34c0edbdfdd84f1fc77da9",
            "mDefaultId": "5b332284bdfdd84f1fbd6793",
            "toShop": "5b34bbe41a58da6a606c9c89",
            "toMallFloor": "5b34bc381a58da6a606c9c8e",
            "count": 5,
            "zoneTypeId": 1,
            "expiredDateTime": "0001-01-01T00:00:00Z",
            "startDateTime": "0001-01-01T00:00:00Z",
            "isReachDateTime": true,
            "isActive": false,
            "isGoldenMinutes": false,
            "createAt": "2018-06-28T11:10:01.806Z",
            "lastModified": "2018-06-28T11:10:01.806Z"
        }
    ],
    "isSuccess": true
}
```
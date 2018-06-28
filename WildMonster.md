## [x] Add wildMonster  (backend)
    POST /api/v1/wildMonster/add
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| * All fields | | No | admin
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
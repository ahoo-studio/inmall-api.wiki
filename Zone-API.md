# 6. Zone type

## [x] 6.1 Get data Zone type list
    POST /api/v1/zonetype?page=0&limit=10
> **Note**  
0 World,
1 InMall,
2 InMall Floor,
3 InMall Shop

#### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| page |Current page of zone type list|Yes | 0 |
| limit |Maximum page of zone type list|Yes | 10 |
#### Returns:
```json
{
    "data": {
        "pageIndex": 0,
        "pageLimit": 2,
        "pages": 2,
        "paging": {
            "next": "/api/v1/zonetype?page=1&limit=2",
            "previous": ""
        },
        "zoneTypes": [
            {
                "id": "5b336b74bdfdd84f1fc00586",
                "zoneTypeName": "World",
                "isAtive": false,
                "zoneTypeId": 0,
                "createAt": "2018-06-27T10:53:04.301Z",
                "lastModified": "2018-06-27T10:53:04.301Z"
            },
            {
                "id": "5b337770bdfdd84f1fc07efb",
                "zoneTypeName": "InMall",
                "isAtive": false,
                "zoneTypeId": 1,
                "createAt": "2018-06-27T11:44:12.025Z",
                "lastModified": "2018-06-27T11:44:12.025Z"
            }
        ]
    },
    "isSuccess": true
}
```

## [x] 6.2 Add zone type (backend)
    POST /api/v1/zonetype
#### Json Body:
| Field | Description | Optional | Auth |
| --- | -------------|---|---|
| zoneTypeName | --- | No | admin |
| zoneTypeId | --- | No | admin |
| isAtive | --- | No | admin |
#### Returns:
```json
{
    "data": [
        {
            "id": "5b336b74bdfdd84f1fc00586",
            "zoneTypeName": "World",
            "isAtive": false,
            "zoneTypeId": 0,
            "createAt": "2018-06-27T10:53:04.301Z",
            "lastModified": "2018-06-27T10:53:04.301Z"
        }
    ],
    "isSuccess": true
}
```
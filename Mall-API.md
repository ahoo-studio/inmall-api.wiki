# 8. Mall

## [x] 8.1 Get malls list
    GET /api/v1/mall/list?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "malls": [
            {
                "id": "5b3b2d32b733055dca37bf7b",
                "mallName": "Central Chang Wattana",
                "mallDetail": "",
                "mallAddress": "",
                "mapLat": 0,
                "mapLong": 0,
                "mapOutdoorId": "",
                "mapIndoorId": "",
                "isActive": false,
                "createAt": "0001-01-01T00:00:00Z",
                "lastModified": "0001-01-01T00:00:00Z"
            },
            {
                "id": "5b3dd9c012455826051945ce",
                "mallName": "Siam Discovery",
                "mallDetail": "Siam Discovery",
                "mallAddress": "",
                "mapLat": 13.74664,
                "mapLong": 100.531586,
                "mapOutdoorId": "",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                "isActive": true,
                "createAt": "0001-01-01T00:00:00Z",
                "lastModified": "0001-01-01T00:00:00Z"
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

## [x] 8.2 Get mall info
    GET /api/v1/mall/info/{mallId : string}
### Url parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| mallId |ID of this mall|No | 0 | Yes
### Returns:
```json
{
    "data": {
        "id": "5b3dd9c012455826051945ce",
        "mallName": "Siam Discovery",
        "mallDetail": "Siam Discovery",
        "mallAddress": "",
        "mapLat": 13.74664,
        "mapLong": 100.531586,
        "mapOutdoorId": "",
        "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
        "isActive": true,
        "location": {
            "type": "",
            "coordinates": null
        },
        "createAt": "0001-01-01T00:00:00Z",
        "lastModified": "0001-01-01T00:00:00Z"
    },
    "isSuccess": true
}
```

## [x] 8.3 Get mall floor info
    POST /api/v1/mall/floor/info
### Form data:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| mallFloorId |ID of floor in mall|Yes | Yes
| mapIndoorFloorKey |Key of the indoor map on floor in mall|Yes | Yes
### Returns:
```json
{
    "data": [
        {
            "_id": "5b3ddada12455826051945cf",
            "mall": {
                "_id": "5b3dd9c012455826051945ce",
                "isActive": true,
                "mallDetail": "Siam Discovery",
                "mallName": "Siam Discovery",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                "mapLat": 13.74664,
                "mapLong": 100.531583,
                "mapOutdoorId": ""
            },
            "mallFloorName": "Siam discovery-2",
            "mallId": "5b3dd9c012455826051945ce",
            "mapIndoorFloorData": "2",
            "mapIndoorFloorKey": "Siam_discovery_2"
        }
    ],
    "isSuccess": true
}
```

## 8.4 Get data shops
    POST /api/v1/shop/list/byFloor
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallFloorId |ID of floor in mall|No | |
| pageIndex |Current page of shops on this floor|Yes | 0 |
| pageLimit |Maximum page of shops on this floor|Yes | 10 |

    POST /api/v1/shop/list/byMall

###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallId |ID of this mall|No |  |
| pageIndex |Current page of shops on this floor|Yes | 0 |
| pageLimit |Maximum page of shops on this floor|Yes | 10 |

###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        pageIndex : int,
        pageLength : int,
        pageLimit : int,
        pageTotal : int,
        mallId : int,
        mallFloorId : int,
        shops :
        [
            {
                shopId : int,
                shopName : string,
                shopDetail : string,
                shopFloor : int,
                mapLat : float,
                mapLong : float,
                mallFloorId : int,
                shopAssetId : int,
                shopLogo : string,
                shopAssetName : string,
                shopAssetDetail : string,
                shopAssetModel : string,
                shopAssetVersion : int,
                shopCategorieId : int,
                shopCategorieName : string
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

## 8.5 Add mall  (backend)

## 8.6 Update mall (backend)

## 8.7 Add floor  (backend)

## 8.8 Update floor (backend)

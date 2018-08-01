# 8A Shop

## [x] 8A-1 Get data shops by floorId
    GET /api/v1/shop/byFloorId/{mallFloorId: string}?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes
### Returns: 
```json
{
    "data": {
        "mallFloors": [
            {
                "_id": "5b34bc381a58da6a606c9c8e",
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
                "mallFloorName": "Siam discovery-G",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "G",
                "mapIndoorFloorKey": "Siam_discovery_G",
                "shop": {
                    "_id": "5b34bbe41a58da6a606c9c89",
                    "mallFloorId": "5b34bc381a58da6a606c9c8e",
                    "shopName": "seven-eleven"
                }
            }
        ],
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
``` 

## [x] 8A-2 Get data shops by MapIndoorFloorKey.
    GET /api/v1/shop/byFloorKey/{mallFloorKey: string}?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes
### Returns: 
```json
{
    "data": {
        "mallFloors": [
            {
                "_id": "5b3da1d0fdffa5083fcf2626",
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
                "mallFloorName": "Siam discovery-1",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "1",
                "mapIndoorFloorKey": "Siam_discovery_1",
                "shop": {
                    "_id": "5b3b0739aed858125ccac0fa",
                    "mallFloorId": "5b3da1d0fdffa5083fcf2626",
                    "shopName": "True Shop"
                }
            }
        ],
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [x] 8A-3 Get data shops by mallId
    POST /api/v1/shop/byMall/{mallId: string}?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes
### Returns:
```json
{
    "data": {
        "mallFloors": [
            {
                "_id": "5b34bc381a58da6a606c9c8e",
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
                "mallFloorName": "Siam discovery-G",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "G",
                "mapIndoorFloorKey": "Siam_discovery_G",
                "shop": {
                    "_id": "5b34bbe41a58da6a606c9c89",
                    "mallFloorId": "5b34bc381a58da6a606c9c8e",
                    "shopName": "seven-eleven"
                }
            }
        ],
        "pageIndex": 0,
        "pageLimit": 1,
        "pages": 5,
        "paging": {
            "next": "/api/v1/shop/byMall/5b3dd9c012455826051945ce?page=1&limit=1",
            "previous": ""
        }
    },
    "isSuccess": true
}         
```
## [x] 8A-3 Get data shops Nearby
    POST /api/v1/shop/NearBy/long=100.5488514&lat=13.8001134&page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| long |Longitude of Shop  on this floor|Yes | 0 | Yes
|lat |Longitude of shops on this floor|Yes | 10 | Yes
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes
### Returns:
```json
   "shop": [
            {
                "_id": "5b3f372c25bc001df266177b",
                "dist": {
                    "calculated": 2098.9154463510504
                },
                "location": {
                    "coordinates": [
                        100.558631896973,
                        13.8164014816284
                    ],
                    "type": "Point"
                },
                "mall": {
                    "_id": "5b5856a1aaea3c16b4f4bd64",
                    "createAt": "2018-07-25T10:53:21.35Z",
                    "isActive": true,
                    "lastModified": "",
                    "location": {
                        "coordinates": [
                            100.55863189697266,
                            13.816401481628418
                        ],
                        "type": "Point"
                    },
                    "mallAddress": "ลาดพร้าว",
                    "mallDetail": "ลาดพร้าว",
                    "mallName": "ลาดพร้าว",
                    "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                    "mapOutdoorId": "Test"
                },
                "mallFloor": {
                    "_id": "5b472cb5aaea3c304445009b",
                    "createAt": "2018-07-12T10:25:57.952Z",
                    "lastModified": "2018-07-12T10:43:32.574Z",
                    "mallFloorDetail": "Siam_discovery-999",
                    "mallFloorName": "Siam_discovery-999",
                    "mallId": "5b5856a1aaea3c16b4f4bd64",
                    "mapIndoorFloorData": "Siam_discovery-999",
                    "mapIndoorFloorKey": "555"
                },
                "mallFloorId": "5b472cb5aaea3c304445009b",
                "shopName": "seven-eleven-2"
            }
        ]
    },
```
# 8A

## [x] 8A-1 Get data shops by floorId
    GET /api/v1/shop/byFloor/{mallFloorId: string}?page=0&limit=10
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
                "mallFloorName": "Siam discovery-G",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "G",
                "mapIndoorFloorKey": "Siam_discovery_G",
                "shop": {
                    "_id": "5b34bbe41a58da6a606c9c89",
                    "mallFloorId": "5b34bc381a58da6a606c9c8e",
                    "shopName": "seven-eleven"
                }
            },
            {
                "_id": "5b34bc381a58da6a606c9c8e",
                "mallFloorName": "Siam discovery-G",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "G",
                "mapIndoorFloorKey": "Siam_discovery_G",
                "shop": {
                    "_id": "5b3f372c25bc001df266177b",
                    "mallFloorId": "5b34bc381a58da6a606c9c8e",
                    "shopName": "seven-eleven-2"
                }
            }
        ],
        "pageIndex": -1,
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

## [x] 8A-2 Get data shops by MapIndoorFloorKey.
    GET /api/v1/shop/floorKey/{mapIndoorFloorKey: string}?page=0&limit=10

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
                "mallFloorName": "Siam discovery-G",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "G",
                "mapIndoorFloorKey": "Siam_discovery_G",
                "shop": {
                    "_id": "5b34bbe41a58da6a606c9c89",
                    "mallFloorId": "5b34bc381a58da6a606c9c8e",
                    "shopName": "seven-eleven"
                }
            },
            {
                "_id": "5b34bc381a58da6a606c9c8e",
                "mallFloorName": "Siam discovery-G",
                "mallId": "5b3dd9c012455826051945ce",
                "mapIndoorFloorData": "G",
                "mapIndoorFloorKey": "Siam_discovery_G",
                "shop": {
                    "_id": "5b3f372c25bc001df266177b",
                    "mallFloorId": "5b34bc381a58da6a606c9c8e",
                    "shopName": "seven-eleven-2"
                }
            }
        ],
        "pageIndex": -1,
        "pageLimit": 2,
        "pages": 3,
        "paging": {
            "next": "/api/v1/shop/byMall/5b3dd9c012455826051945ce?page=1&limit=2",
            "previous": ""
        }
    },
    "isSuccess": true
}
```
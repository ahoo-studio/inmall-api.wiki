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
                "id": "5b3dd9c012455826051945ce",
                "mallNameEng": "mallNameEngUpdate",
                "mallDetailEng": "mallDetailEng",
                "mallAddressEng": "mallAddressEng",
                "mallNameThai": "mallNameThai",
                "mallDetailThai": "mallDetailThai",
                "mallAddressThai": "mallAddressThai",
                "mallNameChi1": "mallNameChi1",
                "mallDetailChi1": "mallDetailChi1",
                "mallAddressChi1": "mallAddressChi1",
                "mallNameChi2": "mallNameChi2",
                "mallDetailChi2": "mallDetailChi2",
                "mallAddressChi2": "mallAddressChi2",
                "mapOutdoorId": "",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                "isActive": true,
                "location": {
                    "type": "point",
                    "coordinates": [
                        13.74664,
                        100.531586
                    ]
                },
                "createAt": "0001-01-01T00:00:00Z",
                "lastModified": "0001-01-01T00:00:00Z"
            },
            {
                "id": "5b45dc38aaea3c08e0580ee0",
                "mallNameEng": "mallNameEngUpdate",
                "mallDetailEng": "mallDetailEng",
                "mallAddressEng": "mallAddressEng",
                "mallNameThai": "mallNameThai",
                "mallDetailThai": "mallDetailThai",
                "mallAddressThai": "mallAddressThai",
                "mallNameChi1": "mallNameChi1",
                "mallDetailChi1": "mallDetailChi1",
                "mallAddressChi1": "mallAddressChi1",
                "mallNameChi2": "mallNameChi2",
                "mallDetailChi2": "mallDetailChi2",
                "mallAddressChi2": "mallAddressChi2",
                "mapOutdoorId": "",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                "isActive": true,
                "location": {
                    "type": "point",
                    "coordinates": [
                        13.7646,
                        100.531586
                    ]
                },
                "createAt": "2018-07-11T10:30:16.163Z",
                "lastModified": "2018-07-11T10:30:16.163Z"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 2,
        "pages": 6,
        "paging": {
            "next": "/api/v1/mall/list?page=1&limit=2",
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
        "mallNameEng": "mallNameEng",
        "mallDetailEng": "mallDetailEng",
        "mallAddressEng": "mallAddressEng",
        "mallNameThai": "mallNameThai",
        "mallDetailThai": "mallDetailThai",
        "mallAddressThai": "mallAddressThai",
        "mallNameChi1": "mallNameChi1",
        "mallDetailChi1": "mallDetailChi1",
        "mallAddressChi1": "mallAddressChi1",
        "mallNameChi2": "mallNameChi2",
        "mallDetailChi2": "mallDetailChi2",
        "mallAddressChi2": "mallAddressChi2",
        "mapOutdoorId": "",
        "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
        "isActive": true,
        "location": {
            "type": "point",
            "coordinates": [
                13.74664,
                100.531586
            ]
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
                "location": {
                    "coordinates": [
                        13.74664,
                        100.531583
                    ],
                    "type": "point"
                },
                "mallDetail": "Siam Discovery",
                "mallName": "Siam Discovery",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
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

## 8.5 Add mall  (backend)
POST /api/v1/mall/add
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| mallName | Name of mall|No|No
| mallDetail |Detail of mall|yes|No
| mallAddress|Address of mall|yes|No
| mapOutdoorId|mapOutdoorId of mall|No|No
| mapIndoorId|mapIndoorId of mall|No|No
| isActive|isActive of mall|No|No
| location|location of mall|No|No
### Returns:
```json
{
    "data": {
        "id": "5b46c4fcaaea3c0eac69374d",
        "mallNameEng": "mallNameEng",
        "mallDetailEng": "mallDetailEng",
        "mallAddressEng": "mallAddressEng",
        "mallNameThai": "mallNameThai",
        "mallDetailThai": "mallDetailThai",
        "mallAddressThai": "mallAddressThai",
        "mallNameChi1": "mallNameChi1",
        "mallDetailChi1": "mallDetailChi1",
        "mallAddressChi1": "mallAddressChi1",
        "mallNameChi2": "mallNameChi2",
        "mallDetailChi2": "mallDetailChi2",
        "mallAddressChi2": "mallAddressChi2",
        "mapOutdoorId": "",
        "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
        "isActive": true,
        "location": {
            "type": "point",
            "coordinates": [
                13.7646,
                100.531586
            ]
        },
        "createAt": "2018-07-12T03:03:24.596Z",
        "lastModified": "2018-07-12T03:03:24.596Z"
    },
    "isSuccess": true
}
```

## 8.6 Update mall (backend)
POST /api/v1/mall/{mallId : string}
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| mallName | Name of mall|No|No
| mallDetail |Detail of mall|yes|No
| mallAddress|Address of mall|yes|No
| mapOutdoorId|mapOutdoorId of mall|No|No
| mapIndoorId|mapIndoorId of mall|No|No
| isActive|isActive of mall|No|No
| location|location of mall|No|No
### Returns:
```json
{
    "data": {
        "id": "5b46c4fcaaea3c0eac69374d",
        "mallNameEng": "mallNameEng",
        "mallDetailEng": "mallDetailEng",
        "mallAddressEng": "mallAddressEng",
        "mallNameThai": "mallNameThai",
        "mallDetailThai": "mallDetailThai",
        "mallAddressThai": "mallAddressThai",
        "mallNameChi1": "mallNameChi1",
        "mallDetailChi1": "mallDetailChi1",
        "mallAddressChi1": "mallAddressChi1",
        "mallNameChi2": "mallNameChi2",
        "mallDetailChi2": "mallDetailChi2",
        "mallAddressChi2": "mallAddressChi2",
        "mapOutdoorId": "",
        "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
        "isActive": true,
        "location": {
            "type": "point",
            "coordinates": [
                13.7646,
                100.531586
            ]
        },
        "createAt": "2018-07-12T03:03:24.596Z",
        "lastModified": "2018-07-12T03:03:24.596Z"
    },
    "isSuccess": true
}
```
## 8.7 Add floor  (backend)
POST /api/v1/mall/floor/add
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| mallFloorName|mallFloorName of floor in mallFloor|No|No
| mallFloorDetail|mallFloorDetail in mallFloor|Yes |No
| mallId|mallId in mall|No |No
| mapIndoorFloorData|mapIndoorFloorData in mallFloor|Yes |No
| mapIndoorFloorKey|mapIndoorFloorKey in mallFloor|Yes |No

### Returns:
```json
{
    "data": {
        "id": "5b47268aaaea3c3044450099",
        "mallFloorName": "Siam_discovery-100",
        "mallFloorDetail": "Siam_discovery-100",
        "mapIndoorFloorKey": "100",
        "mapIndoorFloorData": "Siam_discovery-100",
        "mallId": "5b45dc38aaea3c08e0580ee0",
        "createAt": "2018-07-12T09:59:38.882Z",
        "lastModified": "2018-07-12T09:55:07.36Z",
        "mall": {
            "id": "5b45dc38aaea3c08e0580ee0",
            "mallName": "new mall",
            "mallDetail": "new Detail",
            "mallAddress": "news Address",
            "mapOutdoorId": "",
            "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
            "isActive": true,
            "location": {
                "type": "point",
                "coordinates": [
                    13.7646,
                    100.531586
                ]
            },
            "createAt": "2018-07-11T10:30:16.163Z",
            "lastModified": "2018-07-11T10:30:16.163Z"
        }
    },
    "isSuccess": true
}
```
## 8.8 Update floor (backend)
POST /api/v1/mall/floor/{mallId : string}
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| mallFloorName|mallFloorName of floor in mallFloor|No|No
| mallFloorDetail|mallFloorDetail in mallFloor|Yes |No
| mallId|mallId in mall|No |No
| mapIndoorFloorData|mapIndoorFloorData in mallFloor|Yes |No
| mapIndoorFloorKey|mapIndoorFloorKey in mallFloor|Yes |No

### Returns:
```json
{
    "data": {
        "id": "5b47268aaaea3c3044450099",
        "mallFloorName": "Siam_discovery-100",
        "mallFloorDetail": "Siam_discovery-100",
        "mapIndoorFloorKey": "100",
        "mapIndoorFloorData": "Siam_discovery-100",
        "mallId": "5b45dc38aaea3c08e0580ee0",
        "createAt": "2018-07-12T09:59:38.882Z",
        "lastModified": "2018-07-12T09:55:07.36Z",
        "mall": {
            "id": "5b45dc38aaea3c08e0580ee0",
            "mallName": "new mall",
            "mallDetail": "new Detail",
            "mallAddress": "news Address",
            "mapOutdoorId": "",
            "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
            "isActive": true,
            "location": {
                "type": "point",
                "coordinates": [
                    13.7646,
                    100.531586
                ]
            },
            "createAt": "2018-07-11T10:30:16.163Z",
            "lastModified": "2018-07-11T10:30:16.163Z"
        }
    },
    "isSuccess": true
}
```
## 8.9 Mall nearBy
GET /api/v1/mall/nearBy
### Url parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of Malls list|Yes | 0 | Yes
| limit |Maximum page of Malls list|Yes | 10 | Yes
|lat|lattiude|No|No||
|long|longitude|No|No||
|min|minDistance|yes|No||
|max|maxDistance|yes|No||
### Returns:
```json
{
    "data": {
        "malls": [
            {
                "id": "5b3dd9c012455826051945ce",
                "mallName": "Siam Discovery",
                "mallDetail": "Siam Discovery",
                "mallAddress": "",
                "mapOutdoorId": "",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                "isActive": true,
                "location": {
                    "type": "point",
                    "coordinates": [
                        13.74664,
                        100.531586
                    ]
                },
                "createAt": "0001-01-01T00:00:00Z",
                "lastModified": "0001-01-01T00:00:00Z"
            },
            {
                "id": "5b45dc38aaea3c08e0580ee0",
                "mallName": "new mall",
                "mallDetail": "new Detail",
                "mallAddress": "news Address",
                "mapOutdoorId": "",
                "mapIndoorId": "EIM-1dcaab70-7cc6-4673-8f9a-4f78dc9409cb",
                "isActive": true,
                "location": {
                    "type": "point",
                    "coordinates": [
                        13.7646,
                        100.531586
                    ]
                },
                "createAt": "2018-07-11T10:30:16.163Z",
                "lastModified": "2018-07-11T10:30:16.163Z"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 2,
        "pages": 6,
        "paging": {
            "next": "/api/v1/mall/nearBy?page=1&limit=2",
            "previous": ""
        }
    },
    "isSuccess": true
}
```
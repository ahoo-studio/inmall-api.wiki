# 2. Costumes API

### 2.1 Get data costumes store list
*    POST /api/v1/costumeStore?page=0&limit=10
###### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| page |Current index of page|Yes | 0 | Yes
| limit |Maximum of page|Yes | 10 | Yes
###### Returns:
```json
{
    "data": [
            {
                "id": "5b31d6f0bdfdd84f1fb77e2d",
                "costumeNameEng": "costumeNameEng",
                "costumeDetailEng": "costumeDetailEng",
                "costumeNameThai": "costumeNameThai",
                "costumeDetailThai": "costumeDetailThai",
                "costumeNameChi1": "costumeNameChi1",
                "costumeDetailChi1": "costumeDetailChi1",
                "costumeNameChi2": "costumeNameChi2",
                "costumeDetailChi2": "costumeDetailChi2",
                "coin": 1000,
                "diamond": 1,
                "isActive": true,
                "createAt": "2018-06-26T06:07:06.023Z",
                "lastModified": "2018-06-26T07:37:52.906Z"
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

### 2.2 Add costumes store (backend)
*    POST /api/v1/costumeStore/add
###### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| costumeNameEng |NameEnglist of the costume|No | admin
| costumeDetailEng |DetailEnglist about this costume|Yes | admin
| costumeNameThai |NameThai of the costume|No | admin
| costumeDetailThai |DetailThai about this costume|Yes | admin
| costumeNameChi1 |Name Chinese of the costume|No | admin
| costumeDetailChi1 |Detail Chinese about this costume|Yes | admin
| costumeNameChi2  |Name Chinese 2 of the costume|No | admin
| costumeDetailChi2 |Detail Chinese 2 about this costume|Yes | admin
| coin |Costume price in coins|No | admin
| diamond |Costume price in diamonds|No | admin
| isActive |Can interact with|No | admin
###### Returns:
```json
{
    "data": [
        {
            "id": "5b31c2efbdfdd84f1fb62fc2",
            "costumeName": "test boobo",
            "costumeDetail": "",
            "coin": 1,
            "diamond": 500,
            "isActive": true,
            "createAt": "2018-06-26T04:41:45.477Z",
            "lastModified": "2018-06-26T04:41:45.477Z"
        }
    ],
    "isSuccess": true
}
```

#### 2.3 Delete costumes store (backend)
    DELETE /api/v1/costumeStore/{id : string}
###### Query parameters:
| Field | Description | Optional | Auth
| --- | --------------|---|---|
###### Returns:
```json
{
    "data": null,
    "isSuccess": true
}
```

#### 2.4 Update costumes store (backend)
    POST /api/v1/costumeStore/{id: string}
###### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---|---| 
| costumeNameEng |NameEnglist of the costume|No | admin
| costumeDetailEng |DetailEnglist about this costume|Yes | admin
| costumeNameThai |NameThai of the costume|No | admin
| costumeDetailThai |DetailThai about this costume|Yes | admin
| costumeNameChi1 |Name Chinese of the costume|No | admin
| costumeDetailChi1 |Detail Chinese about this costume|Yes | admin
| costumeNameChi2  |Name Chinese 2 of the costume|No | admin
| costumeDetailChi2 |Detail Chinese 2 about this costume|Yes | admin
| coin |Price of a costume by coins|Yes | admin
| diamond |Price of a costume by diamonds|Yes | admin
| isActive |Can buy or not|Yes | admin
###### Returns:
```json
{
    "data": {
        "id": "5b31d6f0bdfdd84f1fb77e2d",
        "costumeName": "test update",
        "costumeDetail": "A+",
        "coin": 1000,
        "diamond": 1,
        "isActive": true,
        "createAt": "2018-06-26T06:07:06.023Z",
        "lastModified": "2018-06-26T07:37:52.906Z"
    },
    "isSuccess": true
}
```

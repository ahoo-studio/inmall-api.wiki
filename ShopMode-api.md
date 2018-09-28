# 14. ShopMode 

## [x] 14.1 Get ShopMode
    GET /api/v1/shopMode
###  Query parameters:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
| page |Current index of page|Yes | 
| limit |Maximum of page|Yes | 10 |
###### Returns:
```json
{
    "data": {
        "pageIndex": 0,
        "pageLimit": 10,
        "pages": 1,
        "paging": {
            "next": "/api/v1/shopMode/?page=1&limit=10",
            "previous": ""
        },
        "shopMode": [
            {
                "_id": "5b8f2108aaea3c2b00ef6ab9",
                "createAt": "2018-09-05T00:19:20.061Z",
                "shopModeAssertMode": "",
                "shopModeDetailChi1": "shopModelDetailChi1",
                "shopModeDetailChi2": "shopModelDetailChi2",
                "shopModeDetailEng": "shopModelDetailEng",
                "shopModeDetailThai": "shopModelDetailThai",
                "shopModeNameChi1": "shopModelNameChi1",
                "shopModeNameChi2": "shopModelNameChi2",
                "shopModeNameEng": "shopModelNameEng",
                "shopModeNameThai": "shopModelNameThai",
                "shopModelAssertVersion": "shopModelAssertVersion"
            },
            {
                "_id": "5b8f2159aaea3c2b00ef6aba",
                "createAt": "2018-09-05T00:20:41.105Z",
                "shopModeAssertMode": "shopModelAssertModel",
                "shopModeDetailChi1": "shopModelDetailChi1",
                "shopModeDetailChi2": "shopModelDetailChi2",
                "shopModeDetailEng": "shopModelDetailEng",
                "shopModeDetailThai": "shopModelDetailThai",
                "shopModeNameChi1": "shopModelNameChi1",
                "shopModeNameChi2": "shopModelNameChi2",
                "shopModeNameEng": "shopModelNameEng",
                "shopModeNameThai": "shopModelNameThai",
                "shopModelAssertVersion": "shopModelAssertVersion"
            }
        ]
    },
    "isSuccess": true
}
```

## [x] 14.2 Add ShopMode
    POST /api/v1/shopMode/add
### Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|shopModeNameEng |Name of ShopMode English |yes |
|shopModeNameThai |Name of ShopMode Thai |yes |
|shopModeNameChi1 |Name of ShopMode Chinese |yes |
|shopModeNameChi2 |Name of ShopMode Chinese 2 |yes |
|shopModeDetailEng |Detail of ShopMode English |yes |
|shopModeDetailThai |Detail of ShopMode Thai |yes |
|shopModeDetailChi1 |Detail of ShopMode Chinese |yes |
|shopModeDetailChi2 |Detail of ShopMode Chinese 2 |yes |
|shopModeAssertMode|AssertMode of shopMode|yes|
|shopModelAssertVersion|AssertVersion of shopMode|yes|
###### Returns:
```json
{
    "data": {
        "_id": "5b8f21e9aaea3c26689b4151",
        "lastModified": "2018-09-05T00:28:23.876Z",
        "shopModeAssertMode": "shopModelAssertModel",
        "shopModeAssertVersion": "shopModelAssertVersion",
        "shopModeDetailChi1": "shopModelDetailChi1",
        "shopModeDetailChi2": "shopModelDetailChi2",
        "shopModeDetailEng": "shopModelDetailEng",
        "shopModeDetailThai": "shopModelDetailThai",
        "shopModeNameChi1": "shopModelNameChi1",
        "shopModeNameChi2": "shopModelNameChi2",
        "shopModeNameEng": "shopModelNameEng",
        "shopModeNameThai": "shopModelNameThai"
    },
    "isSuccess": true
}
```

## [x] 14.3 Update ShopMode
    POST /api/v1/shopMode/{id:string}
### Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|shopModeNameEng |Name of ShopMode English |yes |
|shopModeNameThai |Name of ShopMode Thai |yes |
|shopModeNameChi1 |Name of ShopMode Chinese |yes |
|shopModeNameChi2 |Name of ShopMode Chinese 2 |yes |
|shopModeDetailEng |Detail of ShopMode English |yes |
|shopModeDetailThai |Detail of ShopMode Thai |yes |
|shopModeDetailChi1 |Detail of ShopMode Chinese |yes |
|shopModeDetailChi2 |Detail of ShopMode Chinese 2 |yes |
|shopModeAssertMode|AssertMode of shopMode|yes|
|shopModelAssertVersion|AssertVersion of shopMode|yes|
###### Returns:
```json
{
    "data": {
        "_id": "5b8f21e9aaea3c26689b4151",
        "lastModified": "2018-09-05T00:28:23.876Z",
        "shopModeAssertMode": "shopModelAssertModel",
        "shopModeAssertVersion": "shopModelAssertVersion",
        "shopModeDetailChi1": "shopModelDetailChi1",
        "shopModeDetailChi2": "shopModelDetailChi2",
        "shopModeDetailEng": "shopModelDetailEng",
        "shopModeDetailThai": "shopModelDetailThai",
        "shopModeNameChi1": "shopModelNameChi1",
        "shopModeNameChi2": "shopModelNameChi2",
        "shopModeNameEng": "shopModelNameEng",
        "shopModeNameThai": "shopModelNameThai"
    },
    "isSuccess": true
}
```
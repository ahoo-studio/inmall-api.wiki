# 15. shopAsserts

## [x] 15.1 Get shopAsserts
    GET /api/v1/shopAsserts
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
            "next": "",
            "previous": ""
        },
        "shopAsserts": [
            {
                "ShopAssertNameChi1": "shopAssertNameChi1",
                "ShopAssertNameChi2": "shopAssertNameChi2",
                "ShopAssertNameEng": "shopAssertNameEng",
                "ShopAssertNameThai": "shopAssertNameThai",
                "_id": "5b8f98519c7669000105fdbd",
                "createAt": "2018-09-05T08:48:17.06Z",
                "fileNameLogo1": "test",
                "fileNameLogo2": "test",
                "shopAssertDetailChi1": "shopAssertDetailCh1",
                "shopAssertDetailChi2": "shopAssertDetailCh2",
                "shopAssertDetailEng": "shopAssertDetailEng",
                "shopAssertDetailThai": "shopAssertDetailThai",
                "shopAssertVersion": 1,
                "shopCategoryId": "5b8ebb87aaea3c3b5c12dd34"
            },
            {
                "ShopAssertNameChi1": "shopAssertNameChi1",
                "ShopAssertNameChi2": "shopAssertNameChi2",
                "ShopAssertNameEng": "shopAssertNameEng",
                "ShopAssertNameThai": "shopAssertNameThai",
                "_id": "5b8f98afd869110001ec443f",
                "createAt": "2018-09-05T08:49:51.62Z",
                "fileNameLogo1": "test",
                "fileNameLogo2": "test",
                "shopAssertDetailChi1": "shopAssertDetailCh1",
                "shopAssertDetailChi2": "shopAssertDetailCh2",
                "shopAssertDetailEng": "shopAssertDetailEng",
                "shopAssertDetailThai": "shopAssertDetailThai",
                "shopAssertVersion": 1,
                "shopCategoryId": "5b8ebb87aaea3c3b5c12dd34"
            },
            {
                "ShopAssertNameChi1": "shopAssertNameChi1",
                "ShopAssertNameChi2": "shopAssertNameChi2",
                "ShopAssertNameEng": "shopAssertNameEng",
                "ShopAssertNameThai": "shopAssertNameThai",
                "_id": "5b8f9a8c7f58a3000105a0d9",
                "createAt": "2018-09-05T08:57:48.719Z",
                "fileNameLogo1": "test",
                "fileNameLogo2": "test",
                "shopAssertDetailChi1": "shopAssertDetailCh1",
                "shopAssertDetailChi2": "shopAssertDetailCh2",
                "shopAssertDetailEng": "shopAssertDetailEng",
                "shopAssertDetailThai": "shopAssertDetailThai",
                "shopAssertVersion": 1,
                "shopCategoryId": "5b8ebb87aaea3c3b5c12dd34"
            }
        ]
    },
    "isSuccess": true
}
```
## [x] 15.2 Add shopAsserts
    POST /api/v1/shopAsserts/add
###  Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|shopAssertNameEng | Name of ShopAssert English |yes  |
|shopAssertNameThai | Name of ShopAssert Thai |yes  |
|shopAssertNameChi1 | Name of ShopAssert Chinese |yes  |
|shopAssertNameChi2 | Name of ShopAssert Chinese 2 |yes  |
|shopAssertDetailEng | Detail of ShopAssert English |yes  |
|shopAssertDetailThai | Detail of ShopAssert Thai |yes  |
|shopAssertDetailChi1 | Detail of ShopAssert Chinese |yes  |
|shopAssertDetailChi2 | Detail of ShopAssert Chinese 2 |yes  |
|shopAssertVersion |Version of shopAssert |yes|
|shopCategoryId| shopCategoryId of shopCategory |yes|
|fileNameLogo1|fileNameLogo1  |yes|
|fileNameLogo2|fileNameLogo2  |yes|
```json
{
    "data": {
        "ShopAssertNameChi1": "shopAssertNameChi1",
        "ShopAssertNameChi2": "shopAssertNameChi2",
        "ShopAssertNameEng": "shopAssertNameEng",
        "ShopAssertNameThai": "shopAssertNameThai",
        "_id": "5b8f94c0aaea3c1f00bd11cb",
        "createAt": "2018-09-05T08:33:04.516Z",
        "fileNameLogo1": "test",
        "fileNameLogo2": "test",
        "shopAssertDetailEng": "shopAssertDetailEng",
        "shopAssertDetailThai": "shopAssertDetailThai",
        "shopAssertVersion": 0,
        "shopCategoryId": "5b8ebb87aaea3c3b5c12dd34"
    },
    "isSuccess": true
}
```
## [x] 15.3 Update shopAsserts
    POST /api/v1/shopAsserts/{id:string}
###  Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|shopAssertNameEng | Name of ShopAssert English |yes  |
|shopAssertNameThai | Name of ShopAssert Thai |yes  |
|shopAssertNameChi1 | Name of ShopAssert Chinese |yes  |
|shopAssertNameChi2 | Name of ShopAssert Chinese 2 |yes  |
|shopAssertDetailEng | Detail of ShopAssert English |yes  |
|shopAssertDetailThai | Detail of ShopAssert Thai |yes  |
|shopAssertDetailChi1 | Detail of ShopAssert Chinese |yes  |
|shopAssertDetailChi2 | Detail of ShopAssert Chinese 2 |yes  |
|shopAssertVersion |Version of shopAssert |yes|
|shopCategoryId| shopCategoryId of shopCategory |yes|
|fileNameLogo1|fileNameLogo1  |yes|
|fileNameLogo2|fileNameLogo2  |yes|
```json
{
    "data": {
        "ShopAssertNameChi1": "shopAssertNameChi1",
        "ShopAssertNameChi2": "shopAssertNameChi2",
        "ShopAssertNameEng": "shopAssertNameEng",
        "ShopAssertNameThai": "shopAssertNameThai",
        "_id": "5b8f94c0aaea3c1f00bd11cb",
        "createAt": "2018-09-05T08:33:04.516Z",
        "fileNameLogo1": "test",
        "fileNameLogo2": "test",
        "shopAssertDetailEng": "shopAssertDetailEng",
        "shopAssertDetailThai": "shopAssertDetailThai",
        "shopAssertVersion": 0,
        "shopCategoryId": "5b8ebb87aaea3c3b5c12dd34"
    },
    "isSuccess": true
}
```
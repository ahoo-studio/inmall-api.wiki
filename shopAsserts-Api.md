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
                "_id": "5bb7779b68efd87103266967",
                "created_at": "2018-08-29T11:22:16.859Z",
                "fileNameLogo1": "test.png",
                "fileNameLogo2": "test.png",
                "shopAssertDetail": {
                    "chi1": "shopAssertDetail",
                    "chi2": "shopAssertDetail",
                    "eng": "shopAssertDetail",
                    "thai": "shopAssertDetail"
                },
                "shopAssertModel": "shopAssertModel",
                "shopAssertName": {
                    "chi1": "shopAssertName",
                    "chi2": "shopAssertName",
                    "eng": "shopAssertName",
                    "thai": "shopAssertName"
                },
                "shopAssertVersion": 1,
                "updated_at": "2018-08-29T11:47:17.098Z"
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
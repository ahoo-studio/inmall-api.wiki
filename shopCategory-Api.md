# 17.ShopCategory 

## [x] 17.1 Get ShopCategory
    GET /api/v1/shopCategory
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
        "shopCategories": [
            {
                "_id": "5b8ebab4aaea3c3ff0a10469",
                "createAt": "2018-09-04T17:02:44.736Z",
                "shopCategoryNameChi1": "shopCategoryNameChi1",
                "shopCategoryNameChi2": "shopCategoryNameChi2",
                "shopCategoryNameEng": "shopCategoryNameEng",
                "shopCategoryNameThai": "shopCategoryNameThai"
            },
            {
                "_id": "5b8ebb87aaea3c3b5c12dd34",
                "createAt": "2018-09-04T17:06:15.678Z",
                "lastModified": "2018-09-04T23:45:47.696Z",
                "shopCategoryNameChi1": "shopCategoryNameChi1",
                "shopCategoryNameChi2": "shopCategoryNameChi2",
                "shopCategoryNameEng": "shopCategoryNameEng",
                "shopCategoryNameThai": "shopCategoryNameThai"
            },
            {
                "_id": "5b8f64c0aaea3c2f484f2713",
                "createAt": "2018-09-05T05:08:16.139Z",
                "shopCategoryNameChi1": "shopCategoryNameChi1",
                "shopCategoryNameChi2": "shopCategoryNameChi2",
                "shopCategoryNameEng": "shopCategoryNameEng",
                "shopCategoryNameThai": "shopCategoryNameThai"
            },
            {
                "_id": "5b8f66b8aaea3c2a10f09f7b",
                "createAt": "2018-09-05T05:16:40.407Z",
                "shopCategoryNameChi1": "shopCategoryNameChi1",
                "shopCategoryNameChi2": "shopCategoryNameChi2",
                "shopCategoryNameEng": "shopCategoryNameEng",
                "shopCategoryNameThai": "shopCategoryNameThai"
            }
        ]
    },
    "isSuccess": true
}
```

## [x] 16.2 Add shopCategory
    POST /api/v1/shopCategory/Add
### Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|shopCategoryNameEng| Name of ShopCategory English|yes  |
|shopCategoryNameThai| Name of ShopCategory Thai|yes  |
|shopCategoryNameChi1| Name of ShopCategory Chinese|yes  |
|shopCategoryNameChi2| Name of ShopCategory Chinese 2|yes  |

###### Returns:
```json
{
    "data": {
        "_id": "5b90c00d7f58a3000105a0dc",
        "createAt": "2018-09-06T05:50:05.111Z",
        "shopCategoryNameChi1": "shopCategoryNameChi1",
        "shopCategoryNameChi2": "shopCategoryNameChi2",
        "shopCategoryNameEng": "shopCategoryNameEng",
        "shopCategoryNameThai": "shopCategoryNameThai"
    },
    "isSuccess": true
}
```

## [x] 16.3 Update shopCategory
    POST /api/v1/shopCategory/{id:string}
### Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|shopCategoryNameEng| Name of ShopCategory English|yes  |
|shopCategoryNameThai| Name of ShopCategory Thai|yes  |
|shopCategoryNameChi1| Name of ShopCategory Chinese|yes  |
|shopCategoryNameChi2| Name of ShopCategory Chinese 2|yes  |

###### Returns:
```json
{
    "data": {
        "_id": "5b90c00d7f58a3000105a0dc",
        "createAt": "2018-09-06T05:50:05.111Z",
        "lastModified": "2018-09-06T05:51:33.781Z",
        "shopCategoryNameChi1": "shopCategoryNameChi1",
        "shopCategoryNameChi2": "shopCategoryNameChi2",
        "shopCategoryNameEng": "shopCategoryNameEng",
        "shopCategoryNameThai": "shopCategoryNameThai"
    },
    "isSuccess": true
}
```
# 17.ShopCategory 

## [x] 17.1 Get ShopCategory
    GET /api/v1/shopCategories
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
                "_id": "5bb756f5cf7ae9e79e22de47",
                "created_at": "2018-08-29T11:22:16.859Z",
                "shopCategorieName": {
                    "chi1": "shopCategorieName",
                    "chi2": "shopCategorieName",
                    "eng": "shopCategorieName",
                    "thai": "shopCategorieName"
                },
                "updated_at": "2018-08-29T11:47:17.098Z"
            },
            {
                "_id": "5bc80050fe13591498001fa2",
                "created_at": "2018-10-18T03:38:56Z",
                "shopCategorieName": {
                    "chi1": "testttt",
                    "chi2": "testttt",
                    "eng": "testtt",
                    "thai": "testtt"
                },
                "updated_at": "2018-10-18T03:40:37Z"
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
|shopCategoryName| Name of ShopCategory|yes  |

###### Returns:
```json
{
    "data": {
        "_id": "5b90c00d7f58a3000105a0dc",
        "createAt": "2018-09-06T05:50:05.111Z",
        "shopCategoryName":{
                 "eng":"shopCategoryName",
                 "thai":"shopCategoryName",
                 "chi1":"shopCategoryName",
                 "chi2":"shopCategoryName"
         }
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
        "created_at": "2018-09-06T05:50:05.111Z",
        "updated_at": "2018-09-06T05:51:33.781Z",
        "shopCategoryName":{
                 "eng":"shopCategoryName",
                 "thai":"shopCategoryName",
                 "chi1":"shopCategoryName",
                 "chi2":"shopCategoryName"
        }
    },
    "isSuccess": true
}
```
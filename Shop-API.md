# 8A

## ...[] 8A.1 Get data shops
    GET /api/v1/shop/list/byFloor/{mallFloorId: string}?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---| --- |
| page |Current page of shops on this floor|Yes | 0 | Yes
| limit |Maximum page of shops on this floor|Yes | 10 | Yes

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

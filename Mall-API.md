# 8. Mall

## 8.1 Getdata malls
    POST /api/v1/mall/list
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| pageIndex |Current page of Malls list|Yes | 0 |
| pageLimit |Maximum page of Malls list|Yes | 10 |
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
        malls :
        [
            {
                mallId : int,
                mallName : string,
                mallDetail : text,
                mallAddress : text,
                mapLat : float,
                mapLong : float,
                mapOutdoorId : string,
                mapIndoorId : string,
                isActive : bool
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

## 8.2 Getdata mall info
    POST /api/v1/mall/info
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallId |ID of this mall|No | 0 |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        mall :
        {
            mallId : int,
            mallName : string,
            mallDetail : text,
            mallAddress : text,
            mapLat : float,
            mapLong : float,
            mapOutdoorId : string,
            mapIndoorId : string,
            isActive : bool
            floors :
            [
                {
                    mallFloorId : int,
                    mallFloorName : string,
                    mallFloorDetail : string,
                    mapIndoorFloorKey : string,
                    mapIndoorFloorData : string,
                }, ...
            ],
        }
    }
    errorCode : int,
    errorMessage : string
}
```

## 8.2 Getdata floor info
    POST /api/v1/mall/floor/info
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mallFloorId |ID of floor in mall|Yes |
| mapIndoorFloorKey |Key of the indoor map on floor in mall|Yes |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        mallId : int,
        mallName : string,
        mallDetail : text,
        mallAddress : text,
        mapLat : float,
        mapLong : float,
        mapOutdoorId : string,
        mapIndoorId : string,
        floors :
        [
            {
                mallFloorId : int,
                mallFloorName : string,
                mallFloorDetail : string,
                mapIndoorFloorKey : string,
                mapIndoorFloorData : string,
            }, ...
        ],
        floor :
        {
            mallFloorId : int,
            mallFloorName : string,
            mallFloorDetail : string,
            mapIndoorFloorKey : string,
            mapIndoorFloorData : string,
        }
    }
    errorCode : int,
    errorMessage : string
}
```

## 8.3 Getdata shops

    POST /api/v1/shop/list/byFloor

###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallFloorId |ID of floor in mall|No | |
| pageIndex |Current page of shops on this floor|Yes | 0 |
| pageLimit |Maximum page of shops on this floor|Yes | 10 |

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

## 8.4 Add mall  (backend)

## 8.5 Update mall (backend)

## 8.6 Add floor  (backend)

## 8.7 Update floor (backend)

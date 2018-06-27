# 6. Zone type

## 6.1 Get data Zone type list
    POST /api/v1/zonetype/list
> **Note**  
    0 : WORLD  
    1 : MALL  
    2 : SHOP

**Query parameters:**
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| pageIndex |Current page of zone type list|Yes | 0 |
| pageLimit |Maximum page of zone type list|Yes | 10 |
**Returns:**
```javascript
{
    isSuccess : bool,
    data :
    {
        pageIndex : int,
        pageLength : int,
        pageLimit : int,
        pageTotal : int,
        stickers :
        [
            {
                zoneTypeId : int,
                zoneTypeName : int,
                isActive : int,
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

## 6.2 Add zone type (backend)

## 6.3 Update zone type (backend)
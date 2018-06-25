### 2. Costumes API

##### 2.1 Getdata costumes store list
*    POST /api/v1/costumesStore/list
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| pageIndex |Current index of page|Yes | 0 |
| pageLimit |Maximum of page|Yes | 10 |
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
        costumes :
        [
            {
                costumeId : int,
                costumeName : string,
                costumeDetail : string,
                coin : int,
                diamond : int,
                isActive : bool
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```
##### 2.2 Add costumes store (backend)
    POST /api/v1/costumesStore/add
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| costumeName |Name of the costume|No |
| costumeDetail |Detail about this costume|Yes |
| coin |Costume price in coins|No |
| diamond |Costume price in diamonds|No |
| isActive |Can interact with|No |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        costumeId : int,
    }
    errorCode : int,
    errorMessage : string
}
```


##### 2.3 Delete costumes store (backend)
    DELETE /api/v1/costumesStore/{id}
###### Query parameters:
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```
##### 2.4 Update costumes store (backend)
    POST /api/v1/costumesStore/update
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| costumeId |ID of a costume|No |
| costumeName |Name of a costume|Yes |
| costumeDetail |Detail of this costume|Yes |
| coin |Price of a costume by coins|Yes |
| diamond |Price of a costume by diamonds|Yes |
| isActive |Can buy or not|Yes |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        costumeId : int,
    }
    errorCode : int,
    errorMessage : string
}
```

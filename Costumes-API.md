### 2. Costumes API

##### 2.1 Get data costumes store list
*    POST /api/v1/costumeStore/list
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
*    POST /api/v1/costumeStore/add
###### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| costumeName |Name of the costume|No | admin
| costumeDetail |Detail about this costume|Yes | admin
| coin |Costume price in coins|No | admin
| diamond |Costume price in diamonds|No | admin
| isActive |Can interact with|No | admin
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
    DELETE /api/v1/costumeStore/{id}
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
    POST /api/v1/costumeStore/update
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

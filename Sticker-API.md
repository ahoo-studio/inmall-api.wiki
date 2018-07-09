# 4. Sticker

## 4.1 Get data sticker list by channel
    POST /api/v1/sticker/byChannel
> **Note**
POST byChannel : where inChannel=channelId and limit
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| channelId |ID of channel|No | |
| pageIndex |Current channels page|Yes | 0 |
| pageLimit |Maximum of channels page|Yes | 10 |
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
        stickers :
        [
            {
                mStickerId : int,
                stickerStoreId : int,
                sendFromId : int,
                sendToId : int,
                inChannel : int,
                stickerStoreName : string,
                stickerStoreDetail : int,
                stickerStoreLevel : int,
                stickerStoreImage : string,
                coin : int,
                diamond : int,
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

## 4.2 Get data sticker list by monster
    POST /api/v1/sticker/byTo
    POST /api/v1/sticker/byFrom
> **Note**
POST byTo : where sendFromId=mPlayerId and limit
POST byFrom : where sendToId=PlayerId and limit
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mPlayerId |Get player's monster ID|No ||
| pageIndex |Current page|Yes | 0 |
| pageLimit |Maximum page|Yes | 10 |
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
        stickers :
        [
            {
                mStickerId : int,
                stickerStoreId : int,
                sendFromId : int,
                sendToId : int,
                inChannel : int,
                stickerStoreName : string,
                stickerStoreDetail : int,
                stickerStoreLevel : int,
                stickerStoreImage : string,
                coin : int,
                diamond : int,
            }, ...
        ]
    }

    errorCode : int,
    errorMessage : string
}
```

## 4.3 Add sticker to friend
    POST /api/v1/sticker/toFried
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| stickerStoreId |ID of this sticker in store|No |
| sendFromId |This sticker is sent grom whose's ID|No |
| sendToId |ID that this sticker is sent to|No |
| inChannel |which channel|No |

###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

## 4.4 Getdata sticker store list
    POST /api/v1/stickerStore/list
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| pageIndex |Current page of sticker|Yes | 0 |
| pageLimit |Maximum page of sticker|Yes | 10 |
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
        stickers :
        [
            {
                stickerStoreId : int,
                stickerStoreName : string,
                stickerStoreDetail : string,
                stickerStoreLevel : int,
                stickerStoreImage : string,
                coin : int,
                diamond : int
                isActive : bool
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

## [x] 4.5 Add sticker store (backend)
    POST /api/v1/stickerStore/add
### JSON body:
| Field | Description | Optional | Auth
| --- | -------------|---| --- |
| stickerStoreName |Name of the sticker in the store|No | admin
| stickerStoreDetail |Sticker’s detail|Yes | admin
| stickerStoreLevel |Sticker’s level|No | admin
| stickerStoreImage |Path of the Sticker’s image|No | admin
| coin |Price of the sticker by coins|No | admin
| diamond |Price of the sticker by diamonds|No | admin
| isActive |Can interract or not|Yes | admin

### Returns:
```json
{
    "data": {
        "id": "",
        "stickerStoreName": "Totodile",
        "stickerStoreDetail": "",
        "stickerStoreLevel": 1,
        "stickerStoreImage": "https://vignette.wikia.nocookie.net/pokemon/images/d/df/158Totodile.png/revision/latest/scale-to-width-down/200?cb=20140329012507",
        "coin": 150,
        "diamond": 10,
        "isActive": false,
        "createAt": "2018-07-06T18:53:24.237018144+07:00",
        "lastModified": "0001-01-01T00:00:00Z"
    },
    "isSuccess": true
}
```

## 4.6 Update sticker store(backend)
    POST /api/v1/stickerStore/update
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| stickerStoreId |ID of the sticker in the store|No |
| stickerStoreName |Name of the sticker in the store|Yes |
| costumeDetail |Costume's detail|Yes |
| stickerStoreDetail |Sticker's detail|Yes |
| stickerStoreLevel |Sticker's level|Yes |
| stickerStoreImage |Path of the Sticker's image|Yes |
| coin |Price of the sticker by coins|Yes |
| diamond |Price of the sticker by diamonds|Yes |
| isActive |Can interract or not|Yes |

###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```
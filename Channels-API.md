# 9. Channels

## [ ] 9.1 Get data channels list
    GET /api/v1/channel/list/byShop/{id: string}?page=0&limit=10
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| shopId |ID of this shop|No |  |
| pageIndex |Current page of channels|Yes | 0 |
| pageLimit |Maximum page of channels|Yes | 10 |

    POST /api/v1/channel/list/byFloor
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallFloorId |ID of this floor in mall|No |  |
| pageIndex |Currnt floor in mall|Yes | 0 |
| pageLimit |Maximum floor in mall|Yes | 10 |

    POST /api/v1/channel/list/byMall
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallId ||No |  |
| isAuto ||Yes | true |
| isLessChannelMax ||Yes | true |
| pageIndex ||Yes | 0 |
| pageLimit ||Yes | 10 |

    POST /api/v1/channel/list/byPlayer
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| playerId |ID of this mall|No |  |
| isAuto |Auto generate or not|Yes | true |
| isLessChannelMax |True when the current channel is under maximum setting|Yes | true |
| pageIndex |Current channel |Yes | 0 |
| pageLimit |Maximum channel|Yes | 10 |
### Returns:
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
                channelId : int,
                channelName : string,
                channelPassword : string,
                isAuto : bool,
                shopId : int,
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

## [x] 9.2 Create channel
    POST /api/v1/channel/create
### JSON body:
| Field | Description | Optional | Default | Auth
| --- | -------------|---| --- | --- |
| joinNow |Can join or not|No | false | Yes
| mPlayerId |ID of the monster|No | -1 | Yes
| channel | Channel info | No | - | Yes

**Channel Info**
| Field | Description | Optional 
| --- | -------------|---| --- | 
| channelName | Name of the channel| No | 
| channelPassword | Password of the channel| No |
| isAuto | Auto generate or not| Yes |
| shopId | ID of the shop| Yes |
| maxCapacity| Max count of channel | Yes

### Returns:
```json
{
    "data": {
        "id": "5b39c2a10837135993b36657",
        "channelName": "test-channel",
        "channelPassword": "aaaa",
        "isAuto": false,
        "shopId": 0,
        "maxCapacity": 25,
        "createAt": "2018-07-02T06:13:53.233Z",
        "lastModified": "0001-01-01T00:00:00Z"
    },
    "isSuccess": true
}
```

## [ ] 9.3 Join channel
    POST /api/v1/channel/join
### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| channelId |ID of the channel|No |
| playerId |ID of the player|No |
| mPlayerId |monster's ID of the player|No |
### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        isJoin : bool,
        channelId : int,
        playerId : int,
        mPlayerId : int,
    }
    errorCode : int,
    errorMessage : string
}
```

## [ ] 9.4 Monster leave channel
    POST /api/v1/channel/monsterLeave
### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| channelId |ID of the Channel|No |
| mPlayerId |Monster's ID of the player|No |
### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        isMonsterLeave : bool,
        isRemoveChannel : bool,
    }
    errorCode : int,
    errorMessage : string
}
```

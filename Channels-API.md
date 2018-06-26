# 9. Channels

##### 9.1 Getdata channels list
    POST /api/v1/channel/list/byShop
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| shopId |ID of this shop|No |  |
| pageIndex |Current page of channels|Yes | 0 |
| pageLimit |Maximum page of channels|Yes | 10 |

    POST /api/v1/channel/list/byFloor
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallFloorId |ID of this floor in mall|No |  |
| pageIndex |Currnt floor in mall|Yes | 0 |
| pageLimit |Maximum floor in mall|Yes | 10 |

    POST /api/v1/channel/list/byMall
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| mallId ||No |  |
| isAuto ||Yes | true |
| isLessChannelMax ||Yes | true |
| pageIndex ||Yes | 0 |
| pageLimit ||Yes | 10 |

    POST /api/v1/channel/list/byPlayer
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| playerId |ID of this mall|No |  |
| isAuto |Auto generate or not|Yes | true |
| isLessChannelMax |True when the current channel is under maximum setting|Yes | true |
| pageIndex |Current channel |Yes | 0 |
| pageLimit |Maximum channel|Yes | 10 |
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
##### 9.2 Getdata channel
    POST /api/v1/channel/join
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| shopId |ID of the shop|No |  |
| pageIndex |Current channel in shop|Yes | 0 |
| pageLimit |Maximu, channel in shop|Yes | 10 |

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
        shopId : int,
        channelId : int,
        channelName : string,
        channelName : string,
        channels :
        [
            {
                JoinchannelId : int,
                playerId : int,
                mPlayerId : int,
                joinDateTime : int,
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```
##### 9.3 Create channel
    POST /api/v1/channel/create
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---| --- |
| channelName |Name of the channel|No | |
| channelPassword |Password of the channel|No | |
| isAuto |Auto generate or not|Yes | |
| shopId |ID of the shop|Yes | |
| joinNow |Can join or not|No | false |
| playerId |ID of the player|No | -1 |
| mPlayerId |ID of the monster|No | -1 |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        channelId : int,
    }
    errorCode : int,
    errorMessage : string
}
```
##### 9.4 Join channel
    POST /api/v1/channel/join
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| channelId |ID of the channel|No |
| playerId |ID of the player|No |
| mPlayerId |monster's ID of the player|No |
###### Returns:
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
##### 9.5 Monster leave channel
    POST /api/v1/channel/monsterLeave
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| channelId |ID of the Channel|No |
| mPlayerId |Monster's ID of the player|No |
###### Returns:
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

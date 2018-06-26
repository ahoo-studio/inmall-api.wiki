### 5. Monsters

##### 5.1 Getdata New monsters
    POST /api/v1/newMonster/byZone
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| zoneTypeId |ID of the zone's type|No |  |
| id |ID of the monster|No |  |
| limit |Maimum of number of monster|Yes | 5 |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        limit : int,
        monsters :
        [
            {
                mAddonId : int,
                isGoldenMinutes : bool,
                mDefaultId : int,
                mDefaultName : string,
                mDefaultTypeId : int,
                mDefaultJobCategory : [int],
                mDefaultJobLevel : int,
                mDefaultGroupId : int,
                mDefaultGroupLevel : int,
                mDefaultTextDetail : text,
                mDefaultAssetModel : string,
                mDefaultAssetImageSlot : string,
                mDefaultAssetVersion : int
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

##### 5.2 Pick New monsters to bag
    POST /api/v1/newMonster/pick
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mAddonId |Monster's ID|No |
| playerId |Player's ID|No |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        isPick : bool,
        monster :  
        {
            mPlayerId : int,
            mPlayerName : string,
            mPlayerNewDateTime : datetime,
            mPlayerLastDateTime :  datetime,
            mPlayerHabit : int,
            mPlayerStatusHunger : int,
            mPlayerStatusHappiness : int,
            mPlayerStatusTreat : int,
            mDefaultId : int,
            mDefaultName : string,
            mDefaultTypeId : int,
            mDefaultJobCategory : [int],
            mDefaultJobLevel : int,
            mDefaultGroupId : int,
            mDefaultGroupLevel : int,
            mDefaultTextDetail : text,
            mDefaultAssetModel : string,
            mDefaultAssetImageSlot : string,
            mDefaultAssetVersion : int
        }
    }
    errorCode : int,
    errorMessage : string
}
```


##### 5.3 Getdata Monster info
    POST /api/v1/monster/info
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mPlayerId |ID of the monster of this player|No |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        monster :  
        {
            mPlayerId : int,
            mPlayerName : string,
            mPlayerNewDateTime : datetime,
            mPlayerLastDateTime :  datetime,
            mPlayerHabit : int,
            mPlayerStatusHunger : int,
            mPlayerStatusHappiness : int,
            mPlayerStatusTreat : int,
            mDefaultId : int,
            mDefaultName : string,
            mDefaultTypeId : int,
            mDefaultJobCategory : [int],
            mDefaultJobLevel : int,
            mDefaultGroupId : int,
            mDefaultGroupLevel : int,
            mDefaultTextDetail : text,
            mDefaultAssetModel : string,
            mDefaultAssetImageSlot : string,
            mDefaultAssetVersion : int
        }
    }
    errorCode : int,
    errorMessage : string
}
```


##### 5.4 Update data foodAddCode/foodAddSet Monster
    POST /api/v1/monster/updateFoodAdd
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mPlayerId |Monster's ID of this player|No |
| mPlayerFoodAddCode |Add food's Code to monster|Yes |
| mPlayerFoodAddSec |Add time in seconds to this monster|Yes |
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

##### 5.5 Update count view Monster

##### 5.6 Getdata Monsters in bag
    POST /api/v1/monster/list
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| playerId |Player's ID|No | 0 |
| pageIndex |Current page of monster in bag|Yes | 0 |
| pageLimit |Maximum page of the bag|Yes | 10 |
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
        monsters :
        [
            {
                mPlayerId : int,
                mPlayerName : string,
                mPlayerNewDateTime : datetime,
                mPlayerLastDateTime :  datetime,
                mPlayerHabit : int,
                mPlayerStatusHunger : int,
                mPlayerStatusHappiness : int,
                mPlayerStatusTreat : int,
                mDefaultId : int,
                mDefaultName : string,
                mDefaultTypeId : int,
                mDefaultJobCategory : [int],
                mDefaultJobLevel : int,
                mDefaultGroupId : int,
                mDefaultGroupLevel : int,
                mDefaultTextDetail : text,
                mDefaultAssetModel : string,
                mDefaultAssetImageSlot : string,
                mDefaultAssetVersion : int
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

##### 5.7 Getdata default monster info
    POST /api/v1/monsterDefault/info
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultId |Default monster's ID of a player|No |
###### Returns:
```javascript
{
    isSuccess : bool,
    data :
    {
        monster :  
        {
            mDefaultId : int,
            mDefaultName : string,
            mDefaultTypeId : int,
            mDefaultJobCategory : [int],
            mDefaultJobLevel : int,
            mDefaultGroupId : int,
            mDefaultGroupLevel : int,
            mDefaultTextDetail : text,
            mDefaultAssetModel : string,
            mDefaultAssetImageSlot : string,
            mDefaultAssetVersion : int
        }
    }
    errorCode : int,
    errorMessage : string
}
```

##### 5.8 Getdata default monsters list
    POST /api/v1/monsterDefault/list
###### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| pageIndex |Current page of monsters list|Yes | 0 |
| pageLimit |Maximum page of monsters list|Yes | 10 |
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
        monsters :
        [
            {
                mDefaultId : int,
                mDefaultName : string,
                mDefaultTypeId : int,
                mDefaultJobCategory : [int],
                mDefaultJobLevel : int,
                mDefaultGroupId : int,
                mDefaultGroupLevel : int,
                mDefaultTextDetail : text,
                mDefaultAssetModel : string,
                mDefaultAssetImageSlot : string,
                mDefaultAssetVersion : int
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

##### 5.9 Add default monsters  (backend)
    POST /api/v1/monsterDefault/add
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultName |Name of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster|No |
| mDefaultGroupId |Group's ID of this default monster|No |
| mDefaultGroupLevel |Group's level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

##### 5.10 Update default monsters (backend)
    POST /api/v1/monsterDefault/update
###### Query parameters:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultId |ID of this default monster|No |
| mDefaultName |Name of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster	|No |
| mDefaultGroupId |Group’s ID of this default monster|No |
| mDefaultGroupLevel |Group’s level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
###### Returns:
```javascript
{
    isSuccess : bool,
    errorCode : int,
    errorMessage : string
}
```

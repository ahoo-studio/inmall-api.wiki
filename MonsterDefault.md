# 5B MonsterDefault

## [x] 5B-1 Get default monster info
    GET /api/v1/monsterDefault/info/{id: string}
### Url Parameters:
| Field | Description | Optional | Auth
| --- | -------------| --- | --- |
| id | Default monster's ID of a player|No | Yes
### Returns:
```json
{
    "data": {
        "id": "5bacb25caaea3c1afc7c93de",
        "mDefaultNameEng": "mDefaultNameEng",
        "mDefaultNameThai": "mDefaultNameThai",
        "mDefaultNameChi1": "mDefaultNameChi1",
        "mDefaultNameChi2": "mDefaultNameChi2",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0,
            1,
            3
        ],
        "mDefaultJobLevel": 1,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 1,
        "mDefaultTextDetail": "bobo1",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "mDefaultOrder": 10,
        "createAt": "2018-09-27T10:35:08.446Z",
        "lastModified": "0001-01-01T00:00:00Z"
    },
    "isSuccess": true
}
```

## [x] 5B-2 Get default monsters list
    GET /api/v1/monsterDefault?page=0&limit=10&?sort=mDefaultOrder:1
### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| page |Current page of monsters list|Yes | 0 |
| limit |Maximum page of monsters list|Yes | 10 |
### Returns:
```json
{
    "data": {
        "monsters": [
            {
                "id": "5b3db831bdfdd84f1fe97989",
                "mDefaultNameChi1": "mDefaultNameChi1",
                "mDefaultNameChi2": "mDefaultNameChi2",
                "mDefaultNameEng": "mDefaultNameEng",
                "mDefaultNameThai": "mDefaultNameThai",
                "mDefaultTypeId": 1,
                "mDefaultJobCategories": [
                    0
                ],
                "mDefaultJobLevel": 1,
                "mDefaultGroupId": 1,
                "mDefaultGroupLevel": 1,
                "mDefaultTextDetail": "bobo",
                "mDefaultAssetModel": "1",
                "mDefaultAssetImageSlot": "1",
                "mDefaultAssetVersion": 1,
                "mDefaultOrder": 0,
                "createAt": "2018-07-05T06:23:18.654Z",
                "lastModified": "2018-07-05T06:23:18.654Z"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 1,
        "pages": 4,
        "paging": {
            "next": "/api/v1/monsterDefault?page=1&limit=1",
            "previous": ""
        }
    },
    "isSuccess": true
}
```

## [x] 5B-4 Add default monster  (backend)
    POST /api/v1/monsterDefault/add
### JSON body:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultNameEng |Name English of default monster|No |
| mDefaultNameThai |Name Thailand of default monster|No |
| mDefaultNameChi1 |Name Chinese of default monster|No |
| mDefaultNameChi2 |Name Chinese2 of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster|No |
| mDefaultGroupId |Group's ID of this default monster|No |
| mDefaultGroupLevel |Group's level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
| mDefaultOrder | sorting number | Yes |
### Returns:
```json
{
    "data": {
        "id": "5b3dba2c083713ffc0c12788",
        "mDefaultNameChi1": "mDefaultNameChi1",
        "mDefaultNameChi2": "mDefaultNameChi2",
        "mDefaultNameEng": "mDefaultNameEng",
        "mDefaultNameThai": "mDefaultNameThai",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0
        ],
        "mDefaultJobLevel": 1,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 1,
        "mDefaultTextDetail": "bobo",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "createAt": "2018-07-05T06:26:52.578Z",
        "lastModified": "2018-07-05T06:26:52.578Z"
    },
    "isSuccess": true
}
```

## [x] 5B-5 Update default monster (backend)
    POST /api/v1/monsterDefault/{id: string}
### JSON body:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultNameEng |Name English of default monster|No |
| mDefaultNameThai |Name Thailand of default monster|No |
| mDefaultNameChi1 |Name Chinese of default monster|No |
| mDefaultNameChi2 |Name Chinese2 of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster	|No |
| mDefaultGroupId |Group’s ID of this default monster|No |
| mDefaultGroupLevel |Group’s level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
| mDefaultOrder | sorting number | Yes |
### Returns:
```json
{
    "data": {
        "_id": "5bacb25caaea3c1afc7c93de",
        "createAt": "2018-09-27T10:35:08.446Z",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetModel": "1",
        "mDefaultAssetVersion": 1,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 1,
        "mDefaultJobCategories": [
            0,
            1,
            3
        ],
        "mDefaultJobLevel": 1,
        "mDefaultNameChi1": "mDefaultNameChi1",
        "mDefaultNameChi2": "mDefaultNameChi2",
        "mDefaultNameEng": "mDefaultNameEng",
        "mDefaultNameThai": "mDefaultNameThai",
        "mDefaultOrder": 0,
        "mDefaultTextDetail": "bobo1",
        "mDefaultTypeId": 1
    },
    "isSuccess": true
}
```
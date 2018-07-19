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
        "id": "5b332284bdfdd84f1fbd6793",
        "mDefaultName": "mon-1",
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
        "createAt": "2018-06-27T05:41:51.71Z",
        "lastModified": "2018-06-27T08:23:49.71Z"
    },
    "isSuccess": true
}
```

## [x] 5B.2 Update default monster info
    POST /api/v1/monsterDefault/info/{id: string}
### Url Parameters:
| Field | Description | Optional | Auth
| --- | -------------| --- | --- |
| id | Default monster's ID of a player|No | Yes
### JSON body:
| Field | Description | Optional |
| --- | -------------|---|
| mDefaultName |Name of default monster|Yes |
| mDefaultTypeId |ID of default monster|Yes |
| mDefaultJobCategory |Job Category of this default monster|Yes |
| mDefaultJobLevel |Job level of this default monster|Yes |
| mDefaultGroupId |Group's ID of this default monster|Yes |
| mDefaultGroupLevel |Group's level of this default monster|Yes |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|Yes |
| mDefaultAssetVersion |Version of this monster asset|Yes |
### Returns:
```json
{
    "data": {
        "id": "5b3dba2c083713ffc0c12788",
        "mDefaultName": "mon",
        "mDefaultTypeId": 1,
        "mDefaultJobCategories": [
            0
        ],
        "mDefaultJobLevel": 2,
        "mDefaultGroupId": 1,
        "mDefaultGroupLevel": 5,
        "mDefaultTextDetail": "gg",
        "mDefaultAssetModel": "1",
        "mDefaultAssetImageSlot": "1",
        "mDefaultAssetVersion": 1,
        "createAt": "2018-07-05T06:26:52.578Z",
        "lastModified": "2018-07-17T10:47:27.164Z"
    },
    "isSuccess": true
}
```

## [x] 5B-3 Get default monsters list
    GET /api/v1/monsterDefault?page=0&limit=10&?sort=mDefaultGroupLevel:-1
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
                "id": "5b332284bdfdd84f1fbd6793",
                "mDefaultName": "mon-1",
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
                "createAt": "2018-06-27T05:41:51.71Z",
                "lastModified": "2018-06-27T08:23:49.71Z"
            }
        ],
        "pageIndex": 0,
        "pageLimit": 10,
        "pages": 1,
        "paging": {
            "next": "",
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
| mDefaultName |Name of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster|No |
| mDefaultGroupId |Group's ID of this default monster|No |
| mDefaultGroupLevel |Group's level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
### Returns:
```json
{
    "data": {
        "id": "5b3dba2c083713ffc0c12788",
        "mDefaultName": "mon-2",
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
| mDefaultName |Name of default monster|No |
| mDefaultTypeId |ID of default monster|No |
| mDefaultJobCategory |Job Category of this default monster|No |
| mDefaultJobLevel |Job level of this default monster	|No |
| mDefaultGroupId |Group’s ID of this default monster|No |
| mDefaultGroupLevel |Group’s level of this default monster|No |
| mDefaultTextDetail |Detail in text of this default monster|Yes |
| mDefaultAssetImageSlot |Path of the Image slot|No |
| mDefaultAssetVersion |Version of this monster asset|No |
### Returns:
```json
{
    "data": {
        "id": "5b332284bdfdd84f1fbd6793",
        "mDefaultName": "mon-1",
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
        "createAt": "2018-06-27T05:41:51.71Z",
        "lastModified": "2018-06-27T08:23:49.71Z"
    },
    "isSuccess": true
}
```
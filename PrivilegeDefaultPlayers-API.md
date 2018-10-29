# 19.PrivilegeDefaultPlayers  
## [x] 19.1 Add PrivilegeDefaultPlayers  
    POST /api/v1/PrivilegeDefaultPlayers/add
### Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|playerId|PlayerId of Player |yes |
|privilegeDefaultId[]|PrivilegeDefaultId of privilegeDefault |yes |

###### Returns:
```json
{
    "data": {
        "playerId": "5bb773fb68efd87103266964",
        "privilegeDefaultId": [
            "5bd09e5b6a10e0dca48f3726",
            "5bd0bf1efe13593808006167"
        ]
    },
    "isSuccess": true
}
```
## [x] 19.2 GET PrivilegeDefaultPlayers  
    GET /api/v1/PrivilegeDefaultPlayers/{PlayerId:string}
###### Returns:
```json
{
    "data": {
        "pageIndex": 0,
        "pageLimit": 10,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        },
        "privilegeDefaultPlayers": [
            {
                "_id": "5bd696f414b201b38bd99936",
                "created_at": "2018-10-29T05:13:24.976Z",
                "isActived": true,
                "playerId": "5bb773fb68efd87103266964",
                "privilegeDefaultId": "5bd09e5b6a10e0dca48f3726"
            },
            {
                "_id": "5bd696f414b201b38bd99938",
                "created_at": "2018-10-29T05:13:24.977Z",
                "isActived": true,
                "playerId": "5bb773fb68efd87103266964",
                "privilegeDefaultId": "5bd0bf1efe13593808006167"
            }
        ]
    },
    "isSuccess": true
}
```
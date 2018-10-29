# 19.PrivilegeDefaultPlayers  
## [x] 19.1 Add PrivilegeDefaultPlayers  
    POST /api/v1/PrivilegeDefaultPlayers/add
### Json Body:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
|playerId|PlayerId of Player |yes |
|privilegeDefaultId|PrivilegeDefaultId of privilegeDefault |yes |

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
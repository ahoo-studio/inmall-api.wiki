### 3. TeamPlayer

##### 3.1 Get data teamplayer list
    GET /api/v1/teamplayer?page=0,limit=10
###### Query parameters:
| Fields | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| page |current page|Yes | 0 | Yes
| limit |maximum page|Yes | 10 | Yes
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
        players :
        [
            {
                teamPlayerId : string,
                teamPlayerName : string,
                teamPlayerDetail : string,
            }, ...
        ]
    }
    errorCode : int,
    errorMessage : string
}
```

##### 3.3 Add teamplayer (backend)
    POST /api/v1/teamPlayer/add
###### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| teamPlayerName | Name of a team|No | admin
| teamPlayerDetail | Detail of this team|Yes | admin
###### Returns:
```json
{
    "data": [
        {
            "id": "5b3217d8bdfdd84f1fba1d35",
            "teamPlayerName": "redTeam",
            "teamPlayerDetail": "",
            "createAt": "2018-06-26T10:44:02.695Z",
            "lastModified": "2018-06-26T10:44:02.695Z"
        },
        {
            "id": "5b3217debdfdd84f1fba1d49",
            "teamPlayerName": "redTeam",
            "teamPlayerDetail": "",
            "createAt": "2018-06-26T10:44:08.558Z",
            "lastModified": "2018-06-26T10:44:08.558Z"
        }
    ],
    "isSuccess": true
}
```

##### 3.4 Update teamplayer (backend)
    POST /api/v1/teamPlayer/{id: string}
###### Query parameters:
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| teamPlayerName |Name of a team|Yes | admin
| teamPlayerDetail |Detail of this team|Yes | admin
###### Returns:
```json
{
    "data": {
        "id": "5b3217d8bdfdd84f1fba1d35",
        "teamPlayerName": "RedTeam2",
        "teamPlayerDetail": "A+",
        "createAt": "2018-06-26T10:44:02.695Z",
        "lastModified": "2018-06-26T11:09:00.489Z"
    },
    "isSuccess": true
}
```

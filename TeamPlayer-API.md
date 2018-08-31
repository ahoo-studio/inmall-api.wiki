# 3. TeamPlayer

## 3.1 Get data teamPlayer list
    GET /api/v1/teamPlayer?page=0,limit=10
**Query parameters:**
| Fields | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| page |current page|Yes | 0 | Yes
| limit |maximum page|Yes | 10 | Yes
**Returns:**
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
        "teamPlayers": [
            {
                "id": "5b3217ccbdfdd84f1fba1d1b",
                "teamPlayerName": "red",
                "teamPlayerDetail": "",
                "createAt": "2018-06-26T10:43:50.267Z",
                "lastModified": "2018-06-26T10:43:50.267Z"
            },
            {
                "id": "5b3217d8bdfdd84f1fba1d35",
                "teamPlayerName": "RedTeam",
                "teamPlayerDetail": "AA",
                "createAt": "2018-06-26T10:44:02.695Z",
                "lastModified": "2018-06-26T11:42:54.4Z"
            },
            {
                "id": "5b321e72bdfdd84f1fba5db1",
                "teamPlayerName": "BlueTeam",
                "teamPlayerDetail": "",
                "createAt": "2018-06-26T11:12:12.585Z",
                "lastModified": "2018-06-26T11:12:12.585Z"
            }
        ]
    },
    "isSuccess": true
}
```

## 3.3 Add teamPlayer (backend)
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
            "teamPlayerNameEng": "teamPlayerNameEng",
            "teamPlayerNameThai": "teamPlayerNameThai",
            "teamPlayerNameChi1": "teamPlayerNameChi1",
            "teamPlayerNameChi2": "teamPlayerNameChi2",
            "teamPlayerDetailEng": "teamPlayerDetailEng",
            "teamPlayerDetailThai": "teamPlayerDetailThai",
            "teamPlayerDetailChi1": "teamPlayerDetailChi1",
            "teamPlayerDetailChi2": "teamPlayerDetailChi2",
            "createAt": "2018-06-26T10:44:02.695Z",
            "lastModified": "2018-06-26T10:44:02.695Z"
        },
        {
            "id": "5b3217debdfdd84f1fba1d49",
            "teamPlayerNameEng": "teamPlayerNameEng",
            "teamPlayerNameThai": "teamPlayerNameThai",
            "teamPlayerNameChi1": "teamPlayerNameChi1",
            "teamPlayerNameChi2": "teamPlayerNameChi2",
            "teamPlayerDetailEng": "teamPlayerDetailEng",
            "teamPlayerDetailThai": "teamPlayerDetailThai",
            "teamPlayerDetailChi1": "teamPlayerDetailChi1",
            "teamPlayerDetailChi2": "teamPlayerDetailChi2",
            
            "createAt": "2018-06-26T10:44:08.558Z",
            "lastModified": "2018-06-26T10:44:08.558Z"
        }
    ],
    "isSuccess": true
}
```

## 3.4 Update teamPlayer (backend)
    POST /api/v1/teamPlayer/{id: string}
**Query parameters:**
| Field | Description | Optional | Auth
| --- | -------------|---|---|
| teamPlayerName |Name of a team|Yes | admin
| teamPlayerDetail |Detail of this team|Yes | admin
**Returns:**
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

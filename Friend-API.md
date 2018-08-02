## [x] 11.1 Add Friend
    POST /api/v1/friend/add
## Forms body:
| Field | Description | Optional |
| --- | -------------|---|
| playerId|playerId of a player |Yes |
| friendId|playerId of a player this friend |Yes |
### Returns:
```javascript
{
    "data": {
            "id":"5b3dd9c012455826051945ce",
            "playerId": "5b34bc381a58da6a606c9c8e",
            "friendId": "5b3dd9c012455826051945ce",
            "friendActiveStatus": false,
            "createAt": "2018-08-02T04:45:48.533Z",
            "lastModified": "2018-07-13T07:37:40.306Z"
        }
    },
    "isSuccess": true
}
```
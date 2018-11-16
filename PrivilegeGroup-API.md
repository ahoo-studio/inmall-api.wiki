# 18.PrivilegeGroup  
## [x] 18.1 Get PrivilegeGroup  
    GET /api/v1/PrivilegeGroups
###  Query parameters:
| Field | Description | Optional |Default
|----- | ----------- | --- |----
| page |Current index of page|Yes | 
| limit |Maximum of page|Yes | 10 |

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
        "privilegeGroups": [
            {
                "_id": "5bd09e296a10e0dca48f3689",
                "created_at": "2018-10-23T08:56:39Z",
                "filenameLogo1": "GS1_LG_012.png",
                "filenameLogo2": "GS2_LG_012.png",
                "isActive": true,
                "order": 0,
                "privilegeDefaults": [
                    {
                        "_id": "5bd09e5b6a10e0dca48f3726",
                        "created_at": "2018-10-23T08:56:39Z",
                        "filenameLogo1": "GS1_LG_012.png",
                        "filenameLogo2": "GS2_LG_012.png",
                        "isActive": true,
                        "order": 0,
                        "privilegeDefaultDetails": {
                            "chi1": "THE WISDOM Credit Card",
                            "chi2": "THE WISDOM Credit Card",
                            "eng": "THE WISDOM Credit Card",
                            "thai": "บัตรเดอะวิสดอมกสิกรไทย [วิซ่า อินฟินิท]"
                        },
                        "privilegeDefaultNames": {
                            "chi1": "THE WISDOM Credit Card",
                            "chi2": "THE WISDOM Credit Card",
                            "eng": "THE WISDOM Credit Card",
                            "thai": "บัตรเดอะวิสดอมกสิกรไทย [วิซ่า อินฟินิท]"
                        },
                        "privilegeGroupId": "5bd09e296a10e0dca48f3689",
                        "updated_at": "2018-10-23T08:56:39Z"
                    }
                ],
                "privilegeGroupDetails": {
                    "chi1": "kasikorn thai",
                    "chi2": "kasikorn thai",
                    "eng": "kasikorn thai",
                    "thai": "กสิกรไทย"
                },
                "privilegeGroupNames": {
                    "chi1": "kasikorn thai",
                    "chi2": "kasikorn thai",
                    "eng": "kasikorn thai",
                    "thai": "กสิกรไทย"
                },
                "updated_at": "2018-10-23T08:56:39Z"
            }
        ]
    },
    "isSuccess": true
}
```
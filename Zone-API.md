# 6. Zone type

## [x] 6.1 Get data Zone type list
    POST /api/v1/zonetype?page=0&limit=10
> **Note**  
0 World,
1 InMall,
2 InMall Floor,
3 InMall Shop

#### Query parameters:
| Field | Description | Optional | Default |
| --- | -------------|---|---|
| page |Current page of zone type list|Yes | 0 |
| limit |Maximum page of zone type list|Yes | 10 |
#### Returns:
```json
{
    "data": {
        "newsTypes": [
            {
                "_id": "5b8dd237aaea3c3fa4560211",
                "created_at": "2018-09-04T00:30:47.736Z",
                "updated_at": "2018-09-04T00:30:47.736Z",
                "newsTypeDetail": {
                    "chi1": "newsTypeDetailChi1",
                    "chi2": "newsTypeDetailChi2",
                    "eng": "newsTypeDetailEng",
                    "thai": "newsTypeDetailThai"
                },
                "newsTypeName": {
                    "chi1": "newsTypeName",
                    "chi12": "newsTypeName",
                    "eng": "newsTypeName",
                    "thai": "newsTypeName"
                },
                "order": 1,
                "updated_at": "2018-09-05T03:27:59.528Z"
            },
            {
                "_id": "5bc04bdd5ae5873eb0007649",
                "created_at": "2018-10-12T07:23:09Z",
                "updated_at": "2018-09-04T00:30:47.736Z",
                "newsTypeDetail": {
                    "chi1": "chi1",
                    "chi2": "chi2",
                    "eng": "eng",
                    "thai": "tha"
                },
                "newsTypeName": {
                    "chi1": "chi1",
                    "chi2": "chi2",
                    "eng": "eng",
                    "thai": "thai"
                },
                "order": 1000,
                "updated_at": "2018-10-12T07:23:09Z"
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

# 13. NewsType

## [x] 13.1 Get NewsType
    GET /api/v1/newsType?page=0&limit=0
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
| page |Current index of page|Yes | 0 | Yes
| limit |Maximum of page|Yes | 10 | Yes
###### Returns:
```
{
    "data": {
        "news": [
            {
                "_id": "5b8dd237aaea3c3fa4560211",
                "createAt": "2018-09-04T00:30:47.736Z",
                "lastModified": "2018-09-04T01:18:09.665Z",
                "newsTypeDetailChi1": "newsTypeDetailChi1",
                "newsTypeDetailChi2": "newsTypeDetailChi2",
                "newsTypeDetailEng": "newsTypeDetailEng",
                "newsTypeDetailThai": "newsTypeDetailThai",
                "newsTypeNameChi1": "newsTypeNameChi1",
                "newsTypeNameChi2": "newsTypeNameChi2",
                "newsTypeNameEng": "Eng",
                "newsTypeNameThai": "Thai"
            },
            {
                "_id": "5b8dd92caaea3c31d06c2a1a",
                "createAt": "2018-09-04T01:00:28.667Z",
                "newsTypeDetailChi1": "newsTypeDetailChi1",
                "newsTypeDetailChi2": "newsTypeDetailChi2",
                "newsTypeDetailEng": "newsTypeDetailEng",
                "newsTypeDetailThai": "newsTypeDetailThai",
                "newsTypeNameChi1": "newsTypeNameChi1",
                "newsTypeNameChi2": "newsTypeNameChi2",
                "newsTypeNameEng": "newsTypeNameEng",
                "newsTypeNameThai": "newsTypeNameThai"
            },
            {
                "_id": "5b8e1ca0bd811f0001ffee5f",
                "createAt": "2018-09-04T05:48:16.419Z",
                "lastModified": "2018-09-04T05:47:57.55Z",
                "newsTypeDetailChi1": "newsTypeDetailChi1",
                "newsTypeDetailChi2": "newsTypeDetailChi2",
                "newsTypeDetailEng": "newsTypeDetailEng",
                "newsTypeDetailThai": "newsTypeDetailThai",
                "newsTypeNameChi1": "newsTypeNameChi1",
                "newsTypeNameChi2": "newsTypeNameChi2",
                "newsTypeNameEng": "newsTypeNameEng",
                "newsTypeNameThai": "ชนิดข่าวไทย"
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

## [x] 13.2 Add NewsType
    POST /api/v1/newsType
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|newsTypeNameEng|Name of NewsType EngLish |No||yes
|newsTypeNameThai|Name of NewsType Thai|No||yes
|newsTypeNameChi1|Name of NewsType Chinese |No||yes
|newsTypeNameChi2|Name of NewsType ChiChinese 2|No||yes
|newsTypeDetailEng|Detail of NewsType Eng|No||yes
###### Returns:
```
{
    "data": {
        "_id": "5b8e88ed784d600001faf924",
        "createAt": "2018-09-04T13:30:21.041Z",
        "newsTypeDetailChi1": "newsTypeDetailChi1",
        "newsTypeDetailChi2": "newsTypeDetailChi2",
        "newsTypeDetailEng": "newsTypeDetailEng",
        "newsTypeDetailThai": "newsTypeDetailThai",
        "newsTypeNameChi1": "newsTypeNameChi1",
        "newsTypeNameChi2": "newsTypeNameChi2",
        "newsTypeNameEng": "Eng",
        "newsTypeNameThai": "Thai"
    },
    "isSuccess": true
}
```

## [x] 13.3 Update NewsType
   POST /api/v1/newsType/{id:srting}
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|newsTypeNameEng|Name of NewsType EngLish |No||yes
|newsTypeNameThai|Name of NewsType Thai|No||yes
|newsTypeNameChi1|Name of NewsType Chinese |No||yes
|newsTypeNameChi2|Name of NewsType ChiChinese 2|No||yes
|newsTypeDetailEng|Detail of NewsType Eng|No||yes
###### Returns:
```
{
    "data": {
        "_id": "5b8e88ed784d600001faf924",
        "createAt": "2018-09-04T13:30:21.041Z",
        "newsTypeDetailChi1": "newsTypeDetailChi1",
        "newsTypeDetailChi2": "newsTypeDetailChi2",
        "newsTypeDetailEng": "newsTypeDetailEng",
        "newsTypeDetailThai": "newsTypeDetailThai",
        "newsTypeNameChi1": "newsTypeNameChi1",
        "newsTypeNameChi2": "newsTypeNameChi2",
        "newsTypeNameEng": "Eng",
        "newsTypeNameThai": "Thai"
    },
    "isSuccess": true
}
```
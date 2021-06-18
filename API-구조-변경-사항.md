### 이슈 상세 페이지
```json
{
    "id": 2,
    "title": "이슈",
    "status": true,
    "createdDateTime": "2021-06-18T14:32:10.659222",
    "comments": [
        {
            "id": 2,
            "userName": "eNoLJ",
            "comment": "이슈 내용",
            "createdDateTime": "2021-06-18T14:32:10.661874",
            "owner": true,
            "author": false
        }
    ],
    "assignees": [
        {
            "id": 1,
            "image": "https://avatars.githubusercontent.com/u/63284310?v=4",
            "userName": "eNoLJ",
            "assigned": true
        },
        {
            "id": 3,
            "image": "https://avatars.githubusercontent.com/u/68000537?v=4",
            "userName": "zane",
            "assigned": true
        }
    ],
    "labels": [
        {
            "id": 1,
            "name": "bug",
            "color": {
                "backgroundColorCode": "#F47378",
                "textColorCode": "#000000"
            },
            "description": "bug fix",
            "checked": true
        },
        {
            "id": 2,
            "name": "feature",
            "color": {
                "backgroundColorCode": "#6BD089",
                "textColorCode": "#000000"
            },
            "description": "new feature",
            "checked": true
        },
        {
            "id": 3,
            "name": "documentation",
            "color": {
                "backgroundColorCode": "#C785C8",
                "textColorCode": "#000000"
            },
            "description": "new documentation",
            "checked": true
        }
    ],
    "milestones": [
        {
            "id": 2,
            "title": "M2",
            "description": "M2 마일스톤에 대한 설명",
            "createdDateTime": "2021-06-18T05:31:36",
            "dueDate": "2021-06-21",
            "openedIssueCount": 0,
            "closedIssueCount": 0,
            "checked": true
        }
    ]
}
```



### 이슈 내 마일스톤 가져오기
```json
{
    "milestone": [
       {
            "id": 1,
            "title": "M1",
            "description": "M1 마일스톤에 대한 설명",
            "createdDateTime": "2021-06-18T05:31:36",
            "dueDate": "2021-06-21",
            "openedIssueCount": 1,
            "closedIssueCount": 0,
            "checked": true
        },
        {
            "id": 2,
            "title": "M2",
            "description": "M2 마일스톤에 대한 설명",
            "createdDateTime": "2021-06-18T05:31:36",
            "dueDate": "2021-06-21",
            "openedIssueCount": 1,
            "closedIssueCount": 0,
            "checked": false
        }
    ]
}
```

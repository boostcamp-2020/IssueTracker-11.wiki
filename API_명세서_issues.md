## 4.1.1 GET
**❯❯❯ 설명**
- 전체 이슈 목록을 가져옵니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /issues |

**❯❯❯ Response**
```json
{
    "data": 
        [
            {
                "issue_id": 1,
                "title": "title_name",
                "contents": null,
                "status": 1,
                "author": {
                             "user_id": 10,
                             "nickname": "messi"
                          },
                "assignees": [ 
                                {
                                   "user_id": 2,
                                   "nickname":"kakasoo"
                                },
                                {
                                   "user_id": 4,
                                   "nickname":"jay"
                                },
                             ],
                "labels": [ 
                             {
                                "label_id": 2,
                                "name":"something",
                                "color":"#65D65A"
                             },
                             {
                                "label_id": 3,
                                "name":"anything",
                                "color":"#ffffff"
                             },
                          ],
                "milestone": {
                                "milestone_id": 16,
                                "title": "blah blah",
                                "status": 1
                             },
                "created_at": "2020-10-30T11:27:25.000Z",
                "updated_at": null,
                "deleted_at": null,
            },
        ],
    "open_number": 14,
    "closed_number": 1     
}
```
<br><br>

## 4.1.2 GET
**❯❯❯ 설명**
- id에 해당하는 이슈의 정보를 가져옵니다

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /issues/:id |

**❯❯❯ Response**
```json
{
    "issue_id": 1,
    "title": "title_name",
    "contents": null,
    "status": 1,
    "author": {
                    "user_id": 10,
                    "nickname": "messi"
              },
    "assignees": [ 
                    {
                        "user_id": 2,
                        "nickname":"kakasoo"
                    },
                    {
                        "user_id": 4,
                        "nickname":"jay"
                    },
                 ],
    "labels": [ 
                {
                    "label_id": 2,
                    "name":"something",
                    "color":"#65D65A"
                },
                {
                    "label_id": 3,
                    "name":"anything",
                    "color":"#ffffff"
                },
               ],
    "milestone": {
                    "milestone_id": 16,
                    "title": "blah blah",
                    "status": 1
                 },
    "comments": [ 
                  {
                      "comment_id": 17,
                      "contents": "blah blah",
                      "issue_id": 1,
                      "created_at": "blah blah",
                      "updated_at": "blah blah",
                      "deleted_at": "blah blah",
                      "author": 1
                   },
                  {
                      "comment_id": 18,
                      "contents": "blah blah",
                      "issue_id": 1,
                      "created_at": "blah blah",
                      "updated_at": "blah blah",
                      "deleted_at": "blah blah",
                      "author": 1
                   },
                ],
    "created_at": "2020-10-30T11:27:25.000Z",
    "updated_at": null,
    "deleted_at": null,
}
```

<br><br>

## 4.1.3 GET
**❯❯❯ 설명**
- id에 해당하는 이슈에 포함된 comment 리스트를 가져옵니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /issues/:id/comments |

**❯❯❯ Response**
```json
{
    "status": "OK",
    "data": 
            [ 
              {
                "comment_id": 17,
                "contents": "blah blah",
                "issue_id": 1,
                "created_at": "blah blah",
                "updated_at": "blah blah",
                "deleted_at": "blah blah",
                "author": 1
              },
              {
                "comment_id": 15,
                "contents": "blah blah",
                "issue_id": 1,
                "created_at": "blah blah",
                "updated_at": "blah blah",
                "deleted_at": "blah blah",
                "author": 1
              },
            ]
}
```

<br><br>

## 4.2.1 POST
**❯❯❯ 설명**
- 새로운 이슈를 생성합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /issues |

**❯❯❯ Request**
```json    
{
    "title": "title_name",
    "contents": "contents",
    "author": "${user_id}",
    "milestone_id": 1,
    "assignees": null,
    "labels": null,
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 4.2.2 POST
**❯❯❯ 설명**
- 체크박스로 선택된 모든 이슈들에 id에 해당하는 label을 일괄 추가하기 위함.
- Request Body에 담긴 모든 이슈들에 id에 해당하는 label을 추가합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /issues/labels/:id |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
<br><br>

## 4.2.3 POST
**❯❯❯ 설명**
- 체크박스로 선택된 모든 이슈들에 id에 해당하는 assignee를 일괄 추가하기 위함.
- Request Body에 담긴 모든 이슈들에 id에 해당하는 assignee를 추가합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /issues/assignees/:id |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
<br><br>

## 4.2.4 POST
**❯❯❯ 설명**
- 체크박스로 선택된 모든 이슈들에 id에 해당하는 마일스톤을 일괄 추가하기 위함.
- Request Body에 담긴 모든 이슈들에 id에 해당하는 마일스톤을 추가합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /issues/milestones/:id |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
<br><br>

## 4.3. PUT
**❯❯❯ 설명**
- id에 해당하는 이슈의 정보를 수정합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PUT  | /issues/:id |

**❯❯❯ Request & Response**
- POST 요청과 동일하게 동작합니다.

<br><br>

## 4.4.1. PATCH
**❯❯❯ 설명**
- `Soft Delete`: id에 해당하는 이슈를 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PATCH  | /issues/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 4.4.2 PATCH
**❯❯❯ 설명**
- `Mark as`: 체크박스로 선택된 모든 이슈들의 개/폐여부를 일괄 변경하기 위함.
  - 체크박스가 아닌 개별 이슈 수정 페이지에서의 Open/Close 요청 시에도, 반드시 Request Body에 한 개의 issue_id를 담아서 요청해야 함.
- Request Body에 담긴 모든 이슈들의 개/폐여부를 변경.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PATCH  | /issues/status |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 4.5.1. DELETE
**❯❯❯ 설명**
- `Hard Delete`: id에 해당하는 이슈를 **실제 DB에서** 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  DELETE  | /issues/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 4.5.2. DELETE
**❯❯❯ 설명**
- Request Body로 전달받은 이슈에서 id에 해당하는 레이블을 삭제합니다.
- `issue_has_labels` 테이블을 활용하기 때문에, 이와 관련한 `Soft Delete` 기능은 불필요.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  DELETE  | /issues/labels/:id |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 4.5.3. DELETE
**❯❯❯ 설명**
- Request Body로 전달받은 이슈에서 id에 해당하는 assignee를 삭제합니다.
- `issue_has_assignees` 테이블을 활용하기 때문에, 이와 관련한 `Soft Delete` 기능은 불필요.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  DELETE  | /issues/assignees/:id |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 4.5.4. DELETE
**❯❯❯ 설명**
- Request Body로 전달받은 이슈에서 milestone을 삭제합니다.
- 이슈당 최대 한 개의 milestone만을 가질 수 있기 때문에, milestone의 id는 불필요. 

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  DELETE  | /issues/milestones |

**❯❯❯ Request**
```json    
{
    "ids": 
        [ 
            "${issue_id}", 
            "${issue_id}", 
            "${issue_id}", 
        ]
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
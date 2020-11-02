## 5.1. GET
**❯❯❯ 설명**
- id에 해당하는 issue의 모든 댓글 리스트를 가져옵니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /issues/:id/comments |

**❯❯❯ Response**
```json
{
    "data": 
        [
            {
                "comment_id": 1,
                "contents": "안보이는데요?",
                "created_at": "2020-10-29T09:58:44.000Z",
                "updated_at": null,
                "deleted_at": null,
            },
        ]
}
```
<br><br>

## 5.2. POST
**❯❯❯ 설명**
- id에 해당하는 이슈에 새로운 댓글을 생성하여 추가합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /issues/:id/comments |

**❯❯❯ Request**
```json
{
        "contents":"2줄까지 보입니다.",
        "author": "${user_id}",
        "issue_id": "${id}"
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>


## 5.3. PUT
**❯❯❯ 설명**
- id에 해당하는 댓글의 정보를 수정합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PUT  | /comments/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>


## 5.4. PATCH
**❯❯❯ 설명**
- `Soft Delete`: id에 해당하는 댓글을 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PATCH | /comments/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>


## 5.5. DELETE
**❯❯❯ 설명**
- `Hard Delete`: id에 해당하는 댓글을 **실제 DB에서** 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
| DELETE | /comments/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
# API 명세서

## 0. Caution
* `Soft-Delete` 기능 구현을 위해, `PATCH` 메소드를 사용
* Status 

| status Code | status    | description|
|:-----------:| ----------|------------|
|      200    |     OK    |    성공     |
|201|Created|성공적으로 데이터 생성했을 경우|
|204|No Content|요청은 성공적으로 수행 후 클라이언트에 특별히 보낼 데이터가 없는 경우|
|400|Bad Request|요청 실패|
|401|Unauthorized|리소스를 얻기 전에 인증 필요|
|404|Not Found|페이지가 없는 경우|
|422|Unprocessable Entity|확장 상태코드....|
|500|Internal Server Error|서버 에러...☠️|
<br><br>
---


## 1. User
---
## 2. Milestone
### 2.1.1 GET

| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  GET  | /milestones | 마일스톤 리스트를 가져옵니다|

**Response**
```json
{
    "status": "status message",
    "data": 
        [
            {
                "milestone_id":1,
                "title":"First Release",
                "due_date":"2020-10-29T09:58:44.000Z",
                "description":"첫번째 릴리즈 입니다.",
                "created_at":"2020-10-29T09:58:44.000Z",
                "updated_at":null,
                "deleted_at":null,
                "status":1,
                "open_number": 10,
                "closed_number": 9
            },
            ...
        ]
}
```

### 2.1.2 GET (특정 마일스톤)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  GET  | /milestones/:id/issues | id에 해당하는 마일스톤의 이슈목록을 불러옵니다|

**Response**
```json
{
    "status": "status message",
    "data": 
        [
            {issue1},
            {issue2},
            ...
        ]
}
```
### 2.2 POST

| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  POST  | /milestones | 마일스톤을 생성합니다|

**Request**
```json    
{
    "title":"post test",
    "due_date":"2020-10-30",
    "description":"post test"
}

```
**Response**
```json    
{
    "status": "status message"
}
```

### 2.3 PUT
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PUT  | /milestones/:id | 마일스톤 정보를 수정합니다|

**Response/Request**
- POST 요청과 동일하게 동작합니다.

### 2.4.1 PATCH
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PATCH  | /milestones/:id | 마일스톤에 대해 soft delete를 수행합니다|


**Response**
```json    
{
    "status": "status message"
}
```

### 2.4.2 PATCH
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PATCH  | /milestones/:id/status | 마일스톤의 open/close 상태를 바꿉니다.|

**Response**
```json    
{
    "status": "status message"
}
```

### 2.5 DELETE
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  DELETE  | /milestones/:id | 마일스톤을 삭제합니다|

**Response**
```json  
{
    "status": "status message"
}
```

---
## 3. Label
### 3-1. GET
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  GET  | /labels | 레이블 리스트를 가져옵니다|

**Response**
```json
{
    "status": "status message",
    "data": 
        [
            {
                "label_id":1,
                "name":"Label Name",
                "description":"첫번째 레이블 입니다.",
                "color":"#000000",
                "created_at":"2020-10-29T09:58:44.000Z",
                "updated_at":null,
                "deleted_at":null,
            },
            ...
        ]
}
```

### 3-2-1. POST
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  POST  | /labels | 레이블을 생성합니다|

**Request**
```json    
{
    "name": "backend",
    "description": "backend관련",
    "color": "#ffffff",
}
```

**Response**
```json    
{
    "status": "status message"
}
```
### 3-3. PUT
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PUT  | /labels/:id | 레이블 정보를 수정합니다|

**Request/Response**
- POST 요청과 동일하게 동작합니다.


### 3-4. PATCH
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PATCH  | /labels/:id | 레이블에 대해 soft delete를 수행합니다|

**Response**
```json    
{
    "status": "status message"
}
```

### 3-5. DELETE
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  DELETE  | /labels/:id | 레이블을 삭제합니다|

**Response**
```json    
{
    "status": "status message"
}
```

---
## 4. Issue
### 4-1-1. GET (전체 이슈)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  GET  | /issues | 이슈 리스트를 가져옵니다|

**Response**
```json
[
    {
        "issue_id":1,
        "title":"title_name",
        "contents":null,
        "status":1,
        "author":{user},
        "assignees":[ {user}, {user}, ...],
        "labels":[ {label}, {label}, ...],
        "milestone":{milestone},
        "created_at":"2020-10-30T11:27:25.000Z",
        "updated_at":null,
        "deleted_at":null,
    }
]
```

### 4-1-2. GET (특정 이슈)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  GET  | /issues/:id | id에 해당하는 이슈를 가져옵니다 |
**Response**
```json
{
    "comments": [
        {comment}, 
        {comment}, 
        ...
    ]
}
```

### 4-2. POST
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  POST  | /issues | 이슈을 생성합니다|

**Request**
```json    
{
    "title": "title_name",
    "contents":"contents",
    "author":{user_id},
    "milestone_id": 1,
    "assignees": null,
    "labels": null,
}
```

**Response**
```json    
{
    "status": "status message"
}
```

### 4-2-1. POST (issue에 label 등록)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  POST  | /issues/labels/:id | 특정 이슈에 레이블을 등록합니다|

**Request**
```json    
{
    "id": [issue_id, issue_id, ...]
}
```
**Response**
```json    
{
    "status": "status message"
}
```


### 4-2-2 POST (issue에 assignee 등록)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  POST  | /issues/assignees/:id | 특정 이슈에 담당자를 등록합니다|

**Request**
```json    
{
    "id": [issue_id, issue_id, ...]
}
```

**Response**
```json    
{
    "status": "status message"
}
```


### 4-3. PUT
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PUT  | /issues/:id | 이슈 정보를 수정합니다|

**Request/Response**
- POST 요청과 동일하게 동작합니다.

### 4-4-1. PATCH (Soft Delete)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PATCH  | /issues | 이슈들에 대해 soft delete를 수행합니다

**Request**
```json    
{
    "issues": [ {issue}, {issue}, ... ]
}
```

**Response**
```json    
{
    "status": {status message}
}
```

### 4-4-2. PATCH (Status Updated : Open-Close)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PATCH  | /issues/status | 이슈(들)의 상태를 변경합니다. |
**Request**
```json    
{
    "id": [issue_id, issue_id, ...]
}
```

**Response**
```json    
{
    "status": {status message}
}
```

### 4-5 DELETE (이슈 삭제)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  DELETE  | /issues | 이슈(들)를 삭제합니다|

**Response**
```json    
{
    "id": [issue_id, issue_id, ...]
}
```

**Response**
```json    
{
    "status": {status message}
}
```

### 4-5-1. DELETE (이슈에 등록된 label 삭제)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  DELETE  | /issues/labels/:id | 특정 이슈에 등록된 레이블을 제외합니다|

**Request**
```json    
{
    "id": [issue_id, issue_id, ...]
}
```

**Response**
```json    
{
    "status": {status message}
}
```

### 4-5-2. DELETE (이슈에 등록된 assignee 삭제)
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  DELETE  | /issues/assignees/:id | 특정 이슈에 등록된 담당자를 제외합니다|

**Request**
```json    
{
    "id": [issue_id, issue_id, ...]
}
```

**Response**
```json    
{
    "status": {status message}
}
```


---
## 5. Comment
### 4-1. GET
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  GET  | /issues/:id/comments | id에 해당하는 댓글 리스트를 가져옵니다|

**Response**
```json
{
    "status": "status message",
    "data": 
        [
            {
                "comment_id":1,
                "contents":"안보이는데요?",
                "created_at":"2020-10-29T09:58:44.000Z",
                "updated_at":null,
                "deleted_at":null,
            },
            ...
        ]
}
```
### 4-2. POST
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  POST  | /issues/:id/comments | 해당 이슈에 댓글을 추가합니다|

**Request**
```json
{
        "contents":"2줄까지 보입니다.",
        "author": {user_id},
        "issue_id": {id}
}
```

**Response**
```json    
{
    "status": {status message}
}
```
### 4-3. PUT
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PUT  | /comments/:id | 댓글 정보를 수정합니다|


### 4-4-1. PATCH
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
|  PATCH | /comments/:id | 댓글에 대해 soft delete를 수행합니다|
### 4-4-2. DELETE
| Method | URL         | description                   |
|:------:| ----------- |:--------------------------- |
| DELETE | /comments/:id | 댓글을 삭제합니다|




dr
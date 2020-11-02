# /milestones
<br>

## 2.1.1. GET
**❯❯❯ 설명**
- 모든 마일스톤 목록을 가져옵니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /milestones |

**❯❯❯ Response**
```json
{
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
        ]
}
```
<br><br>

## 2.1.2. GET
**❯❯❯ 설명**
- id에 해당하는 마일스톤에 포함된 이슈목록을 가져옵니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /milestones/:id/issues |

**❯❯❯ Response**
```json
{
    "data": 
        [
            "${issue}",
            "${issue}",
            "${issue}",
        ]
}
```
<br><br>

## 2-2. POST
**❯❯❯ 설명**
- 새로운 마일스톤을 생성합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /milestones |

**❯❯❯ Request**
```json    
{
    "title":"post test",
    "due_date":"2020-10-30",
    "description":"post test"
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
<br><br>

## 2-3. PUT
**❯❯❯ 설명**
- id에 해당하는 마일스톤 정보를 수정합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PUT  | /milestones/:id |

**❯❯❯ Request & Response**
- POST 요청과 동일하게 동작합니다.
<br><br>

## 2.4.1. PATCH
**❯❯❯ 설명**
- `Soft Delete`: id에 해당하는 마일스톤을 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PATCH  | /milestones/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
<br><br>


## 2.4.2. PATCH
**❯❯❯ 설명**
- id에 해당하는 마일스톤의 개/폐여부를 변경합니다.
- `Open` ➞ `Closed`
- `Closed` ➞ `Open`

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PATCH  | /milestones/:id/status |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
<br><br>

## 2-5. DELETE
**❯❯❯ 설명**
- `Hard Delete`: id에 해당하는 마일스톤을 **실제 DB에서** 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  DELETE  | /milestones/:id |

**❯❯❯ Response**
```json  
{
    "status": "status message"
}
```
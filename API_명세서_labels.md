# /labels
<br>

## 3-1. GET
**❯❯❯ 설명**
- 모든 레이블이 담긴 리스트를 가져옵니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  GET  | /labels |

**❯❯❯ Request**
```json    
{
    "name": "backend",
    "description": "backend관련",
    "color": "#ffffff",
}
```

**❯❯❯ Response**
```json
{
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

<br><br>

## 3-2. POST
**❯❯❯ 설명**
- 새로운 레이블을 생성합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  POST  | /labels |

**❯❯❯ Request**
```json    
{
    "name": "backend",
    "description": "backend관련",
    "color": "#ffffff",
}
```

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 3-3. PUT
**❯❯❯ 설명**
- id에 해당하는 레이블의 정보를 수정합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PUT  | /labels/:id |

**❯❯❯ Request & Response**
- POST 요청과 동일하게 동작합니다.

<br><br>

## 3-4. PATCH
**❯❯❯ 설명**
- `Soft Delete`: id에 해당하는 레이블을 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  PATCH  | /labels/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```

<br><br>

## 3-5. DELETE
**❯❯❯ 설명**
- `Hard Delete`: id에 해당하는 레이블을 **실제 DB에서** 삭제합니다.

**❯❯❯ Form**
| Method | URL         |
|:------:| ----------- |
|  DELETE  | /labels/:id |

**❯❯❯ Response**
```json    
{
    "status": "status message"
}
```
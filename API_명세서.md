# API 명세서
<br>

## 분류 및 요약
### [/users](./API_명세서_users)
| Method | URL    | Description|
|:-----------:| ----------|------------|
| GET | /users/:id | id에 해당하는 유저 정보를 가져옵니다. |
| POST | /users | 새로운 유저를 생성합니다. |
| PUT | /users/:id | id에 해당하는 유저 정보를 변경합니다. |
| PATCH | /users/:id | `Soft Delete`: id에 해당하는 유저 정보를 삭제합니다.  |
| DELETE | /users/:id | `Hard Delete`: id에 해당하는 유저 정보를 실제 DB에서 삭제합니다. |

### [/milestones](./API_명세서_milestones)
| Method | URL    | Description|
|:-----------:| ----------|------------|
| GET | /milestones | 모든 마일스톤 목록을 가져옵니다. |
| GET | /milestones/:id/issues | id에 해당하는 마일스톤에 포함된 이슈목록을 가져옵니다. |
| POST | /milestones | 새로운 마일스톤을 생성합니다. |
| PUT | /milestones/:id | id에 해당하는 마일스톤 정보를 수정합니다. |
| PATCH | /milestones/:id | `Soft Delete`: id에 해당하는 마일스톤을 삭제합니다. |
| PATCH | /milestones/:id/status | id에 해당하는 마일스톤의 개/폐여부를 변경합니다. |
| DELETE | /milestones/:id | `Hard Delete`: id에 해당하는 마일스톤을 실제 DB에서 삭제합니다. |

### [/labels](./API_명세서_labels)
| Method | URL    | Description|
|:-----------:| ----------|------------|
| GET | /labels | 모든 레이블이 담긴 리스트를 가져옵니다. |
| POST | /labels | 새로운 레이블을 생성합니다. |
| PUT | /labels/:id | id에 해당하는 레이블의 정보를 수정합니다. |
| PATCH | /labels/:id | `Soft Delete`: id에 해당하는 레이블을 삭제합니다. |
| DELETE | /labels/:id | `Hard Delete`: id에 해당하는 레이블을 실제 DB에서 삭제합니다. |

### [/issues](./API_명세서_issues)
| Method | URL    | Description|
|:-----------:| ----------|------------|
| GET | /issues | 전체 이슈 목록을 가져옵니다. |
| GET | /issues/:id | id에 해당하는 이슈에 포함된 comment 리스트를 가져옵니다. |
| POST | /issues | 새로운 이슈를 생성합니다. |
| POST | /issues/labels/:id | 체크박스로 선택된 모든 이슈들에 id에 해당하는 label을 일괄 추가합니다. |
| POST | /issues/assignees/:id | 체크박스로 선택된 모든 이슈들에 id에 해당하는 assignee를 일괄 추가합니다. |
| PUT | /issues/:id | id에 해당하는 이슈의 정보를 수정합니다. |
| PATCH | /issues/:id | `Soft Delete`: id에 해당하는 이슈를 삭제합니다. |
| PATCH | /issues/status | 체크박스로 선택된 모든 이슈들의 개폐여부를 일괄 변경합니다. |
| DELETE | /issues/:id | `Hard Delete`: id에 해당하는 이슈를 실제 DB에서 삭제합니다. |
| DELETE | /issues/labels/:id | Request Body로 전달받은 이슈로부터 id에 해당하는 레이블을 삭제합니다. |
| DELETE | /issues/assignees/:id | Request Body로 전달받은 이슈로부터 id에 해당하는 assignee를 삭제합니다. |

### [/comments](./API_명세서_comments)
| Method | URL    | Description|
|:-----------:| ----------|------------|
| GET | /issues/:id/comments | id에 해당하는 issue의 모든 댓글을 가져옵니다. |
| POST | /issues/:id/comments | id에 해당하는 이슈에 새로운 댓글을 생성하여 추가합니다. |
| PUT | /comments/:id | id에 해당하는 댓글의 정보를 수정합니다. |
| PATCH | /comments/:id | `Soft Delete`: id에 해당하는 댓글을 삭제합니다. |
| DELETE | /comments/:id | `Hard Delete`: id에 해당하는 댓글을 실제 DB에서 삭제합니다. |

<br><br>

## 참고설명
* `Soft-Delete` 기능 구현을 위해, `PATCH` 메소드를 사용
* Response의 Status Code의 경우, 아래 표를 참고하여 반환 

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
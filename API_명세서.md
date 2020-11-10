## 분류 및 요약
### [/users](./API_명세서_users)
| # | Method | URL | Request Body | Description|
|:--:|:-----------:| ----------|:---:|-------------|
| 1.1 | GET | /users/:id | X | id에 해당하는 유저 정보를 가져옵니다. |
| 1.2 | POST | /users | X | 새로운 유저를 생성합니다. |
| 1.3 | PUT | /users/:id | X | id에 해당하는 유저 정보를 변경합니다. |
| 1.4 | PATCH | /users/:id | X | `Soft Delete`: id에 해당하는 유저 정보를 삭제합니다.  |
| 1.5 | DELETE | /users/:id | X | `Hard Delete`: id에 해당하는 유저 정보를 실제 DB에서 삭제합니다. |

### [/milestones](./API_명세서_milestones)
| # | Method | URL    | Request Body | Description|
|--|:-----------:| ----------|:---:|----------|
| 2.1.1 | GET | /milestones | X  | 모든 마일스톤 목록을 가져옵니다. |
| 2.1.2 | GET | /milestones/:id/issues | X  |  id에 해당하는 마일스톤에 포함된 이슈목록을 가져옵니다. |
| 2.2 | POST | /milestones |  O  |  새로운 마일스톤을 생성합니다. |
| 2.3 | PUT | /milestones/:id |  O  |  id에 해당하는 마일스톤 정보를 수정합니다. |
| 2.4.1 | PATCH | /milestones/ | O  |  `Soft Delete`: id에 해당하는 마일스톤을 삭제합니다. |
| 2.4.2 | PATCH | /milestones/:id/status | X  |  id에 해당하는 마일스톤의 개/폐여부를 변경합니다. |
| 2.5 | DELETE | /milestones/:id | X  |  `Hard Delete`: id에 해당하는 마일스톤을 실제 DB에서 삭제합니다. |

### [/labels](./API_명세서_labels)
| # | Method | URL    | Request Body | Description|
|:--:|:-----------:| ----------|:---:|------------|
| 3.1 | GET | /labels | X  |  모든 레이블이 담긴 리스트를 가져옵니다. |
| 3.2 | POST | /labels | O  |  새로운 레이블을 생성합니다. |
| 3.3 | PUT | /labels/:id | O  |  id에 해당하는 레이블의 정보를 수정합니다. |
| 3.4 | PATCH | /labels/:id | X  |  `Soft Delete`: id에 해당하는 레이블을 삭제합니다. |
| 3.5 | DELETE | /labels/:id | X |  `Hard Delete`: id에 해당하는 레이블을 실제 DB에서 삭제합니다. |

### [/issues](./API_명세서_issues)
| # | Method | URL    | Request Body | Description|
|--|:-----------:| ----------|:---:|------------|
| 4.1.1 | GET | /issues | X  |  전체 이슈 목록을 가져옵니다. |
| 4.1.2 | GET | /issues/:id | X  |  특정 이슈의 정보를 가져옵니다. |
| 4.1.3 | GET | /issues/:id/comments | X  |  id에 해당하는 이슈에 포함된 comment 리스트를 가져옵니다. |
| 4.2.1 | POST | /issues |  O  |  새로운 이슈를 생성합니다. |
| 4.2.2 | POST | /issues/labels/:id | O  |  체크박스로 선택된 이슈(들)에 id에 해당하는 label을 일괄 추가합니다. |
| 4.2.3 | POST | /issues/assignees/:id | O  |  체크박스로 선택된 이슈(들)에 id에 해당하는 assignee를 일괄 추가합니다. |
| 4.2.4 | POST | /issues/milestones/:id | O  |  체크박스로 선택된 이슈(들)에 id에 해당하는 마일스톤을 일괄 추가합니다. |
| 4.3 | PUT | /issues/:id | O  |  id에 해당하는 이슈의 정보를 수정합니다. |
| 4.4.1 | PATCH | /issues/:id |  X |  `Soft Delete`: id에 해당하는 이슈를 삭제합니다. |
| 4.4.2 | PATCH | /issues/status | O  |  `Mark as`: 체크박스로 선택된 이슈(들)의 개폐여부를 일괄 변경합니다. |
| 4.5.1 | DELETE | /issues/:id | X  |  `Hard Delete`: id에 해당하는 이슈를 실제 DB에서 삭제합니다. |
| 4.5.2 | DELETE | /issues/labels/:id | O  |  Request Body로 전달받은 이슈(들)에서 id에 해당하는 레이블을 삭제합니다. |
| 4.5.3 | DELETE | /issues/assignees/:id | O  |  Request Body로 전달받은 이슈(들)에서 id에 해당하는 assignee를 삭제합니다. |
| 4.5.4 | DELETE | /issues/milestones |  O  |  Request Body로 전달받은 이슈(들)에서 milestone을 삭제합니다. |

### [/comments](./API_명세서_comments)
| # | Method | URL    | Request Body | Description|
|:--:|:-----------:| ----------|:---:|------------|
| 5.1 | GET | /issues/:id/comments |  X |  id에 해당하는 issue의 모든 댓글을 가져옵니다. |
| 5.2 | POST | /issues/:id/comments | O  |  id에 해당하는 이슈에 새로운 댓글을 생성하여 추가합니다. |
| 5.3 | PUT | /comments/:id |  O |  id에 해당하는 댓글의 정보를 수정합니다. |
| 5.4 | PATCH | /comments/:id | X  |  `Soft Delete`: id에 해당하는 댓글을 삭제합니다. |
| 5.5 | DELETE | /comments/:id |  X |  `Hard Delete`: id에 해당하는 댓글을 실제 DB에서 삭제합니다. |

<br><br>

## 참고설명
* `Soft-Delete` 기능 구현을 위해, `PATCH` 메소드를 사용
* Response Status Code의 경우, 아래 표를 참고하여 반환 

  | status Code | status    | description|
  |:-----------:| :----------:|------------|
  |      200    |     OK    |    성공     |
  |201|Created|성공적으로 데이터 생성했을 경우|
  |204|No Content|요청은 성공적으로 수행 후 클라이언트에 특별히 보낼 데이터가 없는 경우|
  |400|Bad Request|요청 실패|
  |401|Unauthorized|리소스를 얻기 전에 인증 필요|
  |404|Not Found|페이지가 없는 경우|
  |422|Unprocessable Entity|확장 상태코드....|
  |500|Internal Server Error|서버 에러...☠️|
<br><br>
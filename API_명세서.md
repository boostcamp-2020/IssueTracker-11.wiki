# API 명세서
<br>

## 분류
### [/users](./API_명세서_users)
### [/milestones](./API_명세서_milestones)
### [/labels](./API_명세서_labels)
### [/issues](./API_명세서_issues)
### [/comments](./API_명세서_comments)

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
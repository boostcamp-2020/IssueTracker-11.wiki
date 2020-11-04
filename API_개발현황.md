## /users
- [ ] GET : id에 해당하는 유저 정보를 가져옵니다. / 현재는 전체 유저를 가져오게 되어 있습니다.
- [x] POST : 새로운 유저를 생성합니다.
- [ ] PUT
- [ ] PATCH
- [ ] DELETE

## /milestones
- [x] GET : 모든 마일스톤 목록을 가져옵니다. /milestones
- [x] POST : 새로운 마일스톤을 생성합니다. /milestones request body
- [x] PUT : id에 해당하는 마일스톤 정보를 수정합니다. /milestones/:id request body
- [x] PATCH : id에 해당하는 마일스톤을 soft-delete 합니다. /milestones request body (ids)
- [x] PATCH : id에 해당하는 마일스톤의 개폐 여부를 변경합니다. /milestones/:id/status
- [x] DELETE : id에 해당하는 마일스톤을 삭제합니다. /milestones/:id

- [ ] GET : id에 해당하는 마일스톤이 포함된 이슈 목록을 가져옵니다.

## /labels description이 비면 undifined가 string으로 들어가는 문제 있음.
- [x] GET : 전체 레이블 목록을 가져옵니다. /labels
- [x] POST : 새로운 레이블을 생성합니다. /labels request body
- [x] PUT : id에 해당하는 레이블의 정보를 수정합니다. /labels/:id request body
- [x] PATCH : id에 해당하는 레이블을 soft-delete 합니다. /labels/:id
- [x] DELETE : id에 해당하는 레이블을 delete 합니다. /labels/:id

## /issues
- [x] GET : 전체 이슈 목록을 가져옵니다. /issues
- [x] POST : 새로운 이슈를 생성합니다. /issues request body
- [x] PUT : id에 해당하는 이슈 정보를 수정합니다. /issues/:id request body
- [x] PATCH : id에 해당하는 이슈를 soft-delete 합니다./issues/:id
- [x] PATCH : id에 해당하는 이슈의 개폐 여부를 변경합니다.
- [x] DELETE : id에 해당하는 이슈를 삭제합니다. /issues params .... issuesLabels table에서 참조된 row가 삭제되어야 삭제 가능...

- [ ] GET : id에 해당하는 이슈에 포함된 comment 리스트를 가져옵니다.

- [x] POST : 체크박스로 선택된 이슈들에 "id에 해당되는 labels"를 일괄 추가합니다.
- [x] POST : 체크박스로 선택된 이슈들에 "id에 해당되는 assignee"를 일괄 추가합니다.
- [x] POST : 체크박스로 선택된 이슈들에 "id에 해당되는 milestones"를 일괄 추가합니다.
- [x] DELETE : 체크박스로 선택된 이슈들에 "id에 해당되는 labels"를 일괄 삭제합니다.
- [x] DELETE : 체크박스로 선택된 이슈들에 "id에 해당되는 assignee"를 일괄 삭제합니다.
- [x] DELETE : 체크박스로 선택된 이슈들에 "id에 해당되는 milestones"를 일괄 삭제합니다. // DB issues table이 not null로 되어 있어서 고쳐야합니다.

## /comments
- [x] GET : id에 해당하는 이슈의 모든 댓글을 가져 옵니다. /issues/:id/comments
- [x] POST : id에 해당하는 이슈에 새로운 댓글을 생성하여 추가합니다. /issues/:id/comments
- [x] PUT : id에 해당하는 댓글의 정보를 수정합니다. /comments/:id
- [x] PATCH : id에 해당하는 댓글을 soft-delete합니다.
- [x] DELETE : id에 해당하는 댓글을 실제 DB에서 삭제합니다.


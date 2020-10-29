## Github 사용 가이드
- `Github Project` 칸반보드를 활용해서 **일정 및 이슈 관리**
- `Github Issue`에서 **기능 목록 관리**
- 이슈를 중심으로 프로젝트 관리
  - **이론**: https://www.huskyhoochu.com/issue-based-version-control-101
  - **실전**: https://www.huskyhoochu.com/issue-based-version-control-201
- 이슈는 `Pull Request` 후 닫기
- `Github Wiki`를 통해 관련 문서 관리
- `Travis` CI 툴 적용
- Commit 컨벤션 : `[플랫폼]` `공백` `type` `:` `공백` `제목` `공백` `#이슈번호`
  - 플랫폼 : IOS or WEB. 전부 대문자
  - type : commit type([Git Commit Type 참조](Git_Commit_Type)). 영어 소문자
  - commit 제목 : 한글,  앞뒤로 공백
  - 이슈번호 : 커밋 제목과 한칸 띄우고 작성
  

<br>

## 브랜치 전략
- 기본적으로 `Git Flow`를 따름
- 단, `dev` 브랜치를 `dev-ios`, `dev-web` 2개로 나눠 커스터마이징 후 사용
- 각 플랫폼에서 `feature`, `bug` 브랜치로 나눠서 작업

<br>

## 참고자료
- [git-flow 설치 및 사용](https://soft.plusblog.co.kr/20)
- [우아한 형제들 git flow](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)
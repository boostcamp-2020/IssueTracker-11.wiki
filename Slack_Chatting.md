slack 채널에서 나온 이야기를 정리하고 있습니다. 확정된 사실을 모아 놓은 것이 아니니, 매 스크럼 간 다시 얘기를 하고 하나씩 확정 지으면 좋을 거 같습니다.

추가적으로 **개발 서버와 배포 서버를 별도로 둘 것인지** 얘기를 했었는데, 해당 내용이 빠져 있는 것 같아 상단에 기재합니다. 확인 부탁드립니다 :))

# 201026(월)

1. **windows와 mac 같이 개발환경이 서로 다른 경우 오류 발생 가능성 염두 ⇒ Docker 사용이 필요할 수 있음.**
2. **기능에 집중하고 로그인은 추후 작업.**
3. **git commit message 양식은 아래와 같이.**
    - [iOS] Type: 영어, [WEB] Type: 영어
4. **Issue, PR에 템플릿 적용**
    - 아래 링크 참고

    [[GitHub] PR 템플릿, 이슈 템플릿 등록하기 (Pull Request Template, Issue Template)](https://soft.plusblog.co.kr/66)

5. **express route 기능과 배열 형태로 미들웨어 적용하기 공유**
6. **git 흐름 도식화 (local → branch → master branch 까지의 과정)**
7. **CI (travis 사용 예정) 사용법**
    - 한 언어를 사용할 경우

        [Travis CI Documentation](https://docs.travis-ci.com/user/tutorial/)

    - 두 개 이상의 언어를 사용할 경우

        [How to set up Travis CI with multiple languages](https://stackoverflow.com/questions/27644586/how-to-set-up-travis-ci-with-multiple-languages)

8. **issue tracking 방법으로 git 관리하기**
    - 아래 링크는 커밋 메시지로 issue close하는 방법에 관한 링크
        - [https://www.hahwul.com/2018/07/27/closing-git-issue-with-commit/](https://www.hahwul.com/2018/07/27/closing-git-issue-with-commit/)
    - git 전략 초안 (임의로 만든 것이고 회의를 통해 상세 작성 예정, git issue tracking vs git flow )
        - 아래 그림 참고 (flow)

            ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/60b46251-eae2-4ba2-ba4f-7b4a6d3fe8c0/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/60b46251-eae2-4ba2-ba4f-7b4a6d3fe8c0/Untitled.png)

9. **slack과 github 연동**
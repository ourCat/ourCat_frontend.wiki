## Github 협업 flow

1. Issues에서 Issue 생성
    - Assigness (업무 담당), Labels, Projects 연결

2. feature branch를 새로 생성
    - git checkout -b feat/add-input-component

3. commit 네이밍을 Karma 문법으로
[http://karma-runner.github.io/6.1/dev/git-commit-msg.html](http://karma-runner.github.io/6.1/dev/git-commit-msg.html)
    - feat(components/atom) : Input 컴포넌트 구현
    - fix(components/atom) : Input 컴포넌트 버그 수정
    - docs : 문서 변경
    - style : 포맷팅, 세미클론 미싱, product code no change
    - refactor : refactoring code, 변수명 변경
    - test : add missing test, product code no change
    - chore : 설정 변경

4. 해당 branch를 PR open
    - 어느 branch에서 어느 branch로 merge 하는지 체크
    - Write Content 부분에서 resolved #(이슈번호)
    - Reviewers(리뷰어), Assigness (업무 담당), Labels, Projects 연결
    - 기존에 올렸던 이슈 칸에 가서 이슈와 PR을 연결함 (Linked pull requests)

5. PR 승인 및 코드리뷰
[https://brunch.co.kr/@anonymdevoo/9](https://brunch.co.kr/@anonymdevoo/9)
    - 상단 메뉴 - Conversation: 댓글 소통, Commits: Branch에 있는 커밋들, Files changed: 코드리뷰용
    - PR 충돌 났을때
        - web상에서 수정할 수 있는 부분은 간단히 수정 (중복 부분 제거 후 최종 코드를 남김) -> 버튼 클릭
        - web상에서 수정 불가능한 부분은 pull 받고 코드IDE에서 수정 후 push
    - Files changed에서 코드변경 부분 확인, +버튼 눌러서 comment 등록
    - PR 승인 (1. 반려, 2. 승인, 3. 해당 부분 수정 요청)
    - Branch Merge 카테고리에서 선택
        - git merge : PR의 commit log들이 지저분하게 들어감
        - rebase merge : PR의 commit log들이 master에 재정렬되서 병합
        - squash merge : PR의 commit log들을 한개로 추려서 master에 병합(PR = commit)

6. PR 수정 요청 받았을때
    - 해당 부분 수정 요청이 들어오면 comment 확인하고 이모지 남김
    - 해당 부분 수정하고 commit push
    - 해당 부분 Resolved 상태로 변경 클릭
    - 전체 수정이 끝나면 ready to review 버튼 클릭

7. PR 병합 후
    - Revert 가능
    - 병합된 feat 브랜치 삭제 가능 ((로컬에서는 git fetch -p origin 으로 branch 동기화))

8. 이슈가 칸반보드에서 Done으로 옮겨졌는지 체크

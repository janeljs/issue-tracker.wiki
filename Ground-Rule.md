# Naming Conventions

## Issue Convention

`[FE|BE|iOS] {요구사항 제목 or 구현할 기능의 제목}`

### Examples
- Frontend Issue : `[FE] Main UI 구현`
- Backend Issue : `[BE] Spring Data JDBC를 통한 데이터베이스 연동`
- iOS Issue : `[iOS] Main UI 구현`
- Common Issue : `[FE,BE,iOS] 공통 내용`

## Branch Convention

`{branch header}/{issue number}/{short description}`

- branch header rule
  - master : 배포 가능한 상태의 브랜치 -> `team10`, `dev`, `backend`, `frontend`
  - develop : 개발을 진행하는 브랜치 -> 이 프로젝트에서는 `master` 브랜치와 동일하므로 생략
  - feature : 새로운 기능 개발 및 버그 수정이 필요할 때마다 `develop` 브랜치로부터 분기
    -> 하지만 `develop`대신에 새로운 기능 개발 시 그냥 `feature` 사용
  - hotfix : `master`(배포 가능한 상태)에서 긴급하게 수정을 해야할 경우 `master`로부터 분기
  - release : 이번 출시 버전을 준비하는 브랜치, 이번 프로젝트에서는 사용 x

- example : `feature/2/login`

## Commit Convention

`{commit header}: #{issue number} {commit title}`

- commit header rule
    - feat : 새로운 기능에 대한 커밋
    - fix : 버그 수정에 대한 커밋
    - build : 빌드 관련 파일 수정에 대한 커밋
    - chore : 그 외 자잘한 수정에 대한 커밋
    - ci: CI 관련 설정 수정에 대한 커밋
    - perf: 코드 성능 개선에 대한 커밋
    - docs : 도큐먼트에 수정에 대한 커밋
    - style : 코드 문법 또는 포맷에 대한 수정에 대한 커밋
    - refactor : 코드 리팩토링에 대한 커밋
    - test : 테스트 코드 수정에 대한 커밋

- example : `feat: Add Card create logic (#12)`
- commit message rule
  - **제목은 무조건 영어로 작성하도록 한다.**   
  - 본문은 최대한 상세하게 한글 또는 영어로 작성하도록 한다.

## References
- https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html
- https://codingsight.com/git-branching-naming-convention-best-practices/
- https://deepsource.io/blog/git-branch-naming-conventions/
- https://hackernoon.com/git-branch-naming-convention-7-best-practices-to-follow-1c2l33g2
- https://codingsight.medium.com/git-branching-naming-convention-best-practices-a71d5603373a
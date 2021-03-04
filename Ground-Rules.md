# 목차

>- [1. Docs](#1-docs)
>- [2. Git](#2-git)
>   * [2.1 Template](#21-template)
>     + [1. Issue Template](#1-issue-template)
>     + [2. PR Template](#2-pr-template)
>     + [3. Commit Template](#3-commit-template)
>   * [2.2 Branch](#22-branch)
>     + [Gitflow](#gitflow)
>   * [2.3 git Project](#23-git-project)
>- [3. Code](#3-code)
----
# 1. Docs
- 자유양식
- 목차 추가

# 2. Git

- 한글 사용합시다.

## 2.1 Template

### 1. Issue Template

- Label : BE, FE, Common, Bug
- 제목
    - ex) [Label_Name] 기능이름
- 내용
    ```
    ## 이슈 내용
    -
    
    ## 작업 내용
    - [ ] To Do1
    - [ ] To Do2
    ## 주의 사항
    ```

### 2. PR Template

- Label : BE, FE
- 제목
    - ex) [Label_Name] 완료기능
- 내용
    ```
    ## 작업 내용
    - To Do 1
    - To Do 2
    ## 핵심 로직
    - 결합도가 높은 부분이라거나 영향이 많이 가는 부분에 대한 명시
    ## ( FE ) 스샷
    ## 관련 이슈
    - close #issueNumber
    ```

### 3. Commit Template
- prefix:
    - add: 기능 완성X 커밋을 올리는 경우
    - feat: 기능 완성되는 경우
    - fix: 버그 수정
    - refactor: 리팩토링
    - chore: 환경 설정
    - docs: 문서 작업
    - test: 테스트 코드
    
- 내용
    ```
    [Type]prefix: title-#01
    
    # 내용
    ```

## 2.2 Branch

### Gitflow
- master
- dev
- hotfix

## 2.3 git Project

- Todo
    - 이슈 등록시 자동으로 올라게게 할거고
- In progress
    - 내가 하고 있다는걸 올려두기
- Done
    - PR 은 했는데 아직 머지 X
- Merged
    - 완료 상태

# 3. Code
- 코드 포맷팅 도구 이용
- **이후 포맷팅 관련 파일 올리기**
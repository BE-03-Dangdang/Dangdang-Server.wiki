# Git Convention

## 브랜치명과 PR 제목에 jira 티켓번호을 일치시킵니다.

## Branch

### Prefix

- main : 배포 준비가 완료된 작업물이 저장되는 공간 (스프린트 회고 시점에 develop → main merge)
- develop : feature 브랜치에서 구현된 기능들이 merge될 브랜치
- feature : 기능을 개발하는 브랜치, 이슈별/작업별로 브랜치를 생성하여 기능을 개발합니다.
- hotfix : 버그를 수정하는 브랜치

```
💡 <Prefix>/<Jira-이슈번호>

develop/v1.0.0
feature/10
hotfix/11
```

### Jira Issue

- 작업 시작 전 Jira Number 생성이 선행되어야 합니다. Number를 참조하여 Branch Name과 Commit Message를 작성합니다.

### Commit

```
✅ feat : 새로운 기능의 추가

fix : 버그 수정

chore : 빌드 업무 수정, 패키지 매니저 수정 (.gitignore 수정 같은 경우)

docs : 문서 수정

style : 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)

refactor : 코드 리팩토링

test : 테스트 관련 코드
```

- Commit 제목
    
    ```java
    // 예시 입니다.
    // 변동 없음
    
    feat : 휴대폰 인증 추가
    
    - 인증 개발함
    - 예시
    ```
    
- 제목과 본문을 빈 행으로 분리
- 제목 행 끝에 마침표를 넣지 않습니다.
- 제목 행을 명사형으로 간단하게 작성합니다. (ex: feat : 회원 가입 구현)
- 본문을 사용하여 변경 한 내용과 이유 설명 (무엇과 왜)
- 본문 내용은 하이픈(-)으로 구분하여 적습니다.

### PR

- PR 제목 : [Jira 이슈번호] 간략한 제목
- 자동적용 되는 template 따라서 본문을 작성해주세요.
- 가능하면 PR 본문에 [Jira 티켓](링크)도 달아주세요.
- 본문 내용에는 PR을 처음 보는 사람도 이해하기 쉽도록 변경 사항 등을 하이픈(-)으로 구분하여 적어주세요.
    - 문장 형식으로 적더라도 하이픈으로 구분해주세요.
- 리뷰어를 반드시 `1명` 이상 설정해주세요. (기존에 매칭된 리뷰어로 등록해주세요.)
- merge는 모든 리뷰어의 approve가 필요합니다.

<img width="917" alt="%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202023-01-14%20%EC%98%A4%ED%9B%84%2010 43 08" src="https://user-images.githubusercontent.com/86194303/216890599-8a859358-4b31-4b5f-93ff-87be19ba5981.png">
<img width="918" alt="%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202023-01-14%20%EC%98%A4%ED%9B%84%2010 43 19" src="https://user-images.githubusercontent.com/86194303/216890608-de5e7701-6186-4a8f-82d1-337067824a84.png">


### Code Review

코드 리뷰는 변경 사항에 대해 궁금한 점, 코드 가독성(변수명, 함수명 등)에 대한 조언 등을 작성한다. 존댓말로 진행하며, 일방적인 시비나 비난은 금지합니다. PR 작성자는 코드 리뷰에 대해 성실히 답변합니다. 

리뷰어는 `24시간 내로` 리뷰합니다.

### Merge 방법

[Merge 규칙](https://www.notion.so/Merge-91e74c6490f54d10ae239a0d1608d6eb)

### Code Convention

- 코드 스타일
    - SonarLint`(선택 사항)`
    - Google Style Guide`(코드 개발 직전에 실시)`
- 어노테이션 코드 작성 순서
    - DB 관련 어노테이션 (ex: Entity)
    - 객체 관련 어노테이션 (ex: Getter → ToString)
    - 생성 관련 어노테이션 작성X (어노테이션이 아닌 코드로 작성해주세요!!)
- Set 메서드를 쓰지 않고 이름을 의미있게 변경해서 사용하기
    - `updateNickname` 와 같이
- test 코드 작성
    - `@Displayname`은 한글로 작성합니다.
    - 메소드명은 영어로 작성합니다.
    - test 코드는 성공, 실패 모두 작성합니다.
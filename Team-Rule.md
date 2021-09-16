## PR Conventions
- 코드 컨벤션을 잘 지켜주세요. 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋습니다.
- 리뷰 가이드라인을 잘 작성해 주세요. 모든 코드 변경사항에는 의도가 필요합니다. 의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항이라도 그 부분을 리뷰어가 볼 필요가 없다면 “Just line change” 와 같은 코멘트를 달아 명시하여 리뷰 시간을 줄여줄 수 있을 것입니다. 또는 사용된 라이브러리 업데이트가 포함되었다면 해당 라이브러리의 릴리즈 노트 링크나 스크린샷을 첨부하는 것도 좋은 방법입니다.
- 작업 중, 리뷰 가능 여부를 잘 명시해 주세요. 아직 코드를 작성 중일 때에는 [WiP] (Work in Progress) 를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있습니다. 한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시해 주세요.

- 예시
```
[Client] / #88 / edit: readme
```

## Commit Conventions
1. 제목과 본문을 한 줄 띄워 분리해 주세요.
2. 제목은 영문 기준 50자 이내로 적어주세요.
3. 제목 첫글자를 대문자로 적어주세요.
4. 제목 끝에 . 는 금지합니다.
5. 제목은 명령어로 작성합니다.
6. 본문은 50자마다 줄을 바꿔주세요.
7. 본문은 어떻게 변경했는지보다 무엇을 변경했는지, 왜 변경했는지에 맞추어 작성하세요.


### Commit type의 종류
1. feat: 새로운 기능 추가
2. fix: 버그 수정
3. docs: 문서 관련
4. refactor: 코드 리팩토링
5. test: 테스트 코드
6. chore: 빌드 업무 수정, 패키지 매니저 수정 등
7. add: 기능도 아니고 문서도 아니고 애매한 뭔가를 추가할 때
8. delete: 삭제
9. update: 버전 업데이트
10. rename: 이름 변경
11. move: 코드나 파일 이동
12. modify: 수정
13. correct: 문법 오류, 타입 변경, 오타 등

- 예시
```
feat: Add get data api function
correct: Typo
```


## Issue Conventions

[Issue Card Reference](https://github.com/codestates/im30project06/issues/1)

## Branch Naming Conventions
1. Front-end: 페이지별 독립 브랜치
2. Back-end: 엔드포인트별 독립 브랜치

|종류|사용패턴|특징|
|------|---|---|
|main|main|프로덕션 스냅샷<br>가장 최신의 배포된 버전|
| dev | dev |릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feat|feat/이슈번호-이름<br>feat/1-branch-name|dev에 병합|
|hotfix|hotfix/이슈번호<br>hotfix/#911|메인에 병합|


- 예시

```
FE: feat/mainpage
BE: feat/auth
```

## Variable Naming Conventions - Camel-case
- clientLogin

## File & Constructor Naming Conventions - Pascal-case
- ClientSide

## Lint Rules
- semistandard를 따릅니다.
- VS Code의 Prettier를 사용합니다.

주요 규칙
- space는 두 칸, 탭 사용 x
- 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
- var 는 사용하지 않습니다.
- 키워드 다음엔 스페이스 하나를 띄워주세요.
- 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
    - 위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다.

## Software / Framework Version
- Node.js: `v14.17.5`
- npm: `v7.21.0`
- React: `v17.0.2`

## Code Review (+ PR Review / Merge)
- 월-금 `오후 5시`, 1시간 30분-2시간
- 하루 동안의 진행 상황 공유
- 내일 할 일 공유
- PR 리뷰 및 Merge
    - PR 리뷰 및 Merge는 팀원 모두가 모였을 때 진행하여 Conflict를 사전에 방지한다.

## Test Rules
- 특정 기능이 완료되었을 경우 클라이언트와 서버를 통합해 바로 테스트 진행

## Distribution Rules
- AWS를 통한 배포
- 배포 자동화
    - 금액적인 문제 고려 후, 2분기에 재협의 필요

## Devlog Rules
- 1분기: 매주 3개 이상 
- 2분기: 추후 협의 예정

## Communication Rules
- 디스코드와 줌을 이용
- 수시로 진행 상황을 공유하고 긴급상황 발생 시 바로 팀원 소집
- 갈등 상황 발생 시 최대한 개인적인 감정 배제하기 (예: 화내지 않기, 한숨 쉬지 않기)
- 의견 조율 중 투표를 해야하는 상황 발생 시 팀장은 2표 행사 가능, 나머지 팀원은 1표씩 행사

## Break Rules
- 충분한 수면시간 확보
- 주 52시간 초과하지 않기(?)
- 응급한 이슈가 없을 시, 추석 연휴는 자율적으로 보내기

### 브랜치 형식
- master : 최종 브랜치
- dev : 개발 기간 동안 사용할 공용 브랜치
- feat/pageName : 각 페이지를 만들 브랜치. 실제로 개인이 작업할 공간.

### COMMIT 규칙
- 이슈에 작성된 기능 하나 구현할 때 마다 한 개의 COMMIT을 작성한다.
- 첫번째 줄에 간단한 요약 정보를 입력하고 한 줄 띄운 후 세부 정보를 입력한다.
- 새로운 기능을 추가했을 경우 ADD를, 기존 기능에 변경 내용이 있다면 MODIFY를 사용한다.
- 변화한 내용은 Changes아래 작성하고, 해당 작업에 대해 추가 구현 사항이 남아 있다면 Additional에 작성한다.
```
[작성자 이름] ADD | create main.jsp

Changes
 - main.jsp file create
 - Complete implementation of basic functions
Additional 
 - To be connected with the backend
 - To be implemented Interactive design
```
```
[작성자 이름] MODIFY | Complete connection with backend

Changes
 - Data connection success using Axios
Additional 
 - To be implemented Interactive design
```

### PR 규칙
* 제목 : [이름] 작성한 코드 간단 요약
* 페이지의 큰 기능 단위가 마무리 되었다면 최소한 한번은 PR을 올려야 한다.
* PR을 작성한 경우 팀원 모두에게 공지한 후, 허가를 받고 merge를 진행한다.
* merge된 사실을 들으면 작업을 멈추고 pull받는 것부터 진행한다.
* 내부 작성은 탬플릿에 맞게 채워넣는다. 탬플릿은 다음과 같다.
```
# Why need this change?

- 변경하는 이유를 적어주세요

# Changes

- 변경사항을 적어주세요.

# CheckList

- [ ] 라벨을 설정했습니다.
- [ ] Development에 해당하는 이슈를 등록했습니다.
- [ ] 마일스톤을 연결했습니다.
- [ ] 프로젝트 진행상황을 수정하였습니다.
```
- 체크 박스를 모두 해결한 다음 작성 완료 버튼을 누른다. 

### 회의 규칙
* 회의 시간 : 09:20 수업 시작 전
* 회의 내용 : 전날 수행한 내용 / 오늘 수행할 작업 + 특이사항

### 코드 이름 형식
* 모든 변수 이름 : snake_case
* 클래스 이름 : PascalCase
* 메소드 이름 : camelCase

### css 작성 순서
1. position
2. display
3. 글씨관련
4. 태두리 관련
5. 여백 관련
6. 배경관련
7. 나머지

### 버전 정보
* java : 1.8
* eclipse : 4.24.0
* oracle : 6
* tomcat : 9.0


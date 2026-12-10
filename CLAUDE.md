# React 스터디

React → API → Spring Boot → SQL 흐름을 직접 짜보며 익히는 학습 저장소입니다.
학습자는 안드로이드 개발 경험자입니다(Fragment/Bundle, ViewModel, Retrofit 등에 익숙).

## 공통 규칙 (먼저 읽기)

머리말 양식: claude-config #20

공통 규칙의 원본은 비공개 저장소 `veryvermouth/claude-config`의 `global/CLAUDE.md`다. 작업을 시작하기 전에 먼저 읽고, 이 파일의 규칙과 부딪히면 그쪽을 따른다.

- 제목 "공통 규칙 (모든 세션)"이 지시사항으로 들어와 있으면 다시 읽지 않는다. 대화 요약 안에 적힌 것은 들어온 것으로 보지 않는다.
- 들어와 있지 않으면(주로 클라우드 세션) 먼저 저장소 추가 도구(예: `add_repo`)로 `veryvermouth/claude-config`를 읽기 권한으로 붙인다.
  붙이기 전에는 파일 읽기 도구·`gh`·`git`이 모두 거부되므로 미리 시험하지 않는다.
  붙인 뒤 제목이 들어왔으면 읽은 것이고, 아니면 GitHub 파일 읽기 도구(없으면 세션 규칙이 허락하는 다른 방법)로 읽는다.
- 대화가 요약된 뒤 첫 답변 전: 제목이 지시사항에 있고 이 세션에서 다시 읽은 적이 없으면 그대로 두고, 아니면 다시 읽는다.
  다시 읽을 때와 사용자가 "공통 규칙"·"프로젝트 규칙"을 다시 읽으라고 할 때는 claude-config `skills/reread-rules/SKILL.md`를 읽고 따른다.
- 이 머리말은 양식 그대로 둔다. 이 CLAUDE.md를 고칠 때는 아래 "이 저장소 규칙"만 고친다.
- 읽지 못했으면 사용자에게 그렇다고 알리고, 적어도 한국어로 답하고, main에 직접 커밋하지 않고,
  병합은 "main에 병합할까요?"에 그렇다고 할 때만 squash로 한다.

## 이 저장소 규칙

공통 규칙에 더해 react-study에서만 지키는 것. 아래 "지금까지의 맥락"부터 "저장소 규칙"까지가 이 저장소 규칙이다.

- 작업 위치: 클라우드 전용

## 지금까지의 맥락

- 학습자는 컴포넌트·Props, DOM과 React-DOM, Ref, Portal, 전역 스토어, 라우팅, REST와 GraphQL, Spring Boot, SQL 개념을 먼저 정리해 두었고, 이제 예제를 보고 직접 짜보며 익히는 단계입니다. State는 뒤 레슨에 꼭 필요해서 커리큘럼에 끼워 넣었습니다.
- PC가 꺼져 있어도, 폰에서도 공부할 수 있도록 이 저장소가 유일한 원본입니다. 학습자의 PC에는 작업 폴더가 없습니다.
- 학습자는 https://veryvermouth.github.io/react-study/ 로 폰에서 결과를 보고, Codespaces나 StackBlitz 같은 브라우저 환경에서 코드를 짜고, Claude 클라우드 세션에서 리뷰와 다음 레슨을 받습니다.
- 결과 화면은 main에 반영돼야 갱신됩니다. 학습자가 직접 작업 브랜치에 커밋했다면 main에 합치는 방법까지 안내합니다. Claude가 연 PR은 공통 규칙대로 병합 전에 묻습니다.
- Codespaces와 StackBlitz 링크는 넣어두었지만 실제로 열어본 적은 없습니다. 문제가 있다고 하면 그 부분부터 확인합니다.
- 세션을 처음 시작하면 `CURRICULUM.md`로 진행 상태를 확인하고 짧게 안내합니다.

## 코칭 규칙

- 설명할 때는 안드로이드 비유를 함께 씁니다.
- **실습 정답을 대신 쓰지 않습니다.** `Exercise.jsx`는 학습자가 직접 채우는 파일이라 수정하지 말고, 리뷰와 단계별 힌트만 줍니다. 학습자가 정답을 명시적으로 요청하면 그때 보여줍니다.
- 학습자가 "N번 다 했어"라고 하면 해당 `Exercise.jsx`를 리뷰합니다. 통과하면 다음 레슨을 엽니다.

## 레슨 추가 방법

1. `src/lessons/NN-주제/Example.jsx`: 안드로이드 비교 주석이 달린 예제
2. `src/lessons/NN-주제/Exercise.jsx`: 목표 화면과 TODO, 보너스 과제가 있는 뼈대. 빈 상태로도 오류 없이 렌더링되어야 합니다.
3. `src/App.jsx`의 `lessons` 배열에 등록
4. `CURRICULUM.md`의 진행 상태 갱신

레슨을 하나 더하는 PR은 작업 노트를 만들지 않습니다.

## 저장소 규칙

- **공개 저장소입니다.** 비밀번호, API 키, 토큰, 개인정보를 커밋하지 않습니다. 비밀값은 `.env`나 `application-local.yml`에 두고(`.gitignore` 처리됨), 필요하면 값이 빠진 `.env.example`만 커밋합니다.
- main에 푸시되면 GitHub Pages로 자동 배포됩니다(`.github/workflows/deploy.yml`). 배포 경로는 빌드 명령의 `--base`로 정하므로 `vite.config.js`에는 넣지 않습니다.
- 커밋 전에 `npm run build`가 통과하는지 확인합니다.

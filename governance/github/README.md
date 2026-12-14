# 오늘의 수산 — GitHub 운영 가이드

오늘의 수산의 Issue, 통합 GitHub Project, PR을 이용해 개발 작업을 관리할 때 읽는 안내서다. 처음 합류했다면 아래 **처음 시작하기**를 따라가고, 진행 중인 작업이 있다면 **지금 어떤 작업을 하시나요?**에서 필요한 문서로 바로 이동하면 된다.

GH-001~006은 현재 **V1 / 승인**이다. 실제 GitHub 설정으로 확인한 내용과 아직 검증하지 못한 동작은 각 문서에서 구분한다.

## 처음 시작하기

아래 운영 구조에서 담당 저장소를 찾은 뒤 작업 상황별 안내를 선택함. 신규 기능은 작업 분할 → Issue 작성·연결 → Project 등록 → PR 검증·완료 순으로 진행함.

## 운영 구조

| 위치 | 관리하는 일 |
|---|---|
| `today-fish/today-fish-docs` | 제품·기술 설계 문서와 기능·독립 기술 목표의 L1 Issue |
| `today-fish/today-fish-backend` | 백엔드 구현·검증 Issue |
| `today-fish/todat-fish-frontend` | 프론트엔드 구현·검증 Issue |

세 저장소의 작업은 단일 [GitHub Project #1 — 오늘의 수산-MVP Development](https://github.com/orgs/today-fish/projects/1)에서 함께 본다. `todat-fish-frontend`는 현재 저장소의 실제 이름이다. Issue를 둘 저장소와 Project의 Workstream은 서로 다른 기준이므로 [필드 선택 가이드](GH-001-이슈-분류-및-필드-정책.md)에서 함께 확인한다.

## 지금 어떤 작업을 하시나요?

| 작업 상황 | 바로 읽을 문서 |
|---|---|
| Issue Type·Level·Workstream·Priority 선택 | [GH-001 — 필드별 선택 기준](GH-001-이슈-분류-및-필드-정책.md) |
| Docs PR 또는 BE·FE 작업의 라벨 선택 | [GH-002 — 저장소별 실제 라벨](GH-002-저장소별-라벨-정책.md) |
| 기능을 L1과 BE·FE L2로 분할 | [GH-003 — 작업 크기와 연결 기준](GH-003-작업-계층-및-분할-기준.md) |
| Feature·Task·Bug Issue 본문 작성 | [GH-004 — 복사용 예시와 작성 기준](GH-004-이슈-템플릿-및-작성-기준.md) |
| Project에서 작업 찾기·Status 변경 | [GH-005 — View·자동화 확인 방법](GH-005-프로젝트-뷰-및-자동화-정책.md) |
| PR 연결·완료·유지보수 | [GH-006 — 작업 흐름과 종료 기준](GH-006-이슈-PR-생명주기-및-변경-관리.md) |
| 기술 문서 작성·최신화·검증 | [GH-006 §6 — 팀 공통 기준](GH-006-이슈-PR-생명주기-및-변경-관리.md#6-기술-문서-관리) |

## 신규 기능의 기본 흐름

Docs L1의 인수 조건을 기준으로 구현 저장소의 L2를 나눔. [GH-003](GH-003-작업-계층-및-분할-기준.md)에 따라 Parent와 본문 링크를 대조함. L2별 PR에는 검증 결과를 남김. 병합 후 Issue·Project 상태와 문서 변경 필요성을 확인하고 L1의 인수 조건을 따로 점검함.

## 관련 문서

- [루트 README](../../README.md): 제품·기술 설계 문서의 전체 탐색 경로
- AI 에이전트 사용 시 [GH-006 §6](GH-006-이슈-PR-생명주기-및-변경-관리.md#6-기술-문서-관리)을 참고해 Docs 루트에 로컬 `AGENTS.md`를 구성함. Git 추적 제외 유지.
- [Docs CONTRIBUTING](../../.github/CONTRIBUTING.md): Docs 브랜치·PR 기여 절차
- [Docs PR 템플릿](../../.github/PULL_REQUEST_TEMPLATE.md): PR 본문 작성 양식

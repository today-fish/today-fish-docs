# 오늘의 수산 — 백엔드 문서 안내

- **버전:** V1
- **상태:** 승인

백엔드 ADR은 기술 선택과 운영 제약을 기록한다. 구현 시 제품 요구사항을 확인하고 ADR → Tech Spec → ERD 순서로 읽는다. 상세 구현 계약은 Tech Spec, 영속 모델은 ERD가 담당한다.

## 작업별 시작점

| 작업 | 먼저 읽을 문서와 절 |
| --- | --- |
| 구조·도메인 경계 | [BE-ADR-001](BE-ADR-001-백엔드-아키텍처.md) |
| 개발환경과 실행 전제 | [BE-ADR-002](BE-ADR-002-런타임-및-웹-프레임워크.md) → [BE-ADR-003](BE-ADR-003-빌드-및-의존성-관리.md) → [BE-ADR-006](BE-ADR-006-스키마-변경-및-백업.md). 환경 변수는 [백엔드 설정 예시](https://github.com/today-fish/today-fish-backend/blob/main/.env.example) 참조. [백엔드 실행 안내](https://github.com/today-fish/today-fish-backend/blob/main/README.md)의 Flyway 설명은 ADR-006과 대조 필요 |
| 수집 회차와 실행 흐름 | [BE-ADR-007](BE-ADR-007-가격수집-PDF-AI-파이프라인.md) → [BE-TECH-SPEC-001](tech-spec/BE-TECH-SPEC-001-데이터-수집-정규화-검증.md) §2·3.1 |
| 새 Collector 구현 | [BE-TECH-SPEC-001](tech-spec/BE-TECH-SPEC-001-데이터-수집-정규화-검증.md) §3.2~5·9.2·10.2 |
| Request 재시도·장애 대응 | [BE-TECH-SPEC-001](tech-spec/BE-TECH-SPEC-001-데이터-수집-정규화-검증.md) §8·9.1 |
| 데이터 구조·제약 | [BE-ERD-001](erd/BE-ERD-001-통합-데이터-모델.md) §3~6 |
| 가격 집계 | [BE-TECH-SPEC-002](tech-spec/BE-TECH-SPEC-002-가격-데이터-모델링-및-산지-도매가격-산출.md) |
| PDF·기사와 AI 추출 | [BE-ADR-007](BE-ADR-007-가격수집-PDF-AI-파이프라인.md)·[BE-ADR-008](BE-ADR-008-AI-실행-아키텍처.md) → [BE-TECH-SPEC-003](tech-spec/BE-TECH-SPEC-003-PDF-기사-수집-및-정보-추출.md) |
| Price Insight 생성·게시 | [BE-TECH-SPEC-004](tech-spec/BE-TECH-SPEC-004-Price-Insight-생성-검증-게시.md) |
| 사용자 식별·인증 | [BE-TECH-SPEC-005](tech-spec/BE-TECH-SPEC-005-사용자-식별-인증-세션.md) |
| 실시간 채팅 | [BE-TECH-SPEC-006](tech-spec/BE-TECH-SPEC-006-실시간-채팅.md) |

## 아키텍처 결정

| 문서 | 역할 |
|---|---|
| [BE-ADR-001](BE-ADR-001-백엔드-아키텍처.md) | 모듈형 모놀리스의 구성과 도메인 경계 |
| [BE-ADR-002](BE-ADR-002-런타임-및-웹-프레임워크.md) | Java·Spring Boot 런타임과 웹 프레임워크 |
| [BE-ADR-003](BE-ADR-003-빌드-및-의존성-관리.md) | 빌드·의존성·실행 버전 관리 |
| [BE-ADR-004](BE-ADR-004-데이터-접근-및-영속성.md) | 데이터 접근과 영속성 기술 선택 |
| [BE-ADR-005](BE-ADR-005-데이터베이스-및-AWS-인프라.md) | 데이터베이스·AWS 운영 인프라 |
| [BE-ADR-006](BE-ADR-006-스키마-변경-및-백업.md) | 스키마 변경·백업 정책 |
| [BE-ADR-007](BE-ADR-007-가격수집-PDF-AI-파이프라인.md) | 수집·PDF 분석·Insight 파이프라인 |
| [BE-ADR-008](BE-ADR-008-AI-실행-아키텍처.md) | AI 호출·백그라운드 실행 아키텍처 |

## 구현 계약과 데이터 모델

| 문서 | 역할 |
|---|---|
| [Tech Spec 001~006](tech-spec/README.md) | 문서별 책임 경계와 처리 흐름의 단일 안내 |
| [BE-ERD-001](erd/BE-ERD-001-통합-데이터-모델.md) | V1 승인, 18개 논리 엔티티와 관계·키·제약 |

ADR 승인과 구현·부하·보안 검증 완료는 구분한다. 적용 조건과 인수 기준은 각 ADR·Tech Spec 및 출시 인수 기준에서 확인한다.

## 관련 문서

| 문서 | 역할 |
|---|---|
| [PRD-001](../../product/PRD-001-MVP-제품-요구사항.md) | MVP 상위 요구사항 |
| [PP-003](../../product/policies/PP-003-MVP-출시-인수-기준.md) | 출시 인수 기준 |
| [프론트엔드 안내](../frontend/README.md) | 클라이언트 연결·보안·오류 처리 전략 |
| [전체 문서 안내](../../../README.md) | 문서 유형과 전체 탐색 경로 |

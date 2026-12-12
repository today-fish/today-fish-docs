# BE-ADR-006 — DB 스키마 변경·백업 정책

- **버전:** V1
- **상태:** 승인(Accepted)
- **결정:** 2026-10-29

## 핵심 결론

**개발·테스트에서는 Flyway가 버전별 SQL을 적용하고 Hibernate가 엔티티와 스키마의 일치 여부를 검증함.** 모든 환경에서 Hibernate의 스키마 자동 생성·변경을 금지함. 운영 배포에 사용할 Flyway 기준선은 미확정임.

## 개발 단계

아래는 백엔드 [`5b07ad5`의 공통 설정](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/resources/application.yaml)에 각 프로필을 적용한 기본값임. 배포 환경에서 실제로 적용된 설정과 DB 이력은 별도 확인이 필요함.

| 프로필 | DB 연결과 격리 | 앱 기동 시 Flyway | Hibernate `ddl-auto` |
|---|---|---|---|
| [`local`](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/resources/application-local.yaml) | 개발용 PostgreSQL 17. `.env`와 [Docker Compose](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/compose.yaml) 사용. Compose는 `start-only`로 동작함 | 활성화 | `validate` |
| [`test`](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/test/resources/application-test.yaml) | Compose 비활성화. 수집 JPA 통합 테스트는 Testcontainers로 별도 PostgreSQL 17 사용 | 활성화 | `validate` |
| [`prod`](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/resources/application-prod.yaml) | Compose 비활성화. 배포 환경에서 DB 접속 정보 주입 | 비활성화 | `none` |

- **연결 조건** — `local`은 Docker와 Compose가 필요하며 `DB_NAME`과 `DB_PORT`로 개발 DB를 지정함. `prod`는 `DB_URL`로 접속 주소를 지정함. 두 환경 모두 `DB_USERNAME`과 `DB_PASSWORD`로 계정을 설정함.
- **스키마 이력** — 개발·테스트는 `classpath:db/migration`의 [V1](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/resources/db/migration/V1__create_collection_execution_tables.sql)로 Batch·Job, [V2](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/resources/db/migration/V2__create_collection_request_table.sql)로 Request 테이블을 구성함. Flyway가 적용 이력을 검증하고 미적용 SQL을 실행함. 자동 기준선 등록과 `clean`은 비활성화함.
- **격리 조건** — [수집 통합 테스트](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/test/java/com/todayfish/backend/collection/CollectionExecutionIntegrationTest.java#L50)는 `test` 프로필과 [TestcontainersConfig](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/test/java/com/todayfish/backend/config/TestcontainersConfig.java)의 `@ServiceConnection`을 함께 사용함. Compose를 꺼도 테스트 컨테이너를 실행할 Docker 환경이 필요함. 프로필 선택만으로 전용 DB 연결이 보장되지는 않음.
- **개발 데이터 보존** — 개발 DB를 재구성해야 할 경우 Git의 SQL로 재현 가능한지 확인함. 재확보하기 어려운 수집 PoC 자료는 초기화 전 별도 보존 여부를 판단함.

> **테스트 실행 주의** — [TodayfishApplicationTests.contextLoads()](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/test/java/com/todayfish/backend/TodayfishApplicationTests.java#L6)는 테스트 프로필과 전용 컨테이너를 직접 지정하지 않음. 별도 설정 없이 실행하면 기본 `local`로 개발 DB에 연결해 Flyway가 미적용 SQL을 실행할 수 있음. 전체 테스트 실행 전 활성 프로필과 실제 연결 대상이 테스트 전용인지 확인해야 함.

## 운영 전환

개발·테스트의 V1·V2를 운영 이력으로 이어갈지, 별도 초기 기준선을 만들지는 결정되지 않음. 운영 DB 적용 여부도 확인되지 않음.

1. 전환 대상 테이블·인덱스·제약·확장·타입과 기존 데이터 호환성을 검토함.
2. 운영 기준선과 마이그레이션 순서를 별도로 확정함.
3. 빈 PostgreSQL 테스트 DB에서 확정한 SQL로 스키마 재구성과 JPA 매핑을 검증함.
4. 운영에 적용한 Flyway 파일은 수정하지 않고 이후 변경을 새 버전의 SQL로 관리함.

## 운영 정책

- 앱 기동 시 Flyway를 자동 실행하지 않음. 배포 파이프라인의 명시적인 마이그레이션 단계에서 실행하는 정책을 유지함.
- 런타임 DB 계정과 마이그레이션용 DDL 계정 분리는 AWS 배포 방식에 맞춰 구체화함.
- 기존 애플리케이션과의 호환성(Expand-Contract)을 우선함. 파괴적 변경은 데이터 보존·복구와 배포 순서를 별도 검토함.
- 스키마 변경 이력은 Flyway와 Git으로 관리함. 데이터 복구에는 RDS 자동 백업과 시점 복구(PITR)를 사용함. `pg_dump --schema-only`는 스키마 확인용 보조 자료로 사용함.
- 운영 DB를 임의로 초기화하지 않음.

## 검토한 대안

| 대안 | 고려한 장점 | 주요 부담·제약 | 판단 |
|---|---|---|---|
| Hibernate `update`·`create` | 초기 테이블 생성이 간편함 | 예상하지 못한 DDL과 데이터 손상 위험 | 전 환경 미채택 |
| Hibernate `none` | 기동 시 Hibernate의 스키마 검사 생략 | 개발·테스트에서 매핑 불일치 발견이 늦어짐 | 운영 기본값으로 한정 |
| 수동 SQL과 스키마 덤프만 관리 | 실험 중 변경이 자유로움 | 환경별 적용 순서와 누락 추적이 어려움 | 공통 스키마 관리 방식으로 미채택 |
| **개발·테스트 Flyway와 Hibernate `validate`** | 같은 SQL로 재구성하고 엔티티 불일치를 조기에 발견함 | 변경 이력 관리와 테스트 DB 격리가 필요함 | **채택** |
| MVP 완료 후 운영용 V1로 재구성 | 초기 운영 스키마를 한 버전으로 구성 가능 | 개발 이력과의 호환성 및 전환 검증 필요 | 운영 기준선 결정 시 검토 |
| 운영 앱 기동 시 Flyway 자동 실행 | 누락된 변경 적용이 간편함 | 재시작과 스키마 변경이 결합되고 런타임 DDL 권한이 필요함 | 운영 미채택 |
| **운영 배포 단계에서 Flyway 별도 실행** | 변경 시점·권한·실패 원인 통제 | 안전한 DB 접속 경로와 배포 절차 필요 | **채택** |

**백업·복구 대안**

| 대안 | 고려한 장점 | 주요 부담·제약 | 판단 |
|---|---|---|---|
| 정기 `pg_dump`만 사용 | 휴대 가능한 논리 백업·스키마 확인 | 별도 보관·암호화·복구 자동화, 시점 복구 한계 | 보조 수단 |
| **RDS 자동 백업·PITR + 필요 시 수동 Snapshot** | 관리형 복구 기능과 위험 변경 시 복구 지점 확보 | 복구 인스턴스 전환·비용·복구 리허설 필요 | **채택** |

## 선택 근거 및 트레이드오프

[수집 실행 관리 PR #14](https://github.com/today-fish/today-fish-backend/pull/14)와 [Request 실행 관리 PR #15](https://github.com/today-fish/today-fish-backend/pull/15)에서 스키마가 두 단계로 추가됨. 개발 DB와 빈 테스트 DB에 같은 변경 순서를 적용할 수 있도록 개발 단계부터 Flyway 이력을 사용함.

Flyway 이력 검증은 SQL 자체의 안전성이나 데이터 복구를 보장하지 않음. Hibernate의 `validate`는 매핑 불일치를 발견해도 스키마를 수정하지 않으므로 필요한 변경은 SQL에 반영해야 함.

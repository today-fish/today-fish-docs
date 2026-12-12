# BE-TECH-SPEC-001 데이터 수집 정규화 검증

- **버전:** V1
- **상태:** 승인
- **기준일:** 2026-11-11
- **기존 정책 기준:** 사용자 제공 BE-TECH-SPEC-001 v0.4 Accepted
- **관련 문서:** [002 V1](BE-TECH-SPEC-002-가격-데이터-모델링-및-산지-도매가격-산출.md), [003 V1](BE-TECH-SPEC-003-PDF-기사-수집-및-정보-추출.md), [004 V1](BE-TECH-SPEC-004-Price-Insight-생성-검증-게시.md), [통합 ERD V1](../erd/BE-ERD-001-통합-데이터-모델.md)

## 1 목적과 책임

한 회차의 공공 API·PDF·기사 수집을 원천별로 분리함. 한 원천의 실패로 다른 원천의 성공을 취소하지 않음. 원본 확보 성공, 관측 유효성(§7), 가격 집계 적격성(002)은 따로 판정함. 문서 분석은 003, 게시 대상과 게시 결과는 004, 물리 제약은 통합 ERD가 기준임.

**실행 관리 구현 범위** — [백엔드 5b07ad5](https://github.com/today-fish/today-fish-backend/tree/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/java/com/todayfish/backend/collection) 기준. 이후 절의 원본·정규화·검증 절차는 목표 계약임.

| 영역 | 현재 동작 | 남은 조건 |
| --- | --- | --- |
| [#4](https://github.com/today-fish/today-fish-backend/issues/4) · [PR #14](https://github.com/today-fish/today-fish-backend/pull/14) | 예정 회차 계산, Batch·Job 생성·점유·병렬 실행·집계·취소 | 운영 실행 계획·업무 실행기, 회차 교체, 종료 전 하위 작업 검사 |
| [#5](https://github.com/today-fish/today-fish-backend/issues/5) · [PR #15](https://github.com/today-fish/today-fish-backend/pull/15) | Request 등록·점유·종료, 재시도 예약과 만료 회수 메서드 | 초기 요청 연결, 정책 판정·자동 재실행·재기동 복구 |
| 원본·게시 연계 | 시작 시 전달받은 Key 문자열 배열 저장 | 원본과 후속 요청의 원자 저장, 004 §4.4의 대상 선정·객체 검증·게시 |

## 2 배치와 실행 단위

### 2.1 예정 회차와 처리 순서

`CollectionScheduler.execute()`는 설정 시간대의 당일 시작부터 첫 일정을 구함. 기본값은 매일 06:00 `Asia/Seoul`임. 당일 일정이 없거나 아직 이르면 건너뛰고 하루 여러 일정은 예외 처리함. 늦게 호출돼도 실제 기동 시각 대신 예정 시각 `scheduledAt`을 전달함. 전날 누락분을 자동 보충하지 않음.

실선은 실행기 주입 시 동작하는 제어 흐름임. 점선은 운영 연결과 후속 처리 목표임. 현재 Job 결과 집계만으로 수집·추출 완료나 게시 가능 여부를 판정할 수 없음. 통합 시 하위 작업 종료 확인을 Job 결과 저장 앞에 두고, 가격 부족 등 전체 실패 조건을 판정한 후 실행 결과를 확정해야 함. 이미 종료된 Batch를 다시 완료하지 않음.

```mermaid
flowchart TD
    S["CollectionScheduler · 기본 비활성"] --> P["실행 계획 요청"]
    P --> B{"Batch 실행권 획득"}
    B -->|점유 거절| X["같은 회차 건너뜀"]
    B -->|성공| J["전달된 Key 저장 · Job 생성"]
    J --> E["Job별 점유 · 실행기 호출"]
    E --> F["Job 결과 저장 · 전체 대기"]
    F --> G["Job 결과 집계 · 현재 Batch 완료"]
    P -.-> T["목표 · 시작 시 영업일과 어종별 Key 확정"]
    T -.-> J
    J -.-> R["초기 Request 등록"]
    E -.-> W["Request 점유 · 원천별 수집"]
    R -.-> W
    W -.-> O["원본 보존 · 후속 등록 · 요청 종료"]
    O -.->|후속 요청 존재| W
    O -.-> V["API 매핑 또는 문서 분석 · 관측 검증"]
    V -.-> H["등록 마감 · 잔여 작업 종료 확인"]
    H -.-> F
    F -.-> A["목표 · 전체 종료 확인 후 002 가격 집계"]
    A -.-> I["004 고정 대상 적격성 확인 · 생성 · 전체 게시"]
```

### 2.2 실행 키와 재사용

`ExecutionKeyGenerator`는 Batch·Job 키를 `|`로 이어 붙임. 255자 초과 시 거부함. Request는 `RequestKeyGenerator`가 조건만 해시함.

```text
batch|v1|DAILY_COLLECTION|<scheduledAt.toString()>|REGULAR
job|v1|<batchId>|<collectionType>|<provider>|<dataset>|<scope>
request|v1|<jobId>|<정규 JSON의 SHA-256 소문자 16진수>
```

- **Batch** — 통합 회차 하나. 같은 예정 시각·목적은 같은 ID를 사용함. 서로 다른 회차의 동시 활성은 이 키로 막지 못함.
- **Job** — 한 Batch의 원천별 작업. `JobDefinition`의 열거형 이름 조합을 사용함. 현재 `AT_PUBLIC_API`·`KMI_PUBLIC_API` 두 정의만 있고 범위는 `DATASET_ALL`임. 발간물·기사 정의는 미연결임.
- **Request** — 한 Job에서 독립 재시도할 조건 한 세트. 목록 페이지·문서도 각각 한 단위임. 재시도는 같은 ID를 사용함. Source는 별개로 `(source_key, content_hash)`가 원본 버전을 식별함.

각 서비스의 `getOrCreate()`는 후보 UUID로 `insertIfAbsent()`를 호출함. UNIQUE 충돌 시 `ON CONFLICT DO NOTHING` 후 기존 ID를 조회함. 기존 행을 찾지 못하면 예외 처리함. 요청 조건과 정책 충돌은 §8.2에서 추가 검사함.

## 3 구성 요소와 구현 계약

### 3.1 실행 관리

```mermaid
classDiagram
    direction TB
    class CollectionExecutionPlanProvider {
        <<interface>>
        create(scheduledAt)
    }
    class CollectionJobExecutor {
        <<interface>>
        execute(jobId, definition, scheduledAt)
    }
    CollectionScheduler --> CollectionExecutionPlanProvider : 계획 요청
    CollectionScheduler --> CollectionOrchestrator : 실행 위임
    CollectionScheduler --> CollectionJobExecutor : 실행기 전달
    CollectionOrchestrator ..> CollectionJobExecutor : 업무 호출
    CollectionOrchestrator --> CollectionBatchService
    CollectionOrchestrator --> CollectionJobService
    CollectionBatchService --> CollectionBatchRepository
    CollectionBatchService --> CollectionJobRepository
    CollectionJobService --> CollectionBatchRepository
    CollectionJobService --> CollectionJobRepository
    CollectionRequestService --> CollectionBatchRepository
    CollectionRequestService --> CollectionJobRepository
    CollectionRequestService --> CollectionRequestRepository
    CollectionBatchRepository ..> CollectionBatch
    CollectionJobRepository ..> CollectionJob
    CollectionRequestRepository ..> CollectionRequest
```

Scheduler가 두 인터페이스를 주입받음. Provider는 예정 시각으로 대상 Key와 Job 정의 목록을 담은 `CollectionExecutionPlan`을 반환함. Executor는 Job ID·정의·예정 시각을 받아 `JobExecutionOutcome`을 반환함. **두 인터페이스의 운영 구현체가 없음.** Request 서비스는 독립적으로 구현됨. 현재 Orchestrator에서 직접 호출하지 않음. 운영 Executor가 요청별 점유·원천별 수집기 선택·결과 저장을 연결해야 함.

각 서비스는 Repository로 부모 상태·소속을 확인하고 실행권을 관리함. Repository는 조건부 SQL과 잠금 조회, 도메인 모델은 허용 전이·시각과 Request 토큰 검증을 담당함.

```text
CollectionScheduler.execute()
  ├─ resolveScheduledTime() → CollectionExecutionPlanProvider.create()
  └─ CollectionOrchestrator.execute()
       ├─ prepare() → CollectionBatchService.getOrCreate() → tryStart()
       │             → CollectionJobService.getOrCreate()
       ├─ executeJobs() → 각 executeJob()
       │    ├─ CollectionJobService.tryStart()
       │    ├─ executeSafely() → CollectionJobExecutor.execute()
       │    └─ CollectionJobService.complete()
       └─ summarize() → CollectionBatchService.complete()
```

`CollectionExecutionPlan`은 두 목록 중 하나라도 비면 거부함. Orchestrator도 빈 Job 목록과 중복 정의를 거부함. 준비 커밋 후 고정 풀 크기를 `min(3, Job 수)`로 정하고 `CompletableFuture.allOf(...).join()`으로 모두 기다림. 제한은 회차별 Job 수에 적용함. 외부 호출량이나 AI 동시성 한도를 대신하지 않음.

**활성화 전 조건** — `collection.batch.enabled=false`가 기본임. 설정만 켜면 필수 Bean 부재로 기동 실패 가능함. Provider의 대상 검증, Executor의 Request·Collector 연결, 등록 마감·기한·회수와 저장 실패 복구를 먼저 검증해야 함.

### 3.2 수집·정규화 책임

| 컴포넌트 | 책임 |
| --- | --- |
| CollectionProcessor         | 원본·관측·근거·검증 결과의 원자 저장        |
| PublicDataCollector         | 제공기관별 API 호출 계약                    |
| AtCollector / KmiCollector  | aT·KMI 호출·페이지·오류 해석                |
| PublicDataMapper            | 외부 응답을 공통 관측 후보로 변환           |
| PublicDataValidator         | 어종·값·기간·단위·근거·중복 검사            |
| SpeciesMappingService       | 외부 품목 코드와 내부 어종 연결             |
| ObservationIdentityResolver | 처리 중복과 독립 관측 사건 구분             |

다음 코드는 구현 경계를 설명하는 Java 논리 계약이다. 외부 API DTO, 처리 명령, 영속 Entity를 구분한다. 완성된 애플리케이션 구현이나 컴파일 검증 결과는 아니다.

```java
public interface PublicDataCollector {
    boolean supports(Dataset dataset);
    CollectionResult collect(CollectionRequestCommand request);
}

public interface PublicDataMapper {
    boolean supports(Dataset dataset);
    MappingResult map(RawApiResponse response, Dataset dataset);
}

public interface PublicDataValidator {
    ValidationResult validate(NormalizedObservationCandidate candidate);
}

public record CollectionRequestCommand(
    UUID requestId, UUID jobId, Dataset dataset, Long speciesId,
    LocalDate startDate, LocalDate endDate, Map<String, Object> parameters
) {}
```

외부 API 응답 형식 변경과 오류 해석은 해당 Collector/Mapper가 담당한다. 공급자 응답 DTO를 Entity로 직접 저장하지 않으며, 모델 호출 없이 API를 결정적으로 매핑한다.

## 4 제공기관과 어종 매핑

실행 계획은 품목·기간·페이지 등 결과를 구분하는 조건을 §8.2의 요청 Map에 명시해야 함. 별도 명령 필드만 채우면 서로 다른 요청이 같은 키를 사용할 수 있음.

공공 API 대상은 aT 정산정보와 KMI 유통정보다. KAMIS는 MVP 수집 대상에서 제외한다. 아래 API 식별·필드는 기존 승인본의 참조 정보이며, 실제 배포 시 접근 권한과 현재 응답 계약을 확인한다.

| 구분   | aT 정산정보               | KMI 유통정보            |
| ------ | ------------------------- | ----------------------- |
| API    | `/B552845/katSale/trades` | `/API/openAPI.do`       |
| 품목   | 대·중·소분류 코드         | kdfshCode               |
| 날짜   | trd_clcln_ymd             | creatDate               |
| 가격   | avgprc, lwprc, hgprc 등   | pc, yr 등               |
| 거래량 | unit_tot_qty              | 기존 확인 응답에는 없음 |

| 내부 코드 | 어종      | aT 대/중분류 | KMI 코드 |
| --------- | --------- | ------------ | -------- |
| FLATFISH  | 광어 넙치 | 미확인       | KDFSH08  |
| ROCKFISH  | 우럭      | 미확인       | KDFSH09  |
| HAIRTAIL  | 갈치      | 71/04        | KDFSH02  |
| MACKEREL  | 고등어    | 71/06        | KDFSH01  |
| ABALONE   | 전복      | 62/09, 72/09 | 미확인   |
| SHRIMP    | 새우      | 미확인       | 미확인   |

내부 species.id/code와 외부 품목 코드는 같은 식별자로 사용하지 않는다. SPECIES_EXTERNAL_CODE의 provider·dataset·external_code·mapping_level·active를 조회한다. 미확인 코드를 추정해 채우지 않으며, 이 목록이 모든 품목의 실제 가격 제공 가능성을 보장하지 않는다.

EXACT는 정확 대응, GROUP은 상품군 대응이다. GROUP 매핑만으로 가격 비교 가능성을 인정하지 않는다. 활성 EXACT 매핑이 서로 다른 어종으로 모호하게 연결되지 않도록 보호한다. 미매핑 관측을 보존할 경우 species_id=NULL과 검토 상태를 사용하고 자동 집계에서 제외한다.

## 5 원본 보존과 API 처리

아래는 연동 목표임. 페이지 단위로 범위를 제한하고 원본·후속 Request·완료의 저장 경계는 §8.3을 따름.

1. 실행 범위·요청 파라미터·retry_policy_key를 고정하고 Request를 점유한다.
2. Collector가 API를 호출하고 응답 상태·페이지·정상 0건 여부를 해석한다.
3. 허용된 저장소에 원본 응답을 보존하고 Source의 content_ref·content_hash·실제 요청 조건을 기록한다.
4. Mapper가 원본 행 키/JSON 경로/페이지 내 위치를 가진 관측 후보를 만든다.
5. 가격·거래 상세와 수치를 지지하는 API Evidence를 구성한다.
6. Validator가 공통 규칙을 검사한 뒤 관측·상세·근거·연결·이슈를 함께 저장한다.

content_hash는 원본 바이트 또는 규약으로 고정한 원본 표현의 SHA-256이다. source_key에는 기관·데이터셋·품목·날짜·페이지 등 실제 요청 범위를 포함한다. 서로 다른 요청의 빈 응답 해시가 같다는 이유로 출처를 하나로 합치지 않는다. URL만 같고 내용이 달라지면 새 Source 버전이다.

Source.metadata는 유형별 JSONB 계약을 사용한다. API에는 schema_version, 실제 요청 조건, 응답 형식, 페이지 정보, 해시 규약 버전과 제공기관 원천 식별 정보를 보존한다.

제공기관 응답에 실제 데이터 기준시각이 포함되면 이 metadata에 보존한다. 정기 작업의 dataset은 Job이 소유하고, 실제 호출 조건은 원본 재현에 필요한 스냅샷으로 metadata에 기록할 수 있다.

권한·본문·파일 규약은 003과 같은 Source 저장 경계를 사용한다.

정상 0건은 Request.NO_DATA로 기록하고, 확보한 빈 원본 응답도 재현 가능하게 보존한다. 0건을 가격 0원이나 기존 관측 삭제로 변환하지 않는다. 원본은 수집됐으나 유효 관측이 없는 경우 수집 성공과 관측 검토/무효 상태를 구분한다.

## 6 정규화 관측과 근거

NORMALIZED_OBSERVATION은 원본·어종·유형·기간·추출 방식·위치·정규화 버전·독립성·검증 상태를 보존한다. PRICE_OBSERVATION은 원천 가격·통화·단위·통계·상품 조건과 검증된 KRW/kg 가격·환산 근거를 보존한다. TRADE_OBSERVATION은 거래량·단위·총액·시장·거래 유형을 보존한다.

observation_type은 PRICE/TRADE 등 관측 내용을, extraction_method는 API_MAPPING/PARSER/AI_EXTRACTION을 구분한다. 관측 기간과 게시·수집 시각을 혼용하지 않는다. 승인 모델에 없는 수급 지표를 거래량으로 바꾸지 않으며, 해당 주장은 003의 Evidence와 원본 응답에 보존한다.

API 관측의 analysis_run_id와 API Evidence의 analysis_run_id는 NULL이다. Evidence.source_locator에는 원본 행 키·JSON 경로·단위 필드 등 수치를 확인할 위치를 남긴다.

quote는 해당 원천 값을 확인할 수 있는 응답 발췌다. 검증된 관측에는 하나 이상의 SUPPORTS_VALUE 연결이 있어야 한다. 변동 설명과 일반 맥락은 EXPLAINS_CHANGE/CONTEXT로 구분한다.

### 6.1 저장 중복과 독립 표본

dedupe_fingerprint는 원본 행·처리 설정·어종·유형·상세 값·normalization_version을 포함해 동일 처리 결과가 반복 저장되는 것을 막는다. 독립 관측 사건을 식별하는 independence_key는 별개다. 원출처·원천 사건/행·관측일·시장·상품 조건·지표를 사용하며 가격값만으로 만들지 않는다.

같은 날짜·가격의 서로 다른 거래는 독립 표본일 수 있다. 같은 KMI 수치를 여러 문서가 재인용하면 하나의 사건의 여러 근거일 수 있다. DIRECT/VERIFIED_CITATION도 독립성 검증을 생략하지 않는다. UNKNOWN 또는 사건 식별이 불명확하면 자동 집계에서 제외한다.

### 6.2 정정과 버전

관측 수치·원문 위치·단위·상품 조건·환산 근거는 버전별 불변이다. 정정·재추출·재정규화는 새 observation_id와 fingerprint를 만든다. 같은 사건의 여러 버전 중 현재 사용 가능한 버전 선택은 검증 근거에 따라 명시적으로 결정한다. 새 후보가 실패했다고 기존 정상 버전을 자동으로 무효화하지 않는다.

정정이 확인되어 구버전을 대체하는 경우 구버전의 현재 검증 상태와 VALIDATION_ISSUE에 대체 사유를 기록한다. 대체된 구버전을 다시 최신 적격 값으로 선택하지 않는다. 과거 PERIOD_PRICE_INPUT과 스냅샷의 수치·입력은 수정하지 않는다.

## 7 검증 정책

관측은 VALID, REVIEW_REQUIRED, INVALID로 분류한다. Evidence는 UNREVIEWED, PASS, REVIEW, REJECTED다. 구조 파싱 성공은 관측 VALID나 Evidence PASS를 뜻하지 않는다.

| 검증 항목           | 처리                                               |
| ------------------- | -------------------------------------------------- |
| KMI pc=0            | 원본 보존, 유효 0원 가격으로 자동 처리 금지        |
| 같은 날짜의 복수 값 | 통계 의미와 독립성을 확인하기 전 평균·제거 금지    |
| aT 가격·단위        | 거래 단위·규격·등급·시장·상품 조건 확인            |
| 기간·단위 미확인    | 값 유지 또는 후보 보존, 검토 상태와 자동 집계 제외 |
| 문서·기사 재인용    | 같은 사건을 독립 표본으로 중복 사용하지 않음       |
| 신규 검증 실패      | 기존 정상 관측·가격·게시본 덮어쓰기 금지           |

현재 검증 상태와 구체적인 문제 이력은 분리한다. 기존 ObservationValidation의 역할은 각 관측/Evidence의 상태와 VALIDATION_ISSUE로 대체하며 별도 테이블을 만들지 않는다. 이슈의 source/analysis/observation/evidence FK 중 정확히 하나만 지정하고 details에 실패 위치·실제값·기대 조건을 남긴다.

VALID는 기본 유효성 판정이다. 집계할 가격 단계·기준 원천·상품 조건·독립 사건·표준 단위 적격성은 002가 추가로 판단한다.

## 8 상태와 트랜잭션

### 8.1 Batch·Job 실행권과 종료

| 전이 | Batch | Job |
| --- | --- | --- |
| 생성 → `PENDING` | 실행 키 신규 등록. 게시 상태는 `NOT_PUBLISHED` | `RUNNING` Batch 아래 등록. 부모 예정 시각 상속 |
| `PENDING` → `RUNNING` | `tryStart()`가 시작 시각과 전달받은 대상 저장 | 활성 Batch와 소속 확인 후 시작 시각 저장 |
| `RUNNING` → `SUCCEEDED` / `PARTIAL_SUCCESS` / `FAILED` | 미종료 Job이 없을 때만 `complete()` 허용 | 부모 실행 중에 결과·종료 시각·오류 코드 반영 |
| `PENDING` 또는 `RUNNING` → `CANCELED` | `cancel()`로 미종료 Job도 함께 취소 | 개별 취소는 실행 중인 부모 필요 |

두 실행권은 `PENDING` 조건부 갱신이 1행이면 획득함. 종료 후 재시작·재완료·취소 불가. 완료 시각은 시작 시각보다 이를 수 없음. 취소된 부모 아래 Request 상태는 그대로 남음. 추가 실행·결과 반영·회수는 차단함.

**현재 집계** — `summarize()`는 모든 Job 성공이면 `SUCCEEDED`, 모두 실패면 `FAILED`, 나머지는 `PARTIAL_SUCCESS`임. 부분 성공 하나만 있어도 부분 성공임. 빈 결과·취소·미종료 상태는 집계 입력으로 거부함. Batch 서비스는 하위 종료 여부를 확인하며 결과를 다시 계산하지 않음. 게시 상태는 별도임.

**목표 종료 조건** — Job별 후속 등록을 마감하고 잠금 아래 미완료 Request와 관련 분석(003 §8)이 없는지 확인함. 남아 있으면 완료를 보류함. 정상 0건은 실패로 세지 않음. 기한 내 끝내지 못한 재시도는 최종 처리하며 성공분이 있으면 부분 성공, 없으면 실패로 집계함. 현재 `CollectionJobService.complete()`에는 하위 검사 없음. 종료 뒤 미완료 Request가 고립될 수 있음.

### 8.2 Request 식별과 실행권

`RequestParameters.immutableCopy()`는 빈 키·공백뿐인 키와 키/문자열 값의 NUL·UTF-8 변환 불가 문자를 거부함. 값은 String·Integer·Long·Boolean만 허용함. Integer 범위의 Long은 Integer로 통일함. null·실수·중첩 객체·배열은 허용하지 않음. 키를 `TreeMap`으로 정렬해 직렬화한 JSON의 UTF-8 바이트를 §2.2의 해시에 사용함. Map 밖의 날짜·어종·단계는 자동 포함되지 않음.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> RUNNING : 최초 점유
    PENDING --> EXCLUDED_BY_POLICY : 실행 전 제외
    RUNNING --> SUCCEEDED : 수집 성공
    RUNNING --> NO_DATA : 정상 0건
    RUNNING --> FAILED_PERMANENT : 최종 실패
    RUNNING --> RETRY_PENDING : 재시도 예약 또는 만료 회수
    RETRY_PENDING --> RUNNING : 예정 시각 도래 후 재점유
    EXCLUDED_BY_POLICY --> [*]
    SUCCEEDED --> [*]
    NO_DATA --> [*]
    FAILED_PERMANENT --> [*]
```

`CollectionRequestService`는 모든 호출에서 Batch ID·Job ID로 실행 중인 Batch와 소속 Job을 확인함. 부모 누락·Batch 비활성·Job 소속 불일치는 예외임. 등록 이외에는 Job도 `RUNNING`이어야 함. 각 메서드는 대상 Request ID를 사용함(등록은 제외). 점유 실패의 빈 값과 회수 실패의 `false` 외에는 잘못된 상태·인자·소속을 예외로 거부함. 등록·점유·회수 외의 반환형은 `void`임.

| 메서드 | 입력과 전제 | 결과 |
| --- | --- | --- |
| `getOrCreate()` | Job 대기 또는 실행 중. 조건 Map과 1~255자 정책 키(공백만 입력 불가) | 새 `PENDING` ID 또는 기존 UUID. 같은 키라도 Job·정규화 조건·정책 키가 다르면 충돌. 정책 버전 변경으로 새 요청을 만들지 않음 |
| `tryStartExecution()` | Request ID·양수 Lease 기간. 최초 대기 또는 `next_attempt_at ≤ now` | 새 UUID 토큰·만료 시각·요청 ID·증가한 시도 수를 `RequestExecutionLease`로 반환. Job 비활성·요청 미발견·소속 불일치·시각 미도래·점유 불가 시 빈 Optional |
| `complete()` | 현재 토큰과 `SUCCEEDED` 또는 `NO_DATA` | 종료 시각 저장, 오류 제거 |
| `scheduleRetry()` | 현재 토큰·양수 지연·오류 코드 | `RETRY_PENDING`으로 변경하고 `now + 지연`과 오류 저장 |
| `failPermanently()` | 현재 토큰·오류 코드 | `FAILED_PERMANENT`로 종료 |
| `tryRecoverExpiredExecution()` | 양수 지연·오류 코드. 토큰 제출 없이 행 잠금 후 확인 | `RUNNING`이며 `lease_until ≤ now`이면 재예약 후 `true`, 그 외 `false`. 새 토큰은 다음 점유 때 발급 |
| `excludeByPolicy()` | 실행 전 `PENDING`인 요청과 제외 사유 코드 | 토큰 없이 `EXCLUDED_BY_POLICY`로 종료. 시도 수 0 유지 |

- 점유 시 `attempt_count`를 1 증가시키고 예약 시각을 비움. 외부 호출 전에도 증가함. 예약·회수 자체로는 증가하지 않음.
- 완료·재시도 예약·영구 실패는 `RUNNING`이고 토큰이 일치하며 `now < lease_until`일 때만 가능함. 잠금 후 `Clock`으로 판정함. 만료 경계부터 이전 토큰은 무효임.
- 재예약과 종료 시 Lease를 비움. 종료 시 예약 시각도 비우고 완료 시각을 기록함. 오류·제외 코드는 공백 불가. 종료 상태에서 다른 상태로 전이하지 않음.

### 8.3 트랜잭션과 잠금 순서

`CollectionOrchestrator.execute()`는 `Propagation.NEVER`로 외부 트랜잭션 진입을 거부함. 준비용 `TransactionTemplate`과 세 서비스는 `READ_COMMITTED`를 사용함. 서비스는 호출자의 트랜잭션이 있으면 참여함. 실행기는 전체 업무를 한 트랜잭션으로 감싸지 않고 아래 경계별로 서비스를 호출해야 함.

| 경계 | 현재 처리 및 확장 조건 |
| --- | --- |
| 준비 | `prepare()`에서 Batch 생성·점유와 모든 Job 등록을 한 번에 커밋함. 초기 Request까지 함께 등록하는 것은 목표임 |
| Job | 준비 커밋 후 Worker가 시작권을 커밋함. 업무 실행 뒤 결과를 별도 저장함. 모든 Worker가 정상 반환한 뒤 Batch 완료를 별도 커밋함 |
| Request | 점유 커밋 → 외부 작업 → 결과 또는 오류 기록으로 분리해야 함. HTTP·파일 저장·모델 호출·재시도 대기 중 DB 트랜잭션 유지 금지 |
| 원본 반영 목표 | 부모와 토큰 재검증 후 Source UPSERT·후속 Request 등록·필요한 분석 등록·현재 Request 완료를 함께 커밋함. 일부 실패 시 DB 변경 전체 롤백. 외부 객체는 해시·참조로 재조정함 |
| 정규화 목표 | 관측·가격/거래 상세·API Evidence·연결·이슈는 원자 저장함. API는 원본 완료와 함께 반영 가능함. 별도 문서 분석은 003 §8 적용 |

변경할 때 필요한 행을 **Batch → Job → Request** 순서로 `findByIdForUpdate()`로 잠금. 상위부터 `PESSIMISTIC_WRITE`로 직렬화하므로 같은 Batch의 다른 Job도 상태 변경 중 대기할 수 있음. 신규 행은 고유키, Batch·Job 시작은 조건부 갱신으로 보호함. Batch 취소는 부모를 잠근 뒤 하위 Job 목록을 조회해 미종료 건만 변경함. 모든 하위 행에 잠금 조회를 호출하는 구조는 아님.

DB 중복 반영 방지와 외부 호출 횟수는 별개임. 응답 후 저장 실패나 Lease 만료로 외부 호출이 반복될 수 있음.

## 9 후속 처리와 운영

### 9.1 실행·저장 장애와 복구

아래는 코드상 동작과 위험임. 운영 장애 재현 기록은 아님.

| 상황 | 남는 상태와 대응 |
| --- | --- |
| 준비 중 Batch·Job 생성 또는 시작 예외 | 해당 준비 트랜잭션 롤백. 이미 커밋된 행은 보존 |
| Batch 점유 실패 | `Optional.empty()` 반환. Job 실행·집계 생략 |
| Job 점유 실패 | 실행기 호출 없이 예외. 다른 Worker의 커밋은 유지함. 전체 대기 후 집계·Batch 완료 중단 |
| 실행기 `RuntimeException` / null 반환 | 각각 `JOB_EXECUTION_ERROR` / `JOB_RESULT_NULL`로 실패 결과 구성. 저장되면 다른 Job과 함께 집계 |
| Job 결과 저장 실패 | 업무 실패로 치환하지 않음. 결과 저장 롤백 시 이전 `RUNNING`이 남을 수 있음. Batch 완료 경로 중단 |
| Batch 완료 저장 실패 | Job 결과 커밋은 유지됨. Batch는 실행 중으로 남을 수 있음. 같은 회차 재호출만으로 완료되지 않음 |
| Request 결과 롤백·만료·토큰 교체 | 롤백 시 이전 점유 유지. 만료·교체된 응답 거부. 만료만으로 DB 상태가 바뀌지 않음 |
| 부모 취소·조기 종료 | 먼저 확정된 정상 결과는 유지하고 뒤늦은 변경은 차단함. 미종료 요청은 §8.1의 종료 검사 필요 |
| 장시간 실행 | Scheduler가 동기적으로 완료를 기다려 다음 회차 지연 가능. 회차 교체와 실행 기한 제어 미구현 |

**자동화 목표**

1. `findReadyRequestIds()`·`findExpiredRequestIds()`는 Job별 후보 ID만 조회함. 재기동 시에도 활성 부모 아래에서 §8.2로 재검사하고 만료 회수 → 예약 도래 → 재점유 순으로 처리해야 함. 현재 자동 순회·호출 경로 없음. 조회는 점유가 아니므로 경합 시 빈 결과나 회수 실패를 정상 처리해야 함.
2. 정책 키로 timeout·최대 시도·Backoff·페이지·수집량·실행 기한을 고정함. 시작 전 필수 설정을 확인함. 영구 입력·권한 오류는 자동 재시도하지 않음. 일시 오류만 한도 내에서 예약함. 정책 해석·상한 강제는 후속 범위임.
3. 새 회차 시작을 직렬화하고 같은 키 중복부터 차단함. 다른 이전 활성 Batch만 취소하고 늦은 결과를 차단한 뒤 새 회차를 시작함. 취소된 요청은 재개하지 않음. 분석 취소·재사용은 003 §8 적용. 저장 실패로 남은 실행은 하위 기록과 대조해 복구해야 함.
4. 회차 기한과 중단을 검증해야 함. 하루 1회 실행만으로 가격 제공 확인 후 2시간 내 반영 목표 충족을 보장하지 않음(PRD-001 OPEN-08).

### 9.2 후속 입력과 추적

저장된 관측과 Evidence는 후속 가격 집계 및 Insight 생성에 활용한다. 기간가격의 재계산은 BE-TECH-SPEC-002의 입력 멱등성 정책을 따른다. Price Insight는 데이터 변경 여부와 관계없이 BE-TECH-SPEC-004의 일일 통합 배치 정책에 따라 신규 생성한다.

로그에는 Batch/Job/Request/Analysis ID, 시도, 원본 해시, 오류·소요 시간을 연결한다. 원문·자격 증명은 일반 로그에 남기지 않는다. 원본·관측·근거·가격 입력·게시 스냅샷 삭제는 재현성과 FK 보존을 고려한 별도 정책을 따른다. 토큰 사용량 컬럼은 만들지 않는다.

## 10 구현 인수 기준

### 10.1 실행 관리

기준 커밋에서 확인할 테스트 코드임. 실제 통과 여부는 실행 기록으로 별도 확인함.

- `CollectionSchedulerTest`·`CollectionOrchestratorTest` — 예정 시각, 중복 방지, 준비 롤백, 독립 실행·집계, 예외·null과 저장 실패 구분.
- `CollectionRequestServiceIntegrationTest`·`CollectionRequestTest` — 동시 등록·점유·회수는 한 건만 반영, 롤백 시 기존 상태 유지, 만료 경계·취소 후 결과 차단.
- **추가 인수 조건** — 미완료 요청이 있을 때 종료 차단, 재기동 후 예약 실행, 새 회차 교체 중 이전 응답 거부, 원본·후속 등록·완료 중 일부 실패 시 함께 롤백. 게시 대상은 004 §15 적용.

### 10.2 수집과 후속 처리

다음 항목은 구현 시 검증할 목표임.

- 재기동 시 활성 회차의 논리 작업만 중복 생성 없이 회수함.
- 정상 0건과 통신 실패를 구분하고 기존 정상 가격을 보호한다.
- 미매핑·단위 불명·pc=0·독립성 미확인 관측을 자동 집계하지 않는다.
- API 원본 행과 관측·Evidence를 역추적할 수 있다.
- 같은 사건의 재인용은 중복 표본이 되지 않고 다른 독립 거래는 유지된다.
- 만료된 작업자의 늦은 응답이 새 작업의 결과를 덮어쓰지 않는다.
- 이전 회차 취소 후 미완료 Request 재실행 금지. 미완료 AnalysisRun만 `CANCELED` 처리하고 성공 결과 재사용·신규 소유자 결정은 003 §8.2 적용.
- 취소된 Worker의 지연 결과가 저장·게시되지 않는다.
- 새 배치에서 기존 정상 Source·Observation·Evidence를 재사용할 수 있다.
- 승인 ERD의 컬럼·상태·NULL 규칙과 002/003의 공통 계약이 일치한다.

## 11 변경 이력

### V1

기존 001 v0.4의 원천·매핑·검증 정책을 유지하고 Batch→Job→Request, 원본 metadata, 관측 위치·정규화 버전·독립성, Evidence 연결, 이슈 이력, 멱등성과 lease를 승인 ERD에 맞춰 통합했다. 전체 테이블 정의는 통합 ERD V1에서 관리한다.

### V1.1 — 2026-11-11

BE-TECH-SPEC-003 V1.1, BE-TECH-SPEC-004 v0.2 및 BE-ERD-001 V1.1과 배치 취소, 기존 미완료 AnalysisRun 종료 및 새 배치 소유 실행 등록, Insight 생성 책임·참조를 정합화했다. 기존 데이터 원천·정규화·검증 정책은 유지한다.

### 2026-12-13 실행 관리 보완

백엔드 PR #14·15 기준 실행 경로와 목표 계약을 구분함. 실행 키·종료·Lease·취소 기준을 통합하고 게시 대상은 004 §4.4에 연결함.

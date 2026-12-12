# BE-TECH-SPEC-001 데이터 수집 정규화 검증

- **버전:** V1
- **상태:** 승인
- **기준일:** 2026-11-11
- **기존 정책 기준:** 사용자 제공 BE-TECH-SPEC-001 v0.4 Accepted
- **관련 문서:** [002 V1](BE-TECH-SPEC-002-가격-데이터-모델링-및-산지-도매가격-산출.md), [003 V1](BE-TECH-SPEC-003-PDF-기사-수집-및-정보-추출.md), [004 V1](BE-TECH-SPEC-004-Price-Insight-생성-검증-게시.md), [통합 ERD V1](../erd/BE-ERD-001-통합-데이터-모델.md)

## 1 목적과 책임

한 회차의 공공 API·PDF·기사 수집을 원천별로 분리함. 한 원천의 실패로 다른 원천의 성공을 취소하지 않음. 원본 확보 성공, 관측 유효성(§7), 가격 집계 적격성(002)은 따로 판정함. 문서 분석은 003, 게시 대상과 게시 결과는 004, 물리 제약은 통합 ERD가 기준임.

**실행 관리 및 공공 API 구현 범위** — [백엔드 5b07ad5](https://github.com/today-fish/today-fish-backend/tree/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/java/com/todayfish/backend/collection) 기준. 이후 절의 원본 영속화·정규화·관측 검증 절차는 목표 계약임.

| 영역 | 현재 동작 | 남은 조건 |
| --- | --- | --- |
| [#4](https://github.com/today-fish/today-fish-backend/issues/4) · [PR #14](https://github.com/today-fish/today-fish-backend/pull/14) | 예정 회차 계산, Batch·Job 생성·점유·병렬 실행·집계·취소 | 운영 실행 계획·업무 실행기, 회차 교체, 종료 전 하위 작업 검사 |
| [#5](https://github.com/today-fish/today-fish-backend/issues/5) · [PR #15](https://github.com/today-fish/today-fish-backend/pull/15) | Request 등록·점유·종료, 재시도 예약과 만료 회수 메서드 | 초기 요청 연결, 정책 판정·자동 재실행·재기동 복구 |
| [PR #11](https://github.com/today-fish/today-fish-backend/pull/11) · [#12](https://github.com/today-fish/today-fish-backend/pull/12) · [#13](https://github.com/today-fish/today-fish-backend/pull/13) | 공통 수집 계약, aT·KMI 요청·응답 검사와 원본 전달 | 운영 실행기 연결, 실응답 확인, 원본 영속화와 관측 매핑·검증 |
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

`CollectorRegistry.getCollector(dataset)`은 생성 시 복사한 목록에서 `supports(dataset)`가 참인 수집기 하나를 반환함. 조회 시 0개 또는 복수면 `IllegalArgumentException`, null Dataset은 `NullPointerException`임. `Dataset.AT`와 `Dataset.KMI`의 `provider()`는 각각 `Provider.AT`와 `Provider.KMI`임.

```mermaid
classDiagram
    direction TB
    class PublicDataCollector {
        <<interface>>
        supports(dataset)
        collect(request)
    }
    CollectorRegistry --> PublicDataCollector : 선택
    PublicDataCollector <|.. AtCollector
    PublicDataCollector <|.. KmiCollector
    AtCollector --> AtApiClient : fetchTrades
    AtCollector --> AtResponseParser : parse
    KmiCollector --> KmiApiClient : fetchPrices
    KmiCollector --> KmiResponseParser : parse
```

- **현재** — 두 Collector와 각 Client·Parser는 `@Component`임. Registry는 일반 클래스이며 Spring Bean 등록과 §3.1 실행기 연결이 없음. Registry는 선택만 담당함. 호출자가 `collect(request)`를 실행해야 함.
- **책임** — Collector는 요청 검증·HTTP 판정·결과 구성을 맡음. Client는 인증·전송·원본 확보, Parser는 JSON 역직렬화와 구조 검사를 맡음. Collector가 Mapper·Validator를 호출하지 않음.
- **확장** — Provider·Dataset 관계를 정의하고 해당 Dataset만 지원하는 `PublicDataCollector` 구현체와 Client·Parser를 등록함. 수집기 목록을 Registry 생성자에 전달하고 Dataset별 단일 선택을 검사함. 정기 실행에는 `JobDefinition`과 실행 계획을 추가하고 운영 Executor에서 §8 점유 후 선택·호출하도록 연결해야 함. 신규 원천의 식별 조건·오류·후속 요청·매핑 규칙도 함께 검증함.

#### 공통 입력과 출력

| 모델 | 계약 |
| --- | --- |
| `CollectionRequestCommand` | `requestId`·`jobId`(UUID), `dataset`, `parameters` 필수. 내부 `speciesId`는 선택. 시작·종료일이 모두 있으면 시작일 ≤ 종료일. 원천별 필수 조건은 §4 적용 |
| `RawApiResponse` | 설정한 기본 URI `endPoint`, 인증을 제외한 `requestParameters`, HTTP 계열 판별이 가능한 `statusCode`, `contentType`, 원본 `body` 필수. 헤더 누락 시 형식은 빈 문자열. 바이트는 생성·조회 시 각각 복제함 |
| `CollectionResult` | 원본 `response`, 이번 응답의 `itemCount ≥ 0`, `followUpRequests` 목록 필수. `isNoData()`는 후속 요청 유무와 무관하게 이번 건수가 0일 때 참 |
| `FollowUpRequestSpec` | 다음 기간과 필수 조건 Map. 양쪽 날짜가 있으면 역전 불가. ID·실행권은 포함하지 않음. 후속 등록·실행은 호출자 책임 |
| `CollectionResponseException` | 응답 기반 실패 시 `failureType()`·`rawApiResponse()`와 메시지, 해당 시 원인을 전달함. 응답을 만들지 못한 경우는 §9.2 참조 |

Map·목록은 `copyOf`로 복사함. null 키·값·요소는 허용하지 않음. 공통 명령 생성만으로 §8.2의 저장 조건까지 검증되지는 않음.

## 4 제공기관과 어종 매핑

공공 API는 aT 정산정보와 KMI 유통정보를 사용함. KAMIS는 MVP 제외. 아래 필드는 기준 커밋에서 보내는 GET 요청임. 두 Client의 기본 연결 제한은 3초, 읽기 제한은 10초임. 응답당 10 MiB까지 허용하며 초과 시 §9.2 적용. 총 페이지·건수·실행 시간 제한은 §9.1의 후속 범위임.

**실행기 연결 조건** — §2.2·8.2의 요청 Map에는 조회 기간·품목·시장·페이지·조회 작업 등 결과를 구분하는 값을 원천별로 빠짐없이 넣어야 함. 날짜·내부 어종을 명령의 별도 필드로만 전달하면 키에 반영되지 않음. 저장 가능한 타입으로 변환하고 재시도 시 같은 조건을 복원함. 인증값은 식별 키·저장 Map·로그에서 제외함.

### 4.1 aT 정산정보

`Dataset.AT` · HTTPS `/B552845/katSale/trades`. 코드 3개는 공백이 아닌 문자열이어야 함.

| 명령 또는 설정 | 쿼리 파라미터 | 조건 |
| --- | --- | --- |
| `startDate`·`endDate` | `cond[trd_clcln_ymd::EQ]` | 두 날짜 필수, 동일 정산일. `yyyy-MM-dd` |
| `marketCode` | `cond[whsl_mrkt_cd::EQ]` | 시장 |
| `largeCategoryCode` | `cond[gds_lclsf_cd::EQ]` | 대분류 |
| `middleCategoryCode` | `cond[gds_mclsf_cd::EQ]` | 중분류 |
| `pageNo` | `pageNo` | 1 이상 Integer |
| `collection.at.page-size` | `numOfRows` | 양수, 기본 1000 |
| 고정값 | `returnType` | `JSON` |
| `collection.at.service-key` | `serviceKey` | URI 변수로 확장해 특수문자 인코딩. 저장용 조건에서 제외 |

### 4.2 KMI 유통정보

`Dataset.KMI` · `/API/openAPI.do`. 설정은 HTTP임. 실제 인증 성공·특수문자 인코딩·안전한 전송 지원 여부를 확인하기 전 운영 연동을 보류함.

| 명령 또는 설정 | 쿼리 파라미터 | 조건 |
| --- | --- | --- |
| `startDate`·`endDate` | `startDt`·`endDt` | 두 날짜 필수. 같은 날 허용. `BASIC_ISO_DATE`로 변환(yyyyMMdd) |
| `speciesCode` | `kdfshCode` | 공백이 아닌 외부 품목 코드 문자열 |
| `operation` | `subAction` | `KmiApiOperation.valueOf()`로 아래 열거형 이름을 정확히 해석 |
| `collection.kmi.service-key` | `key` | 쿼리 값으로 직접 전달. 저장용 조건에서 제외 |

| operation | subAction | 의미 | MVP 정책 |
| --- | --- | --- | --- |
| `PRODUCTION_PRICE` | `prdlcPrice` | 산지가격 | 정기 수집 대상. 집계는 002 적용 |
| `WHOLESALE_PRICE` | `whsalPrice` | 도매가격 | 정기 수집 대상. 집계는 002 적용 |
| `RETAIL_PRICE` | `rtlsalPrice` | 소매가격 | 호출 기능 유지. 정기 수집·대표가격 산출 제외. 별도 분석은 승인 범위에서만 허용 |

`collection.kmi.page-size`는 설정에만 있고 `KmiApiProperties`와 실제 요청에는 사용되지 않음. 허용 기간·호출량·기관 고유 오류 형식은 실응답 확인 전까지 미확정임.

### 4.3 외부 품목 매핑

아래는 기존 설계의 참조 코드임. 현재 수집기는 전달받은 외부 코드를 사용하며 내부 ID 변환은 미구현임. 전복의 KMI 코드 및 실제 가격 제공 가능 여부는 별도 확인이 필요함.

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

### 5.1 aT 페이지 처리

`AtCollector.collect()` → Dataset·정산일·조건 검사 → `AtApiClient.fetchTrades()` → HTTP 2xx 확인 → `AtResponseParser.parse()` → `validatePagination()` → 후속 조건 구성 → `CollectionResult` 반환.

1. `response.header` 필수. `resultCode`가 문자열 `0`과 다르면 기관 오류임. `body`의 `pageNo ≥ 1`, `numOfRows > 0`, `totalCount ≥ 0` 확인함.
2. 전체 건수 `totalCount`가 양수이면 `items.item` 목록 필수. 목록 크기는 페이지 크기를 넘을 수 없음. 전체 0건이면 목록 생략 또는 빈 목록 허용함.
3. 응답 페이지 번호와 크기는 요청값과 같아야 함. 현재 목록 길이는 `min(numOfRows, max(0, totalCount - (pageNo - 1) × numOfRows))`와 일치해야 함. 불일치는 응답 오류임. 목록 내부 null을 따로 거르지 않아 건수에 포함될 위험은 검증 보류임.
4. `pageNo × numOfRows < totalCount`이면 기간과 기존 조건을 복사하고 `pageNo`만 1 증가시킨 후속 명세 한 개를 반환함. 그 외에는 빈 목록임. 예를 들어 전체 1001건·크기 1000이면 첫 페이지는 1000건과 2페이지 조건, 둘째는 1건만 반환함. 다음 페이지를 직접 호출하지 않음.

### 5.2 KMI 기간 응답

`KmiCollector.collect()` → Dataset·기간·외부 코드·작업 검사 → `KmiApiClient.fetchPrices()` → HTTP 2xx 확인 → `KmiResponseParser.parse()` → 원본·`data.size()`·빈 후속 목록 반환.

| 응답 | 수집 판정 |
| --- | --- |
| `data: []` | 정상 0건 |
| 잘못된 JSON, data 누락·null·비배열, 배열 내 null 행 | `INVALID_RESPONSE`. 빈 결과로 바꾸지 않음 |
| 같은 날짜의 복수 행 | 모두 건수에 포함. 병합·평균·중복 판단은 수집 단계에서 하지 않음 |
| 행의 `pc`가 0 또는 null | 행과 원본을 유지함. null 행과 구별함. 유효성은 §7에서 판정 |

### 5.3 원본 저장과 후속 처리 목표

현재 Client는 본문을 바이트로 읽고 Collector는 정상 응답을 결과로, 응답 기반 실패를 예외로 전달함. DB 저장·Request 상태 변경은 하지 않음.

- **정상** — 허용된 저장소에 원본을 보존하고 Source에 `content_ref`를 기록함. §8.3에 따라 Source와 후속 Request 등록, 현재 요청 완료를 원자 반영함. 후속 요청은 같은 Job 아래 별도 ID로 등록하고 기존 요청의 원본과 구분함.
- **실패** — 응답이 있으면 HTTP 상태, 응답 형식, 인증값을 뺀 요청 조건과 본문을 실패 근거로 연결해야 함. 정상 관측으로 사용하지 않음. 응답이 없으면 오류와 시도 정보만 남김. 구체적인 실패 원본 저장은 미구현임.
- **후속 처리** — 원본에서 관측 후보와 Evidence를 만들고 검증 결과와 함께 저장함(§6~7).

content_hash는 원본 바이트 또는 규약으로 고정한 원본 표현의 SHA-256이다. source_key에는 기관·데이터셋·품목·날짜·페이지 등 실제 요청 범위를 포함한다. 서로 다른 요청의 빈 응답 해시가 같다는 이유로 출처를 하나로 합치지 않는다. URL만 같고 내용이 달라지면 새 Source 버전이다.

Source.metadata는 유형별 JSONB 계약을 사용한다. API에는 schema_version, 실제 요청 조건, 응답 형식, 페이지 정보, 해시 규약 버전과 제공기관 원천 식별 정보를 보존한다.

제공기관 응답에 실제 데이터 기준시각이 포함되면 이 metadata에 보존한다. 정기 작업의 dataset은 Job이 소유하고, 실제 호출 조건은 원본 재현에 필요한 스냅샷으로 metadata에 기록할 수 있다.

권한·본문·파일 규약은 003과 같은 Source 저장 경계를 사용한다.

정상 0건은 Request.NO_DATA로 기록하고, 확보한 빈 원본 응답도 재현 가능하게 보존한다. 0건을 가격 0원이나 기존 관측 삭제로 변환하지 않는다. 원본은 수집됐으나 유효 관측이 없는 경우 수집 성공과 관측 검토/무효 상태를 구분한다.

## 6 정규화 관측과 근거

**현재 계약** — `PublicDataMapper.supports(dataset)`로 처리 가능 여부를 확인하고 `map(RawApiResponse, Dataset)`으로 `MappingResult`를 반환함. `candidates`는 복사한 후보 목록임. `NormalizedObservationCandidate`는 Dataset·`ObservationType`(PRICE 또는 TRADE)·상세 Map `attributes`가 필수임. 내부 어종·관측 기간·`sourceLocator`는 생성 시 필수 검사가 없음. Mapper 구현과 영속화는 후속 범위임.

**매핑 목표** — 공급자 DTO를 직접 저장하지 않음. 모델 호출 없이 원본 행을 결정적으로 변환함. 아래는 현재 DTO가 읽는 필드 예시임.

| 원천 | 위치·품목 확인 | 값과 조건 확인 |
| --- | --- | --- |
| aT | `response.body.items.item` 행 위치, `trd_clcln_ymd`, 시장·대중소분류 | `avgprc`·`totprc`와 `unit_nm`·`unit_qty`·`unit_tot_qty`의 의미를 구분함 |
| KMI | `data` 행 위치, `creatDate`·`ccKdfshCode` | `sleTy`·`sleCode`로 가격 단계 확인. `pc` 결측을 0으로 바꾸지 않음 |

설계상 `SpeciesMappingService`는 §4.3 매핑, `ObservationIdentityResolver`는 §6.1 중복·독립성 판단, `CollectionProcessor`는 §8.3 저장을 담당함. 실제 호출 연결은 미구현임.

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

`PublicDataValidator.validate(candidate)`는 `ValidationResult`로 필수 `ValidationStatus`와 복사한 `reasons` 목록을 반환하는 인터페이스임. 실제 판정·저장은 미구현임. 검토·무효 사유와 원본 위치를 연결해야 함. 수집 성공은 응답 단위, 관측 유효성은 후보 단위, 가격 집계 적격성은 [002](BE-TECH-SPEC-002-가격-데이터-모델링-및-산지-도매가격-산출.md)의 비교 조건 단위로 판단함.

관측은 VALID, REVIEW_REQUIRED, INVALID로 분류한다. Evidence는 UNREVIEWED, PASS, REVIEW, REJECTED다. 구조 파싱 성공은 관측 VALID나 Evidence PASS를 뜻하지 않는다.

| 검증 항목           | 처리                                               |
| ------------------- | -------------------------------------------------- |
| KMI pc=0 또는 null | 원본 보존. 자동 집계 제외. 결측을 유효 0원으로 대체 금지 |
| 같은 날짜의 복수 값 | 통계 의미와 독립성을 확인하기 전 평균·제거 금지    |
| aT 가격·단위        | 거래 단위·규격·등급·시장·상품 조건 확인            |
| 기간·단위 미확인    | 값 유지 또는 후보 보존, 검토 상태와 자동 집계 제외 |
| 문서·기사 재인용    | 같은 사건을 독립 표본으로 중복 사용하지 않음       |
| 신규 검증 실패      | 기존 정상 관측·가격·게시본 덮어쓰기 금지           |

현재 검증 상태와 구체적인 문제 이력은 분리한다. 기존 ObservationValidation의 역할은 각 관측/Evidence의 상태와 VALIDATION_ISSUE로 대체하며 별도 테이블을 만들지 않는다. 이슈의 source/analysis/observation/evidence FK 중 정확히 하나만 지정하고 details에 실패 위치·실제값·기대 조건을 남긴다.

VALID여도 서로 다른 원천·상품 조건을 임의로 혼합하지 않음. 독립 사건·표준 단위·가격 단계의 집계 적격성은 002 적용.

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

응답 기반 실패는 `CollectionResponseException`으로 전달함. Client가 본문을 제한 내에서 읽은 뒤에 Collector가 HTTP 상태를 검사함.

| 발생 조건 | 호출자에게 전달되는 실패 | 원본 |
| --- | --- | --- |
| 필수 참조 null, 잘못된 Dataset·기간·조건 | `NullPointerException` 또는 `IllegalArgumentException` | 호출 전이라 없음 |
| 2xx 이외 HTTP 응답 | `HTTP_ERROR`와 상태 코드 | 있음 |
| aT 헤더 결과 코드 불일치 | `PROVIDER_ERROR`, 원인 `AtProviderException`의 `resultCode()` | 있음 |
| JSON·구조·페이지 오류 | `INVALID_RESPONSE`와 원인 `IllegalStateException`. KMI 고유 오류 전용 판정 없음. data 구조만 유효하면 기관 오류를 놓칠 수 있음 | 있음 |
| 연결 실패·읽기 시간 초과 | RestClient 계층 예외 전파. 세부 타입은 발생 지점에 따름 | 반환된 원본 없음 |
| 본문 10 MiB 초과 | Client가 한 바이트 더 읽어 `IllegalStateException` 발생. HTTP 판정보다 먼저 중단 | 반환된 원본 없음 |

호출자가 시도별 오류를 구분하고 §8.2의 예약·최종 실패로 연결해야 함. Collector는 재시도하지 않음. 오류별 상한·Backoff와 자동 실행은 §9.1 및 백엔드 [#5](https://github.com/today-fish/today-fish-backend/issues/5) 후속 범위임. 예외 메시지·요청 URI에 인증값이 섞일 수 있어 그대로 기록하지 않음.

저장된 관측과 Evidence는 후속 가격 집계 및 Insight 생성에 활용한다. 기간가격의 재계산은 BE-TECH-SPEC-002의 입력 멱등성 정책을 따른다. Price Insight는 데이터 변경 여부와 관계없이 BE-TECH-SPEC-004의 일일 통합 배치 정책에 따라 신규 생성한다.

로그에는 Batch/Job/Request/Analysis ID, 시도, 원본 해시, 오류·소요 시간을 연결한다. 원문·자격 증명은 일반 로그에 남기지 않는다. 원본·관측·근거·가격 입력·게시 스냅샷 삭제는 재현성과 FK 보존을 고려한 별도 정책을 따른다. 토큰 사용량 컬럼은 만들지 않는다.

## 10 구현 인수 기준

### 10.1 실행 관리

기준 커밋에서 확인할 테스트 코드임. 실제 통과 여부는 실행 기록으로 별도 확인함.

- `CollectionSchedulerTest`·`CollectionOrchestratorTest` — 예정 시각, 중복 방지, 준비 롤백, 독립 실행·집계, 예외·null과 저장 실패 구분.
- `CollectionRequestServiceIntegrationTest`·`CollectionRequestTest` — 동시 등록·점유·회수는 한 건만 반영, 롤백 시 기존 상태 유지, 만료 경계·취소 후 결과 차단.
- **추가 인수 조건** — 미완료 요청이 있을 때 종료 차단, 재기동 후 예약 실행, 새 회차 교체 중 이전 응답 거부, 원본·후속 등록·완료 중 일부 실패 시 함께 롤백. 게시 대상은 004 §15 적용.

### 10.2 수집과 후속 처리

**기준 커밋의 테스트 코드** — 실제 제공기관 호출 성공을 의미하지 않음.

- 공통 — Dataset 미지원·중복 선택 거부, 명령 조건과 원본 바이트 복사, 현재 건수와 후속 목록 분리.
- aT — 단일일·페이지 조건, 인증키 특수문자, 기관 오류, 페이지 번호·크기·예상 건수 불일치, 정상 0건과 마지막 페이지.
- KMI — 작업·날짜 변환, 빈 배열과 잘못된 구조, null 행과 null 가격, 복수 행·0원 보존.
- Client — 로컬 HTTP·모의 응답으로 HTTP 오류 원본과 10 MiB 경계 확인 대상. 실인증·응답 호환성은 별도 검증 필요.

**추가 인수 조건** — aT null 행 처리 재현, KMI 인증·기간·전복 가용성 확인, 정기 실행 계획의 소매가격 제외, 원본·후속 등록 실패 시 동시 롤백 검증 필요.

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

### 2026-12-13 공공 API 수집 보완

백엔드 #6~8과 PR #11(`9d3aa8d`)·#12(`3149880`)·#13(`3cb7d2d`) 기준으로 원천별 요청·응답과 실패 계약을 정리함. 원본 저장(#9)과 정규화·검증(#10)은 후속 범위임. KMI 소매가격의 기술 지원과 MVP 사용 범위를 구분함.

# BE-ADR-003 — 빌드 및 의존성 관리

- **버전:** V1
- **상태:** 승인(Accepted)
- **결정:** 2026-10-29

## 핵심 결론

**Java 25와 Gradle 9.x Kotlin DSL을 사용함.** 로컬과 CI 모두 저장소의 Gradle Wrapper로 빌드해 실행 버전 차이를 줄임.

## 결정

- [BE-ADR-002](BE-ADR-002-런타임-및-웹-프레임워크.md)에 따라 JDK 25를 명시적으로 지정함. Mac·CI의 기준 배포판은 Amazon Corretto 25임.
- Java Toolchain은 25로 고정함. Gradle은 Java 25 실행을 지원하는 9.1 이상 9.x 중 Wrapper에 지정한 버전을 사용함.
- 단일 Gradle 프로젝트에서 `settings.gradle.kts`와 `build.gradle.kts`를 관리함. 모듈 분리는 필요할 때 검토함.
- 의존성은 Maven Central에서 가져오며 Spring Boot 플러그인과 BOM의 버전 관리를 우선함.

**구현 기준** — 백엔드 [`5b07ad5`의 빌드 설정](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/build.gradle.kts)은 Spring Boot 4.1.2, [Wrapper 설정](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/gradle/wrapper/gradle-wrapper.properties)은 Gradle 9.9.1임. 웹 요청은 Spring MVC, 외부 HTTP 호출은 RestClient, 영속성은 Spring Data JPA와 PostgreSQL을 사용함.

## 검토한 대안

| 대안 | 고려한 장점 | 주요 부담·제약 | 판단 |
|---|---|---|---|
| Maven 3.9.x | 선언형 XML과 표준 빌드 생명주기 | 설정이 길어질 수 있고 Kotlin DSL의 타입 기반 편집 지원이 없음 | 미채택 |
| Gradle 9.x + Groovy DSL | 간결한 스크립트와 풍부한 예제 | 동적 타입으로 일부 설정 오류를 실행 시점에 발견함 | 미채택 |
| **Gradle 9.x + Kotlin DSL** | 빌드 캐시, 정적 타입 검사, IDE 자동완성 | Kotlin DSL 학습과 최초 스크립트 컴파일 비용 | **채택** |
| 전역 Gradle 설치 | 개인 PC에서 실행하기 간단함 | 개발자별 설치 버전과 CI 버전이 달라질 수 있음 | 미채택 |

## 선택 근거

Kotlin DSL은 설정 오류를 편집·컴파일 단계에서 찾는 데 유리함. Wrapper는 Gradle 버전을 고정하지만 Gradle을 시작하는 JVM까지 고정하지는 않음. 따라서 **실행용 JDK와 컴파일·테스트용 Toolchain을 각각 확인함.**

## 한계와 운영 수칙

- **빌드 환경** — 시스템 기본 Java와 별개로 실행 환경의 `JAVA_HOME`에 JDK 25를 지정함. `./gradlew --version`의 실행 JVM과 Wrapper 버전을 확인함.
- **기동 전제** — [공통 설정](https://github.com/today-fish/today-fish-backend/blob/5b07ad5fc9a44836589650741e091d871dc0f4dc/src/main/resources/application.yaml)상 프로필 미지정 시 `local`이 적용됨. 전체 애플리케이션 기동에는 프로필별 DB 연결 설정과 비어 있지 않은 `AT_SERVICE_KEY`·`KMI_SERVICE_KEY`가 필요함. 정기 수집은 기본 비활성화되며 기동 성공만으로 외부 API 인증·응답을 검증할 수 없음.
- **테스트 격리** — DB를 사용하는 테스트는 실행 전 [BE-ADR-006의 환경별 기준](BE-ADR-006-스키마-변경-및-백업.md#개발-단계)에 따라 대상 DB를 확인함. 개발 DB 접근이나 실제 외부 호출을 배제할 수 없으면 해당 테스트와 이를 포함한 전체 빌드를 보류함.
- **의존성 변경** — 라이브러리 패치와 JDK·Gradle 변경을 구분함. 충돌 시 `dependencies`와 `dependencyInsight`로 실제 선택된 버전을 확인함.
- **CI 목표** — GitHub Actions에서 컴파일, 정적 검사(도입 시), 테스트, `bootJar` 생성 및 산출물 검증을 수행하는 것이 목표임. 기준 커밋에서 CI 실행·통과는 확인되지 않음.

**결정 근거** — [프로젝트 기반 #2](https://github.com/today-fish/today-fish-backend/issues/2)와 [개발 DB 구성 #3](https://github.com/today-fish/today-fish-backend/issues/3)의 [초기 환경 구성 커밋](https://github.com/today-fish/today-fish-backend/commit/9073015f564814b58cc3e9c22171f455885fac77)을 바탕으로 실행 전제와 검증 범위를 구체화함.

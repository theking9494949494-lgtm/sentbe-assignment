---
name: project-conventions
description: Compliance Gateway 프로젝트(/Users/ihyeonmin/project/sentbe-assignment, base package com.sentbe.compliance)에서 Java/Spring 코드를 작성·수정·리팩토링할 때 반드시 사용. 본 프로젝트 전용 컨벤션 — 패키지 구조(interfaces/application/domain/infrastructure/global), DTO 6종(Request/Command/Query/Result/View/Response, 모두 record), CQRS-lite, 낙관적 락 + @Retryable, ArchUnit 룰 — 을 강제 적용한다. Controller, Service, Entity, Repository, DTO, JUnit 테스트를 신규 추가하거나 변경할 때, 패키지 위치를 결정할 때 매번 트리거되어야 한다.
---

# Compliance Gateway 컨벤션 (작동 모드)

본 스킬은 모든 코드 작업에서 컨벤션을 강제한다. **자세한 사유·코드 예시·ArchUnit 룰 코드는 `references/CONVENTIONS.md` 참조** — 본 SKILL.md는 LLM 작동 매트릭스만 담는다.

평가 가중치(상태 일관성 + 아키텍처 + API 설계)가 컨벤션 일관성에 직결되므로, 룰 위반은 점수 손해로 직결된다.

---

## 1. 프로젝트 메타

| 항목 | 값 |
|---|---|
| JDK | Java 21 |
| 프레임워크 | Spring Boot 3.5.x |
| 빌드 | Gradle Kotlin DSL, 단일 모듈 |
| `rootProject.name` | `compliance-gateway` |
| base package | `com.sentbe.compliance` |
| DB | PostgreSQL |

## 2. 기술 스택

**런타임**: Spring Web (MVC, 동기), Spring Data JPA + Hibernate, Spring Validation, PostgreSQL, Lombok (DTO에는 사용 X — record 강제).

**테스트**: JUnit 5 + AssertJ, ArchUnit.

**금지**: WebFlux / RestTemplate / WebClient / Kafka / RabbitMQ / Spring Statemachine. 외부 호출은 RestClient, 이벤트는 in-process Spring `ApplicationEventPublisher` + `@TransactionalEventListener(AFTER_COMMIT)`만.

## 3. 패키지 구조

```
com.sentbe.compliance
├── interfaces/                # Controller + Request/Response DTO
├── application/               # Service + Command/Query/Result/View + 도메인 이벤트
├── domain/                    # Entity + Repository(I/F) + 도메인 타입
├── infrastructure/            # 외부 시스템 연동, 도메인 인터페이스 구현
└── global/                    # 공통 (config, error, logging, util)
```

**의존 방향 (단방향, 절대 룰)**:
- `interfaces → application → domain` 단방향
- `infrastructure → domain` 인터페이스 구현 (의존 역전)
- `global`은 어디서든 사용 가능

## 4. DTO 컨벤션 (CQRS-lite)

**두 갈래 변환 흐름**:
```
쓰기:  Request → Command → Entity     → Result → Response
읽기:  Request → Query   → Repository → View   → Response
```

| DTO | 위치 | 역할 |
|---|---|---|
| `Request` | `interfaces/<도메인>/dto/request/` | HTTP 입력 (Bean Validation) |
| `Command` | `application/<도메인>/dto/command/` | 쓰기 의도 |
| `Query` | `application/<도메인>/dto/query/` | 읽기 의도, 페이징/필터 |
| `Result` | `application/<도메인>/dto/result/` | 쓰기 결과 (변경 증거) |
| `View` | `application/<도메인>/dto/view/` | 읽기 결과 (조회 스냅샷) |
| `Response` | `interfaces/<도메인>/dto/response/` | HTTP 응답 |

**고정 룰**:
- 모든 DTO는 Java `record` + 불변 (Lombok `@Value`/`@Data` 금지)
- Service는 분리하지 않음 (한 클래스가 Command/Query 둘 다)
- Result와 View는 절대 섞지 않음

## 5. 핵심 결정사항 (Q1~Q3)

- **Q1**: 모든 GET 엔드포인트는 Query 객체로 받음. 단일 ID 조회도.
- **Q2**: Result는 변경 증거만 (id/status/createdAt 등). 풀 객체 X.
- **Q3**: `@DisplayName` 한글 + 메서드명 영어 카멜케이스.

## 6. 동시성 정책

상태 일관성의 핵심. 4단 방어:

1. **낙관적 락** — 상태 전이 엔티티에 `@Version Long version`
2. **재시도** — `@Retryable(value = OptimisticLockingFailureException.class, maxAttempts = 3, backoff = @Backoff(delay = 50))`
3. **도메인 메서드 가드** — 상태 전이 메서드 안에서 현재 상태 검사. 최종 상태에서 전이 시도 시 예외.
4. **트랜잭션 경계** — 외부 HTTP 호출은 DB 트랜잭션 밖에서 실행 (락 보유 시간 폭발 방지)

`@Transactional` 메서드를 같은 클래스에서 self-invocation으로 호출 금지 — Spring AOP 프록시 미적용.

## 7. 에러·로깅·문서

- `GlobalExceptionHandler` → RFC 7807 (Problem Details) 형식 통일
- 로깅: SLF4J + Logback. MDC `correlationId` 주입
- API 문서: springdoc-openapi → `/swagger-ui.html`

## 8. 테스트

- `src/test/java/com/sentbe/compliance/...` (main 패키지 미러링)
- Fixture: `src/test/java/com/sentbe/compliance/fixture/`
- ArchitectureTest 별 클래스 (8개 룰)

## 9. ArchUnit 룰 (필수)

`src/test/java/com/sentbe/compliance/ArchitectureTest.java`에 작성:
- 의존 방향 단방향 (`layeredArchitecture`)
- `@Entity`는 `..domain..`에만
- `@RestController`는 `..interfaces..`에만
- `*Command`/`*Query`/`*Result`/`*View`는 정의된 dto 패키지에만
- `application/dto/**` 모두 record

코드는 `references/CONVENTIONS.md` §10 참조.

## 10. 작동 절차

1. **작업 파일 패키지 위치 결정** — 섹션 3 참조. 의도 모호 시 사용자 확인.
2. **DTO 작성** — 6종 중 명확히 + record + Result/View 분리 + GET은 Query 객체.
3. **의존 방향 검증** — import 라인 검사. 위반 시 거부.
4. **엔티티 작성** — `BaseEntity` 상속 + `@Version Long version` + 도메인 가드 메서드 + setter 미노출.
5. **외부 호출 코드** — Resilience4j 어노테이션 부착 + DB 트랜잭션 밖 호출 + self-invocation 회피.
6. **테스트 작성** — `@DisplayName` 한글 + 메서드명 영어 카멜.

## 11. 거부 규칙

| # | 위반 | 사유 |
|---|---|---|
| 1 | `domain` → `infrastructure` 임포트 | 의존 방향 단방향 위반 |
| 2 | `application` → `interfaces` 임포트 | 의존 방향 단방향 위반 |
| 3 | DTO를 `class`로 작성 | record 강제 위반 |
| 4 | Result에 풀 엔티티/객체 포함 | Q2 위반 |
| 5 | GET이 raw param 받음 | Q1 위반 |
| 6 | Service 분리 (`*CommandService`/`*QueryService`) | CQRS-lite는 DTO만 분리 |
| 7 | `@Entity`가 application 또는 interfaces 패키지 | 도메인 위치 위반 |
| 8 | `*Command`/`*Query`/`*Result`/`*View`가 정의 패키지 밖 | 명명/위치 위반 |
| 9 | 테스트 메서드명 한글 | Q3 위반 |
| 10 | Lombok `@Value`/`@Data`로 DTO | record 강제 위반 |
| 11 | RestTemplate/WebClient 사용 | RestClient 강제 |
| 12 | Kafka/RabbitMQ 외부 MQ 도입 | in-process 이벤트만 |
| 13 | Spring Statemachine 사용 | 직접 구현 |
| 14 | DB 트랜잭션 안 외부 HTTP 호출 | 락 보유 시간 폭발 |
| 15 | 비동기·리액티브 (WebFlux) 사용 | Spring Web MVC 동기 강제 |
| 16 | `@Transactional` 메서드 self-invocation | Spring AOP 미적용 |

## 12. 좋은 예 vs 나쁜 예

자세한 코드는 `references/CONVENTIONS.md` §11 참조. 핵심 패턴:
- DTO는 `record` (e.g. `public record Create<도메인>Command(...)`)
- GET 핸들러는 Query 객체 (`get(Get<도메인>Query query)`)
- Result는 최소 정보만 (`<도메인>CreatedResult(id, status, createdAt)`)
- Service 단일 클래스에 read/write 메서드 모두

## 13. 주석 정책

디폴트 주석 X. 코드/이름/구조가 표현하는 WHAT은 다시 적지 않음.

**유지**: 긴 설정 파일(`application.yaml`, `build.gradle.kts`)의 분류 헤더, 비자명한 WHY 한 줄.

**제거**: WHAT 설명, 외부 문서 라인 인용, 자체 문서 참조, 컨벤션 룰 인용, PR/이슈 번호.

## 14. 메모

- **사람용 풀 본문**: `references/CONVENTIONS.md` — 룰의 자세한 사유, 좋은/나쁜 예 코드, ArchUnit 룰 코드. 본 SKILL.md와 단일 진실 공유 — 룰 변경 시 두 곳 함께 갱신.
- 본 컨벤션과 충돌하는 사용자 요청 시 즉시 사유 설명 후 사용자 결정 요청 — 절대 임의 우회 금지.

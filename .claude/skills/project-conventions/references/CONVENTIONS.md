# Compliance Gateway 코드 컨벤션

본 프로젝트의 일관성을 위해 적용하는 컨벤션을 정리한다. 평가 가중치(상태 일관성 + 아키텍처 + API 설계)가 컨벤션 일관성에 직결되므로, 모든 코드는 본 문서의 룰을 따른다.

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

---

## 2. 기술 스택

### 런타임
- **Spring Web (MVC, 동기)** — 비동기·리액티브(WebFlux) 사용 금지
- **Spring Data JPA + Hibernate**
- **Spring Validation** (`spring-boot-starter-validation`)
- **PostgreSQL**
- **RestClient (Spring 6.1+)** — 외부 호출 시. RestTemplate / WebClient 사용 금지
- **Spring `ApplicationEventPublisher` + `@TransactionalEventListener(AFTER_COMMIT)`** — in-process 이벤트. Kafka / RabbitMQ 외부 MQ 사용 금지
- **Lombok** — DTO에는 사용 금지 (record 강제)

### 테스트
- JUnit 5 + AssertJ
- ArchUnit (`testImplementation("com.tngtech.archunit:archunit-junit5:1.3.0")`)

### 금지
- WebFlux / 리액티브
- RestTemplate / WebClient
- Kafka / RabbitMQ / 외부 MQ
- Spring Statemachine — 직접 구현

---

## 3. 동시성 정책

상태 일관성의 핵심. 4단 방어 사용:

1. **낙관적 락** — 상태 전이 엔티티에 `@Version Long version`
2. **재시도** — 충돌 시 `@Retryable(value = OptimisticLockingFailureException.class, maxAttempts = 3, backoff = @Backoff(delay = 50))`
3. **도메인 메서드 가드** — 상태 전이 메서드 안에서 현재 상태 검사. 최종 상태에서 전이 시도 시 예외 — 락 외 2차 방어선
4. **트랜잭션 경계** — 외부 HTTP 호출은 **DB 트랜잭션 밖**에서 실행. 트랜잭션 안에서 호출하면 락 보유 시간 = HTTP 응답 시간이 되어 커넥션 풀 고갈 / tail latency 폭발

`@Transactional` 메서드는 같은 클래스에서 self-invocation으로 호출하지 않는다 — Spring AOP 프록시 미적용. 별 빈으로 분리 또는 `TransactionTemplate`.

---

## 4. 패키지 구조

```
com.sentbe.compliance
├── interfaces/                # Controller + Request/Response DTO
│   └── <도메인>/
├── application/               # Service + Command/Query/Result/View + 도메인 이벤트
│   └── <도메인>/
│       ├── <도메인>Service.java        # 쓰기/읽기 통합 (CQRS-lite)
│       ├── dto/command/
│       ├── dto/query/
│       ├── dto/result/
│       ├── dto/view/
│       └── event/
├── domain/                    # Entity + Repository(I/F) + 도메인 타입(enum)
│   ├── common/                # BaseEntity (createdAt, updatedAt)
│   └── <도메인>/
│       ├── <Aggregate>.java
│       ├── <Aggregate>Repository.java
│       └── type/
├── infrastructure/            # 외부 시스템 연동, 도메인 인터페이스 구현
│   ├── security/
│   ├── jwt/
│   └── ...
└── global/
    ├── config/
    ├── error/                 # GlobalExceptionHandler (RFC 7807)
    ├── logging/               # CorrelationIdFilter
    └── util/
```

### 의존 방향 (절대 룰)
- `interfaces → application → domain` 단방향
- `infrastructure → domain` 인터페이스 구현 (의존 역전)
- `global`은 어디서든 사용 가능

이 방향이 무너지면 도메인이 외부 시스템에 끌려다니게 되고, 외부 시스템 추가/교체 시 도메인을 건드려야 한다.

---

## 5. DTO 컨벤션 (CQRS-lite)

### 두 갈래 변환 흐름

```
쓰기:  Request → Command → Entity     → Result → Response
읽기:  Request → Query   → Repository → View   → Response
```

서비스는 한 클래스로 통합하되 **DTO 의도만 분리**한다. 진짜 CQRS의 클래스 폭발 없이 의도 표현만 챙긴다.

### 6종 정의

| DTO | 위치 | 역할 |
|---|---|---|
| `Request` | `interfaces/<도메인>/dto/request/` | HTTP 입력 (Bean Validation 부착) |
| `Command` | `application/<도메인>/dto/command/` | 쓰기 의도, 도메인어로 |
| `Query` | `application/<도메인>/dto/query/` | 읽기 의도, 페이징/필터 |
| `Result` | `application/<도메인>/dto/result/` | 쓰기 결과 (변경 증거) |
| `View` | `application/<도메인>/dto/view/` | 읽기 결과 (조회 스냅샷) |
| `Response` | `interfaces/<도메인>/dto/response/` | HTTP 응답 모양 |

### 고정 룰

- 모든 DTO는 Java `record` + 불변 (Lombok `@Value`/`@Data` 금지)
- Service는 분리하지 않음 (한 클래스가 Command/Query 둘 다)
- Result와 View 절대 섞지 않음 — 같은 정보라도 쓰기 후/조회 시 다른 클래스
- 테스트 패키지도 `dto/command|query|result|view` 미러링

---

## 6. 핵심 결정사항 (Q1~Q3)

### Q1 — 모든 GET 엔드포인트는 Query 객체로 받는다

단일 ID 조회도 Query 객체로 통일. 일관성이 평가 점수에 직결.

```java
public record Get<도메인>Query(Long <도메인>Id) {}
public record List<도메인>sQuery(<Status> status, int page, int size) {}
```

Controller는 `@PathVariable Long id`를 받아 `new Get<도메인>Query(id)`로 변환 후 Service에 넘긴다.

### Q2 — Result는 최소 정보

쓰기 응답(Result)에는 변경 증거만:
- `id`, `status`, `createdAt`/`updatedAt`
- 식별용 한 필드 (`name` 같은) 정도까지 OK

풀 객체나 컬렉션을 Result에 넣으면 거부 — 클라가 풀 정보를 원하면 GET 호출. View는 풀 정보 노출 OK.

### Q3 — 테스트 메서드 네이밍

`@DisplayName` 한글 서술형 + 메서드명 영어 카멜케이스.

```java
@Test
@DisplayName("주문 생성 시 상태는 PENDING으로 시작한다")
void createOrder_initialStatusIsPending() { ... }
```

- `@DisplayName`: 한글, "~할 때 ~한다" 형식
- 메서드명: 영어 카멜케이스. 메서드명을 한글로 적으면 거부 (빌드/리포트 깨짐)

---

## 7. 에러 / 로깅 / 문서

- **`GlobalExceptionHandler`** → RFC 7807 (Problem Details) 형식 통일. 모든 4xx/5xx 응답이 동일 모양.
- **로깅**: SLF4J + Logback. MDC에 `correlationId` 주입, 모든 로그 자동 부착.
- **API 문서**: springdoc-openapi → `/swagger-ui.html`. Controller 메서드에 `@Operation`, `@ApiResponse`.
- **README 필수 섹션**: 실행 방법 / 아키텍처 / 의사결정 근거 / AI 활용 내역.

---

## 8. 테스트

- 디렉토리: `src/test/java/com/sentbe/compliance/...` — main 패키지 미러링
- Fixture: `src/test/java/com/sentbe/compliance/fixture/` — `<Aggregate>Fixture` 등
- 단위 테스트: `domain` 메서드, `application` 서비스
- 통합 테스트: Testcontainers PostgreSQL — 동시성·일관성 핵심 시나리오 포함
- ArchUnit 테스트는 별 클래스(`ArchitectureTest`)

---

## 9. 주석 정책

### 기본 원칙
디폴트는 주석을 쓰지 않는다. 코드/이름/구조가 표현하는 WHAT은 주석으로 다시 적지 않는다.

### 유지 대상
- 긴 설정 파일(`application.yaml`, `build.gradle.kts`)의 섹션 분류 헤더 — 가독성
- 비자명한 WHY 한 줄 — 왜 이 의존성·설정인지가 이름·구조로 드러나지 않을 때

### 제거 대상
- WHAT 설명 (코드가 이미 표현)
- 외부 문서 라인 인용 — 문서 변경 시 stale
- 자체 문서 참조 (`CONVENTIONS.md 섹션 X 참조`) — 중복
- 컨벤션 룰 인용 (`// 거부 규칙 #X`)
- PR/이슈 번호, 작업 컨텍스트 — PR 설명에 속함

도메인 사실은 enum/타입 정의 자체로 표현하고, 별도 인용 주석을 코드에 박지 않는다.

---

## 10. ArchUnit 룰

`src/test/java/com/sentbe/compliance/ArchitectureTest.java`에 다음 룰을 작성한다. ArchUnit이 `gradle test`에서 자동 검증되므로 빌드 통과 = 룰 통과 보장.

```java
@AnalyzeClasses(packages = "com.sentbe.compliance")
class ArchitectureTest {

    @ArchTest
    static final ArchRule layeredArchitecture = layeredArchitecture()
        .consideringAllDependencies()
        .layer("Interfaces").definedBy("..interfaces..")
        .layer("Application").definedBy("..application..")
        .layer("Domain").definedBy("..domain..")
        .layer("Infrastructure").definedBy("..infrastructure..")
        .whereLayer("Interfaces").mayNotBeAccessedByAnyLayer()
        .whereLayer("Application").mayOnlyBeAccessedByLayers("Interfaces", "Infrastructure")
        .whereLayer("Domain").mayOnlyBeAccessedByLayers("Interfaces", "Application", "Infrastructure");

    @ArchTest
    static final ArchRule entitiesAreInDomain = classes()
        .that().areAnnotatedWith(jakarta.persistence.Entity.class)
        .should().resideInAPackage("..domain..");

    @ArchTest
    static final ArchRule restControllersAreInInterfaces = classes()
        .that().areAnnotatedWith(org.springframework.web.bind.annotation.RestController.class)
        .should().resideInAPackage("..interfaces..");

    @ArchTest
    static final ArchRule commandsAreInDtoCommand = classes()
        .that().haveSimpleNameEndingWith("Command")
        .and().resideInAPackage("..application..")
        .should().resideInAPackage("..application..dto.command..");

    @ArchTest
    static final ArchRule queriesAreInDtoQuery = classes()
        .that().haveSimpleNameEndingWith("Query")
        .and().resideInAPackage("..application..")
        .should().resideInAPackage("..application..dto.query..");

    @ArchTest
    static final ArchRule resultsAreInDtoResult = classes()
        .that().haveSimpleNameEndingWith("Result")
        .and().resideInAPackage("..application..")
        .should().resideInAPackage("..application..dto.result..");

    @ArchTest
    static final ArchRule viewsAreInDtoView = classes()
        .that().haveSimpleNameEndingWith("View")
        .and().resideInAPackage("..application..")
        .should().resideInAPackage("..application..dto.view..");

    @ArchTest
    static final ArchRule dtosAreRecords = classes()
        .that().resideInAPackage("..application..dto..")
        .should().beRecords();
}
```

---

## 11. 좋은 예 vs 나쁜 예

도메인 명은 일반화 예시(`Order`)로 표현. 본 프로젝트 도메인 적용 시 도메인 명만 교체.

### 좋은 예 (수용)

```java
// interfaces/order/dto/request/CreateOrderRequest.java
public record CreateOrderRequest(
    @NotNull @Valid CustomerPayload customer,
    @NotNull List<@Valid OrderItemPayload> items,
    String notes
) {}

// application/order/dto/command/CreateOrderCommand.java
public record CreateOrderCommand(
    Long customerId,
    List<OrderItemSpec> items,
    String notes
) {}

// application/order/dto/result/OrderCreatedResult.java
public record OrderCreatedResult(
    Long id,
    OrderStatus status,
    String customerName,
    Instant createdAt
) {}

// application/order/dto/query/GetOrderQuery.java
public record GetOrderQuery(Long orderId) {}

// application/order/dto/view/OrderDetailView.java
public record OrderDetailView(
    Long id,
    OrderStatus status,
    CustomerView customer,                // 풀 정보 OK (View)
    List<OrderItemView> items,
    BigDecimal totalAmount,
    Instant createdAt,
    Instant updatedAt
) {}

// application/order/OrderService.java
@Service
@RequiredArgsConstructor
public class OrderService {
    public OrderCreatedResult create(CreateOrderCommand command) { ... }
    public OrderDetailView get(GetOrderQuery query) { ... }
    public Page<OrderListView> list(ListOrdersQuery query) { ... }
}

// interfaces/order/OrderController.java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    @GetMapping("/{id}")
    public OrderDetailResponse get(@PathVariable Long id) {
        var view = service.get(new GetOrderQuery(id));
        return OrderDetailResponse.from(view);
    }
}
```

### 나쁜 예 (수용 불가)

```java
// 거부: DTO에 Lombok @Value
@Value
public class CreateOrderCommand { ... }

// 거부: GET이 raw param 받음
public OrderDetailView get(Long id) { ... }

// 거부: Result에 풀 customer 객체
public record OrderCreatedResult(
    Long id,
    Customer customer,                    // 풀 객체 (customerName 한 필드만 OK)
    List<OrderItem> items,                // 풀 items도 거부
    OrderStatus status,
    Instant createdAt
) {}

// 거부: Service 분리
public class OrderCommandService { ... }
public class OrderQueryService { ... }

// 거부: domain에서 infrastructure 임포트
package com.sentbe.compliance.domain.order;
import com.sentbe.compliance.infrastructure.payment.PaymentClient;  // 의존 방향 위반

// 거부: 테스트 메서드명 한글
@Test
@DisplayName("주문 생성 시 상태는 PENDING으로 시작한다")
void 주문_생성_시_상태는_PENDING으로_시작한다() { ... }   // 메서드명은 영어 카멜케이스
```

---

## 12. 금지 사항 요약

| # | 금지 사항 | 근거 |
|---|---|---|
| 1 | `domain` → `infrastructure` 임포트 | 의존 방향 단방향 위반 |
| 2 | `application` → `interfaces` 임포트 | 의존 방향 단방향 위반 |
| 3 | DTO를 `class`로 작성 (record 아님) | 불변 강제 룰 위반 |
| 4 | Result에 풀 객체/컬렉션 포함 | Q2 위반 |
| 5 | GET 엔드포인트가 raw param 받음 | Q1 위반 |
| 6 | Service 분리 (`*CommandService`/`*QueryService`) | CQRS-lite는 DTO만 분리 |
| 7 | `@Entity`가 application 또는 interfaces 패키지 | 도메인 위치 위반 |
| 8 | `*Command`/`*Query`/`*Result`/`*View`가 정의 dto 패키지 밖 | 명명/위치 위반 |
| 9 | 테스트 메서드명 한글 | Q3 위반 |
| 10 | Lombok `@Value`/`@Data`로 DTO | record 강제 위반 |
| 11 | RestTemplate/WebClient 사용 | RestClient 강제 |
| 12 | Kafka/RabbitMQ 외부 MQ | in-process 이벤트만 |
| 13 | Spring Statemachine | 직접 구현 |
| 14 | DB 트랜잭션 안 외부 HTTP 호출 | 락 보유 시간 폭발 |
| 15 | 비동기·리액티브 (WebFlux) | Spring Web MVC 동기 강제 |
| 16 | `@Transactional` 메서드 self-invocation | Spring AOP 프록시 미적용 |

---

## 13. AI 활용 내역

본 컨벤션은 Claude Code(claude-opus-4-7)와의 협업으로 도출되었다. 자세한 AI 활용 내역은 README의 해당 섹션 참조. 프로젝트 작업 중 컨벤션 준수를 위해 두 개의 Claude Code 스킬을 운영한다:

- `project-conventions` — 코드 작성 시 본 컨벤션 강제 적용 (작동 모드)
- `project-lint` — 변경 파일을 본 컨벤션 체크리스트로 검증 (검증 모드)

스킬 정의는 `.claude/skills/` 아래에 있으며, 본 컨벤션과 1:1 sync 유지.

---
name: project-lint
description: Compliance Gateway 프로젝트(/Users/ihyeonmin/project/sentbe-assignment)에서 변경된 파일의 컨벤션 준수 여부를 점검하는 린트 스킬. 컨벤션 검증, lint, 코드 점검, 룰 위반 확인, 커밋/푸시 직전 검증을 요청할 때 반드시 사용. "lint", "검증해줘", "체크해줘", "컨벤션 점검", "린트 돌려줘", "위반 있나 봐줘" 같은 키워드가 본 프로젝트 컨텍스트에서 등장하면 자동 트리거. 코드를 작성하지 않고 검증과 수정 제안만 수행한다 — 코드 작성은 자매 스킬 project-conventions가 담당. git status 기반으로 변경 파일을 자동 수집하고, 18개 룰 체크리스트를 적용해 severity별로 보고한다.
---

# Compliance Gateway 컨벤션 린트 (검증 모드)

이 스킬은 본 프로젝트의 변경 파일을 컨벤션 체크리스트로 점검하고 위반을 보고한다. **코드를 작성하지 않으며 오직 검증·제안만 수행**한다 — 실제 코드 작성·수정은 자매 스킬 `project-conventions`(작동 모드)가 담당.

평가 가중치(상태 일관성 30점 + 아키텍처 25점 + API 25점)가 컨벤션 일관성에 직결되므로, 위반은 즉시 수정하는 것이 점수상 유리하다. 사용자에게 위반과 수정 제안을 명확히 전달하는 것이 본 스킬의 핵심 가치.

---

## 명령 모드 (args로 분기)

| args | 동작 |
|---|---|
| (없음) 또는 `verify` | `git status --porcelain`로 modified + untracked 파일 수집 (.gitignore 자연 제외) |
| `verify staged` | `git diff --staged --name-only`로 스테이지된 파일만 |
| `verify <경로>` | 지정된 파일 또는 디렉토리 (디렉토리는 재귀) |
| `verify all` | `src/main/java`와 `src/test/java` 아래 모든 `.java` 파일 |
| 위 + `--fix` | 단순·명확한 위반은 사용자 확인 후 자동 수정. 의미적 위반은 자동 수정 안 함 |

검증 대상은 `.java` 파일만 — `build.gradle.kts`, `application.yml`, `Dockerfile` 등은 별도 절차(현재 미구현, info로만 안내).

---

## 작동 절차

### Step 1 — 룰 본문 로드 (필수)

다음 두 파일을 반드시 먼저 읽는다. 이 둘이 룰의 진실의 원천이며, 본 스킬의 18개 체크리스트는 그 요약이다.

1. `/Users/ihyeonmin/project/sentbe-assignment/.claude/skills/project-conventions/SKILL.md` — 컨벤션 본문 (각 룰의 상세 사유와 좋은/나쁜 예)
2. `/Users/ihyeonmin/project/sentbe-assignment/internal_product_tech/ASSIGNMENT_BRIEF.md` — 도메인 모델 (5상태, 2솔루션, 라우팅 비율 등)

두 문서 간 충돌이 있으면 작동 스킬 SKILL.md가 우선. brief는 도메인 사실의 출처.

### Step 2 — 검증 대상 파일 수집

명령 모드에 따라 파일 목록을 만든다.

- 기본 모드는 `git status --porcelain` 결과를 파싱해 `M` (modified), `??` (untracked), `A` (added), `R` (renamed) 항목 수집
- 스테이지 모드는 `git diff --staged --name-only` 결과
- 경로 인자가 디렉토리면 재귀로 `.java` 검색
- 결과가 비면 다음 메시지 출력 후 종료:
  > "검증할 변경 파일이 없습니다. (모드: <모드명>)"

git이 없는 디렉토리에서 호출되면 git 의존 모드(verify / verify staged)는 동작하지 않음을 안내하고 `verify <경로>` / `verify all`만 가능하다고 답한다.

### Step 3 — 각 파일을 18개 룰로 분석

아래 체크리스트를 한 파일씩 적용한다. 룰 위반 발견 시 (파일경로, 라인, 룰번호, 위반 패턴, 수정 제안) 구조로 기록.

판단이 모호한 룰(예: 룰 #13 self-invocation은 호출 그래프 분석이 필요)은 best-effort 검출 + 의심 시 warn으로 표시.

### Step 4 — 보고서 출력

아래 "보고 형식" 섹션의 markdown 템플릿대로 출력. 위반이 0개여도 동일 형식 사용.

### Step 5 — 자동 수정 (`--fix` 인자가 있을 때만)

단순·명확한 위반만 후보:
- DTO 선언이 `class`이고 필드가 단순할 때 → `record`로 변환
- 명백히 잘못된 import 라인 제거 (예: `domain` 클래스가 `com.sentbe.compliance.infrastructure.*` 임포트한 경우 — 사용자가 어떻게 의존을 풀지 결정해야 하므로 자동 변환은 안 함, **제안만**)

의미적 위반은 자동 수정 금지:
- Result에 풀 객체 포함 → 어떤 필드를 빼야 할지 도메인 판단 필요
- 의존 방향 위반 → 인터페이스 추출 등 설계 결정 필요
- self-invocation → 빈 분리는 아키텍처 결정

자동 수정 적용 시 항상 사용자 확인:
> "다음 N개 위반을 자동 수정합니다. 적용할까요? (y/N)"

---

## 18개 체크리스트

각 룰의 자세한 사유·좋은 예·나쁜 예는 작동 스킬 SKILL.md 섹션 11(거부 규칙)과 섹션 12(좋은/나쁜 예) 참조. 본 표는 검출 기준만 짧게 박아둔다.

| # | 룰 | severity | 검출 방법 |
|---|---|---|---|
| 1 | 패키지 위치가 4-layer(`interfaces`/`application`/`domain`/`infrastructure`/`global`) 중 하나 | error | 패키지 선언 검사 |
| 2 | 의존 방향 위반 — `domain`이 `infrastructure` 임포트, `application`이 `interfaces` 임포트 | error | import 라인 검사 |
| 3 | `application/dto/**` 클래스가 `record`여야 함 (`class` 또는 Lombok `@Value`/`@Data` 금지) | error | 클래스 선언 검사 |
| 4 | `Command`/`Query`/`Result`/`View`가 정의된 dto 패키지(`dto/command`,`dto/query`,`dto/result`,`dto/view`)에 위치 | error | 명명 + 패키지 매칭 |
| 5 | `*Command`/`*Query`/`*Result`/`*View` 명명 가진 클래스가 정의 패키지 밖에 존재 | error | 글로벌 명명 매칭 |
| 6 | `@Entity`는 `..domain..` 패키지에만 | error | 어노테이션 + 패키지 |
| 7 | `@RestController`는 `..interfaces..` 패키지에만 | error | 어노테이션 + 패키지 |
| 8 | `@GetMapping` 핸들러가 raw param 받지 않고 `Query` 객체를 받음 (Q1) | error | 핸들러 시그니처 검사 |
| 9 | `Result` 클래스에 풀 엔티티/풀 subject 객체가 들어 있음 (Q2 위반) | error | 필드 타입 검사 (엔티티/도메인 객체 포함 여부) |
| 10 | Service 분리(`*CommandService`/`*QueryService`) 시도 | error | 클래스명 검사 |
| 11 | 상태 전이 엔티티에 `@Version Long version` 누락 | error | `@Entity` + `@Version` 매칭 |
| 12 | 엔티티가 `BaseEntity` 상속 | warn | 상속 체인 |
| 13 | `@Transactional` 메서드가 같은 클래스에서 self-invocation으로 호출됨 | error | 메서드 호출 그래프 (best-effort) |
| 14 | 외부 HTTP 호출(`RestClient`)이 `@Transactional` 메서드 안 | error | 호출 + 트랜잭션 컨텍스트 |
| 15 | 테스트 메서드명이 한글 — 메서드명은 영어 카멜, 한글은 `@DisplayName`에만 (Q3) | error | `@Test` 메서드명 검사 |
| 16 | 금지 라이브러리 import: `RestTemplate`, `WebClient`, `KafkaTemplate`, `org.springframework.amqp.*`, `spring-statemachine`, `WebFlux` | error | import 라인 검사 |
| 17 | DTO에 Lombok `@Value` / `@Data` | error | 어노테이션 검사 |

---

## 보고 형식

매번 다음 형식으로 출력. 위반이 0개여도 동일 형식.

```
## 컨벤션 검증 결과

**검증 모드**: <verify | verify staged | verify <경로> | verify all> [+ --fix]
**대상 파일**: N개
**위반 발견**: M개 (error X / warn Y)

---

### Errors (수정 필수)

#### `<파일 상대경로>:<라인>`
- **룰 #<번호> — <짧은 이름>**
- **위반**: <구체 인용 또는 발견 패턴>
- **사유**: <1줄, "왜 이 룰인가">
- **수정 제안**: <구체 코드 변경 예 또는 명령>

#### `<다음 파일>:<라인>` ...

---

### Warnings (검토 권장)

(같은 형식)

---

### Info

(별 메모. 예: build.gradle.kts에 ArchUnit 의존성 누락, application.yml에 Resilience4j 설정 없음 등 — 본 검증 범위 밖이지만 알릴 가치 있는 사항)

---

### 통과한 파일

- ✓ `<파일경로>` (모든 룰 통과)
- ✓ `<파일경로>` ...

(통과 파일이 5개 초과이면 "N개 통과" 한 줄로 요약하고 상위 5개만 명시)
```

위반이 0개일 때:
```
## 컨벤션 검증 결과

**검증 모드**: <모드>
**대상 파일**: N개
**위반 발견**: 0개

✓ 모든 파일이 컨벤션을 준수합니다 (18개 룰 점검 완료).

### 통과한 파일
- ✓ ...
```

---

## 보고 톤

- 위반 사유는 짧고 명확. "왜 이 룰인가"를 1줄. 자세한 설명은 작동 스킬 SKILL.md 섹션 11/12를 참조하라고 안내.
- 수정 제안은 구체 코드 또는 명령. 모호한 "수정하세요"는 금지.
- 통과 파일도 명시 — 사용자가 무엇이 OK인지 알아야 다음 결정 가능.
- 위반 보고는 severity 순서(error → warn → info)로.
- 같은 파일에 여러 위반이 있으면 라인 번호 오름차순으로.

---

## 거부 처리

본 스킬은 룰을 임의로 우회하지 않는다.

사용자가 "이 위반은 무시해줘"라고 하면 severity별 처리:
- **warn**: 즉시 수용, "warn은 무시. 진행합니다." 한 줄
- **error**: "이 위반은 룰 #X — <사유>. 무시하면 평가 일관성/점수 손해 가능. 그래도 진행할까요?" 한 번 확인 후 사용자 결정 따름

본 컨벤션 자체에 동의하지 않는 사용자 의견(예: "GET이 raw param을 받는 게 더 자연스럽다")은 작동 스킬 SKILL.md 변경 요청으로 안내 — 검증 스킬은 컨벤션 변경의 결정권자가 아님.

---

## 한계

본 스킬은 LLM 기반 검증으로 다음 한계가 있다:

- **호출 그래프 분석은 best-effort**: 룰 #13(self-invocation)은 직접 호출만 보고 다단 위임은 놓칠 수 있음 — 의심 시 warn으로 표시
- **의미적 룰**: 룰 #9(Result에 풀 객체)는 필드 타입 명명/구조로 추정 — 모호 시 사용자 확인 권장
- **빌드 시점 검증 아님**: 진짜 정적 분석은 ArchUnit이 담당. 본 스킬은 그 사이의 의미적·재량적 영역을 메움

ArchUnit이 잡을 수 있는 룰(#1, #2, #4~#7, #11, #12, #16)은 빌드 시점에도 자동 검증되도록 본 코드 작업 시 ArchUnit 테스트 작성 필수 — 작동 스킬 SKILL.md 섹션 9 참조.

---

## 메모

- 본 스킬은 "검증과 보고"가 책임 영역. 자동 수정(`--fix`)은 단순 위반에만 신중하게 적용.
- 검증 결과를 git 커밋 메시지로 자동 작성하지 않는다 — 별도 커밋 스킬이 그 역할.
- 새 룰을 추가하려면 작동 스킬 SKILL.md 섹션 11에 먼저 추가하고, 본 스킬 18개 체크리스트에 항목 추가. 두 곳을 동시에 갱신해야 sync 유지.

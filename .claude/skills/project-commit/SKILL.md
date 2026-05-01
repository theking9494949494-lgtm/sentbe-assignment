---
name: project-commit
description: Compliance Gateway 프로젝트(/Users/ihyeonmin/project/sentbe-assignment)에서 git commit, amend, push, 푸시, 커밋 작업 시 반드시 사용. Conventional Commits 한국어 규칙(`<type>(<scope>): <한글 요약>`)을 강제하고, 검증 린트 스킬(`project-lint`)을 강제 호출해 컨벤션 위반 점검 후 커밋한다. "커밋해줘", "commit", "push", "푸시", "amend" 같은 키워드가 본 프로젝트에서 등장하면 자동 트리거. 메시지 자동 작성 + 사용자 검토 + 검증 통과 + 커밋 흐름을 표준화한다.
---

# Compliance Gateway 커밋·푸시 스킬

본 스킬은 본 프로젝트의 git commit / amend / push 작업을 컨벤션에 맞춰 수행한다. 매 커밋마다 검증 린트 스킬을 강제 호출해 컨벤션 위반을 사전 차단하고, 메시지 형식 일관성을 유지한다.

평가 항목에 **Git history 평가**가 명시되어 있으므로, 일관된 커밋 컨벤션 자체가 점수에 직결된다.

---

## 1. 커밋 메시지 컨벤션 (Conventional Commits 한국어)

### 1.1 형식

```
<type>(<scope>): <한글 요약>

<선택 본문 — 한국어, 3~5줄>
```

### 1.2 타입

| 타입 | 용도 |
|---|---|
| `feat` | 새 기능 / 도메인 추가 / API 추가 |
| `fix` | 버그 수정 |
| `refactor` | 기능 변화 없는 구조 개선 |
| `docs` | 문서 (README, 컨벤션, alignment 등) |
| `test` | 테스트 코드만 |
| `chore` | 빌드·의존성·설정 |
| `build` | 빌드 시스템 변경 |

### 1.3 스코프 (선택)

- 도메인 명: `screening`, `callback`, `admin` 등
- 영역: `infra`, `build`, `setup`, `docs`
- 도메인 무관 시 생략 가능

### 1.4 제목 룰

- 50자 이하
- 한글 요약, 명령형
- 마침표 X

### 1.5 본문 룰

- 제목과 한 줄 띄고
- 의사결정 근거 / 영향 범위 / 평가 영역 매핑
- 한국어 자연어
- 짧게 (3~5줄)

---

## 2. 작동 절차

### Step 1: 변경 확인

```
git status --short
git diff --staged    # 또는 unstaged
```

변경 내용을 분석해 어느 도메인·영역에 닿는지 식별한다 (type / scope 결정용).

### Step 2: 검증 린트 강제 호출

`project-lint` 스킬을 먼저 호출해 변경 파일을 컨벤션 체크리스트로 점검한다.

위반 발견 시:
- 사용자에게 위반 내용 보고
- 사용자 결정:
  - (a) 수정 후 다시 커밋 시도 — 권장
  - (b) 위반 무시하고 진행 — 사용자 명시 OK 시만

검증 린트가 작동하지 않거나 호출 실패해도 커밋 자체는 진행 가능 (검증은 보조). 다만 사용자에게 검증 실패를 알린다.

### Step 3: 커밋 메시지 작성

Step 1 분석 기반으로:
- type 결정 (feat / fix / refactor / docs / test / chore / build)
- scope 결정 (도메인 또는 영역, 무관 시 생략)
- 한글 요약 (50자 이하, 명령형)
- 본문 (선택): 의사결정 근거 / 영향 / 평가 영역 매핑 — 한국어 3~5줄

**AI 활용 footer 박지 않는다** (`Co-Authored-By: Claude...` 등). README에 활용 내역 기재로 충분.

### Step 4: 사용자 검토

작성한 메시지를 사용자에게 보여주고 OK 받는다.

```
다음 메시지로 커밋합니다:

  <type>(<scope>): <한글 요약>

  <본문>

진행할까요?
```

정정 의향 시 재작성.

### Step 5: Commit 또는 Amend

#### 일반 commit
```bash
git add <파일들>
git commit -m "$(cat <<'EOF'
<type>(<scope>): <한글 요약>

<본문>
EOF
)"
```

#### 메시지 갈아끼움 또는 추가 stage
```bash
git commit --amend -m "$(cat <<'EOF'
<type>(<scope>): <한글 요약>

<본문>
EOF
)"
```

`amend`는 destructive — 사용자 명시 OK 받은 경우만 진행한다. 첫 커밋 갈아끼움이나 메시지 정정 시 사용.

### Step 6: Push (사용자 명시 요청 시만)

```bash
git push
```

자동 push는 안 한다. 사용자가 "푸시해줘", "push" 명시 요청 시만.

`git push --force` / `--force-with-lease`:
- main / master 브랜치는 절대 X
- 다른 분기여도 사용자 명시 OK + 위험 인지 후 진행
- 첫 커밋 amend 후 (이미 push된 경우) force 필요 — 사용자 명시 확인

---

## 3. 안전 규칙

### 3.1 destructive 동작은 사용자 명시 OK 필수

- `git commit --amend`
- `git push --force` / `--force-with-lease`
- `git branch -D`
- `git reset --hard`

단순 `git commit`은 사용자가 메시지 검토 후 OK한 게 명시 OK 역할.

### 3.2 시크릿 자동 add 금지

다음 패턴 파일은 stage에 자동 추가하지 않고 사용자에게 경고:
- `.env`, `.env.*`
- `credentials.json`, `service-account*.json`
- `*.pem`, `*.key`
- `*-secret.*`, `*-credentials.*`

발견 시:
> "다음 파일이 시크릿 가능성: <파일 목록>. 정말 커밋에 포함할까요?"

### 3.3 hook 우회 금지

- `--no-verify`
- `--no-gpg-sign`

사용자 명시 요청 시에만. 그 경우에도 한 번 확인:
> "pre-commit hook을 우회하시려는데 정말 진행할까요? 보통 hook은 정합성 보호 도구입니다."

### 3.4 AI footer 표시 금지

`Co-Authored-By: Claude...`, `🤖 Generated with...` 같은 footer는 박지 않는다. AI 활용 내역은 README의 해당 섹션에 기재.

### 3.5 main / master 브랜치 force push 절대 금지

자동 진행 X. 사용자가 명시 요청해도 한 번 강하게 확인:
> "main / master 브랜치에 force push는 매우 위험합니다. 정말 진행할까요? 다른 방법 (revert commit 등)을 권장."

---

## 4. 좋은 메시지 예시

```
chore(setup): 프로젝트 골격 셋업

Spring Boot 3.5 + Java 21 + PostgreSQL 단일 모듈 구조.
의존성: web/jpa/postgres/validation/lombok/starter-test/archunit.
Claude Code 기반 컨벤션 강제 도구 (.claude/skills/) 동봉.
```

```
feat(screening): 검증 도메인 모델 추가

Screening 엔티티 (BaseEntity 상속, @Version 낙관적 락).
ScreeningStatus 5상태 + 도메인 가드 메서드 (applyCallback, review).
상태 일관성 30점 영역의 핵심 — 최종 상태 보호.
```

```
test(screening): 콜백 멱등성 통합 테스트
```

```
docs(alignment): 캐시 결정 추가
```

```
refactor(infra): SolutionClient 인터페이스 분리
```

```
fix(screening): 콜백 멱등성 키 누락 수정
```

---

## 5. 나쁜 메시지 예시 (거부)

| 메시지 | 거부 사유 |
|---|---|
| `update files` | type 없음, 의미 X |
| `fix bug` | scope 없음, 모호 |
| `feat: 작업 했음` | 의미 없음, 무엇을 했는지 X |
| `[FEAT] something` | 형식 X (대괄호) |
| `feat(screening): Add screening domain model.` | 영어 + 마침표 (한글, 마침표 X 룰 위반) |
| `feat: 검증 도메인 모델을 추가하고 BaseEntity 상속 + @Version 낙관적 락 + 도메인 가드 메서드까지 같이 적용` | 50자 초과 (제목에 본문 내용 다 박힘) |

---

## 6. 관련 위치

- **검증 린트 스킬**: `.claude/skills/project-lint/SKILL.md` — Step 2에서 강제 호출
- **컨벤션 본문**: `.claude/skills/project-conventions/references/CONVENTIONS.md` — 코드 컨벤션 (커밋 메시지 X)
- **README**: AI 활용 내역, 실행 방법, 아키텍처 명시. 본 스킬은 README와 별 도구.

---

## 7. 메모

- 본 스킬은 **검증 린트를 매 커밋마다 강제 호출**한다 — 이 흐름이 정합성 도구의 핵심.
- 사용자가 빠른 진행을 원해 검증 우회 의향 시 한 번 확인 후 진행.
- 첫 커밋 amend 같은 특별 상황은 명시적으로 사용자 OK 받기.
- 메시지 작성 시 평가 영역(상태 일관성·아키텍처·API 설계 등) 매핑이 가능하면 본문에 한 줄 박는다 — 의도가 평가자에게 전달됨.

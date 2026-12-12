---
role: "하네스의 agent/skill 이 권위 문서에 가정하는 frontmatter 스키마와 본문 구조 contract 의 단일 권위 — 권위 문서 본문 작성 디테일은 다루지 않음."
kind: reference
non_goals:
  - "권위 문서 본문 작성 디테일 (각 권위 문서가 직접 정의)"
  - "이식 절차 전반 (공유 하네스 SSOT 저장소의 README)"
---

# Required Docs — 하네스가 권위 문서에 기대하는 Contract

이 하네스의 agent / skill 이 권위 문서를 read·write 할 때 가정하는 **frontmatter 스키마**(공통) 와 **본문 구조 contract**(문서별) 의 단일 권위.

다른 프로젝트로 이식할 때 이 명세에 맞춰 권위 문서를 작성하면 하네스가 정상 작동한다.

## 사용 방법

- **이식자** — 각 권위 문서를 작성할 때 본 문서의 "하네스가 요구하는 본문 구조" 항목을 만족시킨다.
- **하네스 변경자** — 새 agent/skill 이 권위 문서를 참조하거나 갱신한다면 본 문서에 해당 contract 를 추가한다. 본 문서를 갱신하지 않은 채 본문 의존성을 추가하면 이식성이 깨진다.

## 판정 원칙

본 문서의 항목은 **하네스 본문이 명시적으로 요구하는 것** 만 담는다. "있으면 좋은" 수준은 포함하지 않는다 — 이식 시 과잉 의무가 되기 때문.

- **문서는 전부 선택이다.** 아래 문서가 없는 프로젝트에서는 그 문서에 기대는 단계만 건너뛴다(하네스 `README.md` 「권위 문서 부재 시 동작 (공통 계약)」). 플러그인과 루트 `CLAUDE.md` 상시 코어만 둔 프로젝트도 계약을 지킨 것이다 — 문서를 둘 때에만 아래 구조를 따른다.
- **문서별 `kind` 는 권장값이다.** 문서의 실제 성격이 다르면 프로젝트가 맞는 값을 적는다 — doc-reviewer 는 그 문서가 선언한 `kind` 와 본문을 대조하지, 이 문서의 값과 대조하지 않는다.

---

## Frontmatter 스키마

이 하네스를 도입한 프로젝트의 권위 문서들은 파일 상단에 YAML frontmatter 를 갖는다. frontmatter 는 `/qa` 스킬의 doc-reviewer 검증과 `doc-reviewer` 서브에이전트 직접 호출이 "이 문서에 있어야 할 내용이 맞는가?" 를 기계적으로 검증할 수 있도록 계약을 명시한다. 본 섹션이 그 계약(3 필드 스키마)의 단일 권위(SSOT).

### Schema

```yaml
---
role: "이 문서의 존재 이유 한 문장 — 다루지 않는 것도 명시."
kind: operational          # surface | conceptual | operational | reference (위계 아님, 병렬 카테고리)
non_goals:
  - "다른 권위 문서가 담당하는 내용 (해당 문서명 명시)"
---
```

필드 요약:

| 필드 | 형식 | 설명 |
|------|------|------|
| `role` | 자연어 한 문장 (따옴표 포함) | 이 문서의 존재 이유와 범위 |
| `kind` | 열거형 (위계가 아닌 병렬 카테고리) | 문서 성격 분류 (아래 `### kind` 참고) |
| `non_goals` | 자연어 글머리표 | 이 문서에서 다루면 침범이 되는 항목 |

### role

한 줄 자연어. "이 문서의 존재 이유 + 무엇을 다루지 않는지" 를 함께 담는다.

- 좋은 예: `"API route/service/dto 운영 규약의 단일 권위 — 비즈니스 도메인 로직 자체는 다루지 않음."`
- 안 좋은 예: `"API 관련 내용"` — 범위가 모호하고 금지 항목이 없음

### kind

이건 위계가 아닌 병렬 카테고리다. 순서에 의미 없음.

허용 값: `surface` / `conceptual` / `operational` / `reference`.

#### surface

한 화면에서 즉시 파악되는 현재 상태의 요약.

**허용**
- 메트릭·카운트·버전·상태 한 줄 요약
- 날짜·수치·라벨처럼 자주 갱신되는 값
- 다른 문서로 향하는 짧은 포인터

**금지**
- 의사결정 배경이나 원칙 서술 → `conceptual`
- 절차·규약·파일경로 목록 → `operational`
- 항목별 사양 테이블 → `reference`

**예시** — `docs/architecture.md` 의 외부 의존성 섹션 (장애 영향 범위 현황)

#### conceptual

원칙·의도·왜(why). 구현 디테일 없이 방향을 서술한다.

**허용**
- "왜 이렇게 결정했나" 서술
- 트레이드오프·가치 판단
- 추상적 비유·메타포

**금지**
- 함수명·파일경로·CLI 명령어 → `operational`
- 버전·카운트 등 수치 스냅샷 → `surface`
- 항목별 사양 나열 → `reference`

**예시** — `docs/PHILOSOPHY.md`

#### operational

어떻게 작동하나·규약. 실제로 따라야 할 절차와 경로를 담는다.

**허용**
- 함수 시그니처·파일경로·CLI 명령어
- "X 할 때는 Y 를 한다" 형태의 규칙
- 체크리스트·플로우

**금지**
- 긴 의사결정 배경 서술 → `conceptual`
- 단순 상태 스냅샷 → `surface`
- 모든 속성을 열거하는 카탈로그 → `reference`

**예시** — 영역별 `CLAUDE.md`, `docs/development.md`

#### reference

항목별 사양·카탈로그. 찾아보는(look-up) 용도.

**허용**
- 모든 속성·옵션을 열거하는 테이블
- 환경변수 목록·컴포넌트 카탈로그
- 변경 로그·이력 카탈로그 (시간순 항목 나열 — 예: GitHub Releases)
- 깊은 디테일·예외 케이스

**금지**
- "왜 이걸 선택했나" 서술 → `conceptual`
- 절차 서술 → `operational`
- 요약 스냅샷 → `surface`

**예시** — primitive 카탈로그 README, `.env.example`, 본 문서

### non_goals

이 문서에 들어오면 다른 권위 문서를 침범하는 항목을 자연어 글머리표로 나열한다. 다른 문서를 직접 가리킬 수 있고, 시간 지나도 갱신 부담이 적다.

- 좋은 예: `- "릴리스 이력 (GitHub Releases — \`gh release list\`)"` — 어디서 확인하는지 명시
- 안 좋은 예: `- "관련 없는 내용"` — 어디 권위인지 안 보임

---

## `docs/PHILOSOPHY.md`

- **kind**: `conceptual`
- **role**: 프로덕트 철학·설계 원칙
- **frontmatter**: 필수

### 하네스가 요구하는 본문 구조

- `Core Value Proposition` — 프로덕트 가치 정의의 최상위 단락. 새 기능·도메인 검토 시 정합성 판단의 출발점.
- `In Scope` — 프로젝트 범위 정의. architect 의 정합성 1차 검토 기준.
- `Out of Scope` — 의도적 미구현 명시. 신기능 제안 거절 근거.
- `Design Principles` — 설계 원칙. architect 의 의사결정 원칙 + `docs/design.md` §1 의 derive 출발점.
  - (선택) 그 안의 `SOLID` 항목 — 모듈 경계·결합 원칙(SOLID · 점진 진화 등). architect · developer · code-reviewer 가 이 이름으로 가리키며, 항목이 없는 프로젝트에서는 PHILOSOPHY 참조만 빠지고 판정은 에이전트 본문 문구로 한다.

---

## `docs/code-standards.md`

- **kind**: `operational`
- **role**: 리팩토링/코드 작성 기준 (사람 리뷰 + 에이전트 위임 공용)
- **frontmatter**: 필수

### 하네스가 요구하는 본문 구조

- **기준 항목 목록** — 코드 작성/리팩토링 시 우선할 기준 (정직한 이름 / CQS / 국소성 / 단일 추상화 레벨 / 지표 비목적 / 동작 보존 / 리뷰 가능한 diff). developer 의 구현 기준 + code-reviewer 의 유지보수성 점검 기준.

---

## `docs/development.md`

- **kind**: `operational`
- **role**: 테스트·typecheck·로컬 개발 명령어
- **frontmatter**: 선택 — 없으면 doc-reviewer 는 일반 문서로 처리 (검증 대상 아님).

### 하네스가 요구하는 본문 구조

- **테스트 명령**.
- **typecheck 명령**.
- **lint 명령**.
- **정적 검사 전수 명령** (있으면 — CI 가 전수로 돌리는 정적 검사. `/qa` · developer 가 로컬 검증에 쓰고, 없으면 스킵한다).
- **build 명령** · **의존성 설치 명령** (`/qa` 가 build 검증과 `node_modules` 부재 시 자동 설치에 쓴다).
- **DB 마이그레이션 명령** (architect 가 안전성 검토 시 참조). schema 정합성 검사의 명령 · 경로(마이그레이션 폴더 · ERD 산출물 명령)는 DB 영역 `CLAUDE.md` 가 권위.
- **로컬 실행** (앱 기동 진입점 — /pr 이 로컬 확인 안내 시 참조).
- **테스트 co-located 컨벤션** (`*.ts` 옆 `*.test.ts` 등 — code-reviewer 가 누락 점검).

### 영역별 `CLAUDE.md` 와의 관계

영역별 명령이 다른 경우 영역별 `CLAUDE.md` 가 우선 권위.

---

## `docs/design.md`

- **kind**: `conceptual`
- **role**: UI/UX 의 "왜"
- **frontmatter**: 필수
- **적용 범위**: UI 가 있는 프로젝트만. CLI / 백엔드 전용 프로젝트는 본 문서 자체를 생략해도 무방.

### 하네스가 요구하는 본문 구조

- **사용 맥락 전제** (예: 책상 우선·모바일 보조 등 — UI 결정 시 developer 가 자기 SSOT 로 참조).
- **`새 primitive 추가 신호`** 항목 — UI 결정 시 "기존 primitive 조합 우선" 판정의 권위.
- **`§X` 로 참조 가능한 섹션화** — 부분 참조 / 갱신 추적 용도.

---

## `docs/architecture.md`

- **kind**: `reference`
- **role**: Tech Stack·데이터 흐름·인증·인프라 사양
- **frontmatter**: 필수
- **적용 범위**: 백엔드 또는 풀스택 프로젝트. 정적 사이트만 가진 프로젝트는 본 문서를 단순화해도 무방.

### 하네스가 요구하는 본문 구조

- **Tech Stack** — 프로젝트의 주요 기술 스택 (framework / DB / Queue / Sandbox / Runtime 등).
- **Data Flow** — 요청 흐름. 단순 read/CUD + 비동기 큐·샌드박스 흐름이 있다면 함께 표현.
- **Auth** — 인증 방식 (단일 게이트 / OAuth / 멀티유저 등) + 인증 경계.
- **Infrastructure** — 호스팅·외부 SaaS·DB 연결 사양.

### 변경 권위

- 시스템 사양 변경 시 수동 갱신. `/release` 등 자동 갱신 대상 아님.

---

## `docs/architecture-decisions/`

결정 기록은 **Decision 하나가 파일 하나**다.

- 폴더 바로 아래의 `<번호>.md` 가 지금 유효한 결정의 전부다. 상태 인덱스 표는 두지 않는다 — 제목 목록은 `grep -Hm1 '^# Decision' docs/architecture-decisions/[0-9]*.md` 로 본다.
- 전부 현행이 아니게 된(폐기 · 대체) Decision 은 `archive/` 하위 폴더로 내린다(`git mv`). archive 의 파일은 규칙이 아니라 기록이다 — 에이전트는 현행 판단의 근거로 읽지 않는다.
- `README.md` 는 그 프로젝트의 쓰는 법(식별자 체계 · 프로젝트 고유 규칙)이고 Decision 이 아니다.

frontmatter 없음 — doc-reviewer 는 Decision 파일을 일반 문서로 skip 하고, `adr-content-mismatch` 대조 때 인용된 Decision 의 파일만 read 한다.

결정 기록은 **지금 참인 것만** 적는다. 조항이 바뀌면 그 파일의 해당 조항을 고쳐 쓴다 — 배너 · 「부분 폐기」 표시 · 이력 항목(후속 · 정정 · 개정 등)을 덧대지 않는다. 덧댄 것이 쌓이면 읽는 쪽이 여러 겹을 순서대로 적용해야 유효한 조항을 안다. 바뀌기 전 내용은 git 이 갖는다(`git log -p -- <파일>`). 이 모양을 기계로 대조하는 것은 `@mongshell/checks` 의 `decisions` 검사이고, 무엇을 위반으로 보는지의 세부는 그 검사의 머리말이 권위다(플러그인 스크립트가 아니라 저장소 CI 가 돌리는 검사 — 저장소마다 켜야 돌고, 켜는 법은 그 패키지 README).

### 하네스가 요구하는 구조

- **파일 이름** — 식별자에서 `#` 를 뗀 것에 `.md` (`Decision #992-1` → `992-1.md`). 식별자는 `#?\d+(-\d+)?` — 레거시 순번(정수, 예: `76`) 또는 이슈 식별자(`#` 접두, 예: `#992`; 한 이슈 다결정 시 `#992-1`). 새 Decision 은 이슈 번호로 짓는다 — 병렬 브랜치가 같은 순번을 집지 않는다. 레거시 순번과 이슈 식별자의 숫자가 겹치면(`Decision 3` 과 `Decision #3`) 파일 이름이 충돌하므로 이슈 쪽을 `#3-1` 로 적는다. doc-reviewer / harness-reviewer 의 `adr-content-mismatch` 검증이 이 식별자 형식과 파일 이름 규칙을 가정한다.
- **첫 줄 `# Decision N: <제목>`** — 콜론 + 제목 필수. 코드 · 문서는 `Decision #992` 처럼 식별자로 인용한다.
- **도입 줄(선택)** — 둔다면 헤더 다음 첫 줄에 `**도입**: #이슈`. 식별자가 이슈 번호인 Decision 은 식별자가 곧 도입 이슈라 생략할 수 있다. **버전은 적지 않는다** — 어느 릴리스에 나갔는지는 `git tag --contains <머지 커밋>` 으로 본다. 문서에 적으면 릴리스마다 맞춰야 하는 사본이 된다.
- 각 Decision 본문에 **결정·이유·결과** 세 요소 (최소 계약) — `adr-content-mismatch` 검증 시 인용 맥락과 이 셋 중 어느 하나의 직접 연결 여부를 대조 확인.
  - 모양은 `## 소제목` 구획 또는 `- **라벨**` 항목 목록이다. 헤더(와 도입 줄) 뒤에 곧바로 본문이 온다. 「결과」 는 그 결정으로 지금 무엇이 참인가이고, 따로 라벨이 없어도 결정 조항에서 읽히면 된다.

---

## `REVIEW.md` (저장소 루트)

- **kind**: `operational`
- **role**: 사고 · 실수에서 나온 리뷰 체크리스트 — 항목마다 diff 트리거 · 검사 · 근거
- **frontmatter**: 선택
- **적용 범위**: 선택 계약. 없는 프로젝트는 `code-reviewer` 가 이 검사를 건너뛴다.

### 하네스가 요구하는 본문 구조

- 형식(열 · 번호) · 읽는 법 · 항목 추가 · 정리 기준의 권위는 [review-checklist.md](./review-checklist.md) — 프로젝트 파일은 항목 표만 두고 그 문서를 한 줄로 가리킨다.
- `code-reviewer` 는 이 파일을 작업 트리가 아니라 기준 브랜치(`git show origin/main:REVIEW.md`)에서 읽는다.

---

## `docs/issue-conventions.md`

- **frontmatter**: 선택
- **적용 범위**: 선택 계약. 없는 프로젝트는 create-issue 스킬이 자기 기본 절차로 조사한다.

### 하네스가 요구하는 본문 구조

- **조사 정책** — 이슈를 만들 때 어디까지 조사하는가(예: 생성 시에는 깊은 조사를 생략하고 착수 때 조사). create-issue 스킬이 이 문서가 있으면 그 정책으로 자기 조사 단계를 대체한다.

---

## `.claude/browser-scenarios.md`

- **frontmatter**: 없음 (문서가 아니라 프로젝트 주입값)
- **적용 범위**: UI 가 있는 프로젝트만. 없으면 `/qa` 가 browser 검증을 건너뛴다.

### 하네스가 요구하는 본문 구조

- **`고정 진입 절차`** — 앱 기동 뒤 로그인까지의 순서, 그리고 기동 실패(포트 점유 등) 때의 fallback 항목.
- **Tier 1 화면 목록** — 매번 점검하는 화면(경로).
- **Tier 2 화면 목록** — 화면마다 소스 경로를 함께 적는다. `/qa` 는 이번 diff 가 그 경로를 건드린 화면만 점검한다.
- **`모바일 스모크`** 절 — Tier 1 에 이어 좁은 화면으로 볼 항목.

---

## 다루지 않는 것

- **영역별 `CLAUDE.md`** — 프로젝트 디렉토리 구조에 따라 가변. 작성 안내는 SSOT 저장소 README 이식 가이드의 「영역별 `CLAUDE.md`」 단계(5번).
- **`docs/harness-decisions/`** — 프로젝트 로컬 결정 기록 (`docs/architecture-decisions/` 와 동급이고 구조 계약이 같다). 하네스와 함께 배포되지 않는다 — 프로젝트마다 자기 것을 쓰고, 없어도 된다. 에이전트는 `adr-content-mismatch` 대조 참조용으로만 read 한다 — harness-reviewer, 그리고 인용이 이 폴더를 이름과 함께 밝힌 경우의 doc-reviewer (둘 다 본문 정합 검증 주체 아님).

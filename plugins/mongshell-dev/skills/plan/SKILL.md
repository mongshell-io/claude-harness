---
name: plan
description: >-
  milestone 단위 multi-issue 사이클의 오케스트레이션 진입점.
  의존성 그래프 + 라운드 계획을 산출하고 계획을 보여 준 뒤 기다리지 않고 developer → 변경 도메인의 reviewer(들) 자동 검토 루프 (P0 · P1 0건까지, 최대 3회 iteration) 로 진행.
  트리거 — "/plan", "사이클 계획", "next version".
argument-hint: "[milestone]"
---

# /plan

milestone 단위 multi-issue 사이클의 오케스트레이션 진입점. `gh issue view` 로 대상 이슈를 수집하고 의존성 그래프 + 라운드 계획을 산출한다. 계획을 보여 준 뒤 승인을 기다리지 않고 라운드별로 `developer` → 변경 도메인의 reviewer(들) 자동 검토 루프 (P0 · P1 0건 도달까지, 최대 3회 iteration) 를 진행하고, 사이클 종료 후 `/qa --branch` 종합 검증을 안내한다.

> **컨텍스트가 압축된 뒤 이어 갈 때** — 압축 뒤에는 이 본문의 앞부분만 컨텍스트에 다시 붙는다. 사이클 중간에 압축을 거쳤으면 `${CLAUDE_PLUGIN_ROOT}/skills/plan/SKILL.md` 와 상태 파일(`/tmp/plan-<저장소 폴더명>-state.md` — Step 3 이 만든다)을 다시 읽고, 기록의 마지막 줄 다음부터 이어 간다. 지금이 몇 번째 라운드 · iteration 인지는 기억이 아니라 상태 파일로 센다.

> **gh 명령이 GraphQL 403 으로 거부되면** (클라우드 세션) `${CLAUDE_PLUGIN_ROOT}/references/github-rest.md` 를 읽고 그 목록의 REST 호출로 바꿔 부른다. 거부되지 않으면 읽지 않는다.

## 언제 호출하는가

- `/plan v0.8.0` · `/plan "<테마 제목>"` 같은 명시 호출 (milestone 인자 권장 — 제목이 버전형이든 테마형이든 프로젝트 관행대로)
- "사이클 계획 짜줘", "v0.8.0 계획", "이번 milestone", "next version"
- ⚠️ 자동 호출 X. 사용자가 명시적으로 호출해야 한다. milestone 단위 오케스트레이션은 개발 흐름 전체에 영향을 주므로 우발적 실행을 방지한다 (`/release` 와 동일한 이유).
- ⚠️ "roadmap" 키워드는 트리거 아님 — milestone 단위 오케스트레이션과 backlog 조회는 다른 작업이다.

## 동작

### Step 0: 사전 확인

- `gh auth status >/dev/null 2>&1 || gh api 'repos/{owner}/{repo}' --silent` 로 인증 상태 확인 (클라우드 세션은 토큰이 유효해도 앞 명령이 실패해 뒤 명령으로 가린다). 둘 다 실패하면 `gh auth login` 안내 후 stop.
- 인자 파싱:
  - `/plan <milestone>` → milestone 직접 지정, Step 1 로 진행
  - `/plan` (인자 없음) → `gh api repos/{owner}/{repo}/milestones --jq '.[] | {number, title}'` 로 open 마일스톤을 직접 조회한다 (이슈 경유 역산은 limit 절단·빈 마일스톤 미검출·closed 혼입이 있어 금지). 하나면 그것으로 진행한다. 여럿이면 어느 것을 먼저 할지는 사용자의 우선순위 판단이므로 목록과 추천 하나를 내고 고르게 한다.
  - milestone 자체가 없으면 `gh issue list --label next` 결과를 후보로 제시하고 "milestone 부여 여부는 사용자 결정입니다" 안내 후 stop. `/plan` 은 milestone 기반으로만 사이클을 운영한다.
- 마일스톤 브랜치: 세션이 작업 브랜치를 지정했으면(클라우드 세션) 그 브랜치를 쓴다. 아니고 기본 브랜치에 있으면 `cycle/<slug>` 브랜치를 만들어 옮긴다. 이미 다른 작업 브랜치면 그대로 쓰고 브랜치 이름만 알린다 — 묻지 않는다.

### Step 1: 대상 이슈 수집

```bash
gh issue list --milestone "<milestone>" --state open --json number,title,body,labels
```

- 이슈가 0개면 "milestone <milestone> 에 open 이슈가 없습니다. milestone 확인 후 재호출해 주세요." 안내 후 stop.
- 각 이슈의 body 를 `gh issue view <N>` 으로 보완 수집한다 (목록 API 는 body 를 truncate 할 수 있음).

### Step 2: 의존성 분석 + 라운드 분할

수집한 이슈 본문(작업 항목 / 관련 파일 / 이슈 간 언급)을 분석해 다음을 산출한다.

**의존성 그래프 (텍스트 표현)**

```
#N (제목) ──→ #M (제목)   # N 완료 후 M 가능
#P (제목)                  # 독립
```

**라운드 분할 원칙**

- 의존성 없는 이슈는 같은 라운드에 묶어 병렬 위임 가능
- 의존 이슈는 선행 라운드 완료 후 다음 라운드로 배치
- 설계 결정이 필요한 이슈는 "Step 0: 설계 자문(architect 에이전트) 권고" 를 해당 이슈 라운드 앞에 명시하고, 그 라운드를 시작하기 전에 호출한다. 권고에 사용자가 골라야 하는 갈래가 있을 때만 묻는다

**검증 방법 컬럼** (빈 칸 금지)

각 이슈마다 검증 방법을 `unit` / `manual` / `E2E` 중 하나로 명시한다.

- `E2E` 는 UI layer 변경 이슈에만 표시
- `E2E` 표시 이슈는 사이클 끝 `/qa --branch` 의 browser 검증(Preview MCP)으로 수행

### Step 3: 계획 출력 + 바로 착수

다음 형식으로 계획서를 출력하고, **승인을 기다리지 않고 같은 턴에 Step 4 로 넘어간다**. 멈추는 경우는 계획서 아래 「착수 전에 멈추는 경우」 뿐이다.

```markdown
## <milestone> 사이클 계획

**Milestone**: <milestone>
**대상 이슈**: #N, #M, #P (총 N개)

### 의존성 그래프

#N (제목) ──→ #M (제목)
#P (제목)

### 라운드 계획

#### Round 1 (병렬 위임 가능)
| Issue | 제목 | 검증 방법 | 비고 |
|-------|------|-----------|------|
| #N    | ... | unit      | |
| #P    | ... | manual    | |

#### Round 2 (Round 1 완료 후)
| Issue | 제목 | 검증 방법 | 선행 |
|-------|------|-----------|------|
| #M    | ... | E2E (`/qa --branch` browser 검증) | #N |

### 검증 계획

- 각 라운드 안: developer + 변경 도메인의 reviewer(들) 자동 루프 (P0 · P1 0건까지, 최대 3회 iteration) — 도메인이 여럿이면 reviewer 들이 같은 응답에서 병렬 호출
- 모든 라운드 완료 → `/qa --branch` 실행 (사이클 종합 검증)
- 라운드 3회 소진 후 P0 · P1 잔여 → 묻지 않고 Round N+1 추가 (Round N+1 도 3회 소진하면 그때 stop + 보고)
- P1 → 같은 라운드에서 처리 (P0 와 같은 루프, 3회 상한 공유). P2 → 고치지 않는다 (qa 「P2 처리」).

### 시작할 때 필요한 것

- <사용자만 할 수 있는 로그인 · 키 · 외부 승인을 이슈 전체에서 모아 한 번에. 없으면 "없음">
```

- 계획서를 상태 파일에 적고 Step 4 로 넘어간다.
- 「시작할 때 필요한 것」 이 있으면 한 번에 요청하고, 그것이 없어도 되는 이슈부터 진행한다. 사이클 도중에 하나씩 나눠 요청하지 않는다.
- 진행 중에 사용자가 계획을 고치면 남은 라운드에 반영하고 상태 파일을 고친다.

**착수 전에 멈추는 경우** — 아래에 해당하는 이슈만 묻고, 걸리지 않는 이슈는 먼저 진행한다.

- 사용자가 계획만 달라고 했다 (이때는 전체를 멈춘다)
- 여러 갈래 중 하나를 골라야 하는 제품 · 설계 판단이 이슈 본문과 권위 문서로 풀리지 않는다
- 운영 DB 쓰기 · 데이터 삭제 · 기존 작업 폐기처럼 되돌리기 어려운 일이 들어 있다

**상태 파일** — 계획과 진행 상태를 저장소 밖 임시 파일 하나에 둔다. 사이클은 길어서 도중에 컨텍스트가 압축될 수 있고, 그때 남는 것이 이 파일이다.

```bash
# PLAN_TMP: repo 루트명 유도 — 동시 세션·타 repo 충돌 방지 (qa 의 QA_TMP 와 동일 사고 클래스 방어)
PLAN_TMP="/tmp/plan-$(basename "$(git rev-parse --show-toplevel)")"
cat > "$PLAN_TMP-state.md" <<'EOF'
<계획서 전문 — milestone · 작업 브랜치 · 의존성 그래프 · 라운드 표>

## 진행 기록
EOF
```

「진행 기록」 에는 상태가 바뀔 때마다 한 줄씩 덧붙인다 (`printf '%s\n' '<한 줄>' >> "$PLAN_TMP-state.md"`):

- iteration 시작 — `Round N iter k 시작 <HEAD SHA> — 위임 #N, #P`
- 격리 worktree 에 위임한 developer 의 완료와 이식 (Step 4a) — `#N 완료 <SHA> <worktree 경로>`, 이어서 `#N 이식 완료` / `#N 이식 충돌 → 단일 위임` / `#N 변경 없음`
- Step 4c 판정 — `Round N iter k 판정 P0 a · P1 b → 다음 iteration / 라운드 종료` + 남은 findings 전부 (이슈 번호 · 등급 · `file:line` · 한 줄). Pre-existing 도 적는다 — Step 5 가 여기서 가져다 등록한다. P2 는 개수만 적는다.

### Step 4: 라운드 안 자동 검토 루프 (Iteration 1..N, 최대 3회)

계획서를 출력하고 상태 파일에 적었으면 바로 라운드 위임을 시작한다. **라운드 사이에 멈추지 않는다** — 라운드 시작·루프 종료·라운드 종료 보고·다음 라운드 착수까지 묻지 않고 진행한다. 라운드 시작 때는 다음 한 줄만 출력하고 바로 위임한다:

```markdown
## Round N 시작 — 위임 대상: #N (제목), #P (제목)
```

멈추는 것은 사용자만 줄 수 있는 입력(제품 결정·자격증명·운영 DB 쓰기·기존 작업 폐기)이 필요할 때뿐이다.

#### Step 4a: Iteration 1 — 구현

`developer` 서브에이전트를 호출한다. 프롬프트에 다음을 포함한다:

- 대상 이슈 번호와 제목
- `gh issue view <N>` 의 작업 항목 및 관련 파일
- "/plan 스킬 Round N Iteration 1 에서 위임됨" 컨텍스트
- 검증 방법 (unit / manual / E2E)
- **재사용할 기존 부품 목록** — UI·공용 헬퍼를 새로 그리는 이슈면, 위임 전에 메인 세션이 같은 성격의 기존 부품(공용 카탈로그 + 다른 화면)을 grep 으로 찾아 `파일 경로 — 쓰일 자리` 로 적어 넘긴다. 시안(목업)만 넘기고 "시안대로" 로 끝내지 않는다. 시안 자체도 이 목록의 부품 모양으로 그린다
- 작업 브랜치: Step 0 에서 확정된 브랜치명 (기본 컨벤션 `cycle/<slug>`. 라운드별 commit 이 이 브랜치에 쌓인다). 단일 위임이면 developer 가 이 브랜치에 직접 commit 한다. 병렬 위임이면 이 줄 대신 아래 격리 worktree 지시를 준다 — developer 는 이 브랜치로 switch 하지 않는다.

병렬 위임 가능한 이슈는 하나의 메시지에서 여러 `developer` 호출로 동시에 실행한다. 메인 세션은 iteration 1 시작 시점의 HEAD SHA 를 상태 파일에 기록해 둔다 (Step 4b 의 RANGE 산출과 아래 격리 worktree 의 기준에 사용). developer 는 백그라운드로 떠서 호출이 곧바로 돌아온다 — 위임한 developer 의 완료 알림이 전부 온 뒤에 Step 4b 로 간다.

**병렬 위임은 developer 마다 격리 worktree** — 한 메시지에서 developer 를 둘 이상 부를 때는 각 Agent 호출에 `isolation: "worktree"` 를 준다. 같은 작업 트리에서 동시에 고치면 서로의 미완성 변경이 자체 검증에 섞이고 commit 이 경합한다. 격리 worktree 는 작업 브랜치가 아니라 **저장소 기본 브랜치에서 갈라져 나오고 의존성 폴더가 없다**. 그래서 위임 프롬프트 맨 앞에 다음을 적는다:

- 첫 명령으로 `git switch --detach <iteration 시작 SHA>` — 막 만들어진 worktree 를 작업 브랜치의 지금 상태로 옮긴다 (같은 저장소라 그 SHA 가 보인다). `git reset --hard` 는 쓰지 않는다 — 권한 모드에 따라 파괴적 명령으로 거부된다.
- 검증 명령을 돌리기 전에 프로젝트의 의존성 설치 명령을 실행한다. gitignore 된 로컬 파일이 없어 못 돌린 검증은 REPORT 에 "미실행 — 사유" 로 적는다 (결합 상태 검증은 4b-1 이 작업 브랜치에서 다시 한다).
- 작업을 그 자리에서 commit 으로 남기고 REPORT 의 Commit 줄에 SHA 를 적는다 — 미커밋으로 끝내지 않는다. 브랜치를 만들거나 push 하지 않는다.

모든 developer 가 끝나면 메인 세션이 보고된 commit 을 작업 브랜치에 한 developer 씩 차례로 옮기고, 옮긴 worktree 를 지운다 (worktree 경로와 브랜치 이름은 그 developer 의 완료 알림에 온다 — 변경 없이 끝난 worktree 는 이미 지워져 알림에 없다):

```bash
git cherry-pick <iteration 시작 SHA>..<developer 가 보고한 SHA>
git worktree remove <worktree 경로>
git branch -d <worktree 브랜치>   # 기본 브랜치 끝을 가리킬 뿐인 빈 브랜치 — 지워지지 않으면 둔다
```

- 충돌하면 `git cherry-pick --abort` 로 되돌리고 worktree 는 똑같이 지운다. 나머지 developer 의 이식을 다 마친 뒤, 충돌한 이슈를 지금의 작업 브랜치 위에서 다시 하도록 한 건씩 차례로 **단일 위임**한다 (프롬프트에 충돌한 파일과 옮기지 못한 SHA 를 준다 — worktree 를 지워도 그 commit 은 `git show <SHA>` 로 보인다). 메인 세션이 충돌을 손으로 풀지 않는다.
- 변경이 없다고 보고한 developer(이미 반영돼 있음 · 지적을 반박함)는 옮길 것이 없다 — 사유를 확인하고 넘어간다. 변경이 있는데 SHA 를 보고하지 않았으면 그 developer 를 이어서(SendMessage) commit 하게 한다.
- 옮긴 범위에 의존성 목록 · lockfile 변경이 있으면 4b-1 전에 작업 브랜치에서 의존성 설치 명령을 돌린다 — 설치는 격리 worktree 안에서만 일어났다.
- worktree 가 지워지지 않으면(미커밋 변경이 남았다 등) 억지로 지우지 않고 종료 보고에 경로를 적는다.

**단일 위임은 격리하지 않는다** — developer 가 작업 브랜치의 작업 트리에서 직접 commit 한다.

#### Step 4b: Iteration k — 검증 + 자동 리뷰

해당 iteration 의 모든 developer 위임이 종료되면, 메인 세션이 다음 4b-1 → 4b-2 순서로 진행한다.

**4b-1: 검증 명령 실행 (2층 검증 모델 — 조건부 skip 가능)**

> 2층 검증 모델 원칙은 `${CLAUDE_PLUGIN_ROOT}/README.md` "검증 명령 실행 책임" 섹션이 권위. Plan 고유 조건부 skip 규칙은 아래에 유지.

**skip 판정 규칙** (단일 문장): 병렬 위임이거나 공유파일(둘 이상의 도메인 에이전트가 참조하는 공통 모듈 — Entity 권위 모듈 / DB schema / 공통 lib·hooks / 전역 상태·UI 공통 util 등)이 변경됐으면 4b-1 **필수 실행**; 단일 developer + 공유파일 미변경이면 4b-1 **skip 가능** (developer REPORT 의 exit-code 신뢰).

4b-1 **필수 실행** 시: 메인 세션이 bash로 검증 명령을 직접 실행한다(`${CLAUDE_PLUGIN_ROOT}/README.md` "검증 명령 실행 책임" 참조). 구체 명령은 프로젝트의 `docs/development.md` 또는 영역별 CLAUDE.md 가 권위.

```bash
# 구체 명령은 프로젝트의 docs/development.md 또는 영역별 CLAUDE.md 가 권위
PLAN_TMP="/tmp/plan-$(basename "$(git rev-parse --show-toplevel)")"
<typecheck-cmd> > "$PLAN_TMP-round<N>-iter<k>-typecheck.txt" 2>&1 &
<test-cmd>      > "$PLAN_TMP-round<N>-iter<k>-test.txt"      2>&1 &
<lint-cmd>      > "$PLAN_TMP-round<N>-iter<k>-lint.txt"      2>&1 &
# 프로젝트가 정적 검사 전수 명령을 둘 때만 (없으면 스킵)
<static-check-cmd> > "$PLAN_TMP-round<N>-iter<k>-static-check.txt" 2>&1 &
wait
```

각 명령 결과(exit code + 실패 시 핵심 에러)를 위 경로의 파일에 저장한다.

4b-1 **skip** 시: developer REPORT 의 exit-code 가 Step 4c 루프 종료 판정의 검증 P0 소스가 된다.

**4b-2: 라우팅 매칭 reviewer 호출**

메인 세션이 변경 파일을 `${CLAUDE_PLUGIN_ROOT}/README.md` Reviewer 라우팅 표로 매칭한 reviewer(들)를 호출한다. 도메인 범위 및 도메인 분기·병렬 호출 방식은 README 라우팅 표가 권위. 단, `/qa` 단독 호출 대상 reviewer 는 본 매칭에서 제외 — 현재 `security-reviewer` (qa 스킬의 "/plan 자동 iteration 과의 책임 경계" 참조).

- **4b-1 실행 시**: bash 와 같은 응답 내 동시 호출(진짜 병렬) — reviewer 는 bash 완료를 기다리지 않고 즉시 실행된다.
- **4b-1 skip 시**: reviewer 단독 호출.
- reviewer 도 백그라운드로 뜬다 — 호출한 reviewer 의 완료 알림이 전부 온 뒤에 Step 4c 로 간다. 알림 전에 결과를 추정해 판정하지 않는다.

프롬프트에 다음을 포함:

- **RANGE**: "Round N Iteration k 의 developer 가 만든 commit 들의 누적 diff (= 직전 iteration 대비 변경분)" — 좁은 범위로 고정 (브랜치 전체 X). 산출: `git diff <iteration k 시작 SHA>..HEAD`. 프롬프트에 "이전 iteration 대비 변경분" 임을 명시해 병렬 developer 다중 이슈 시 리뷰 노이즈를 줄인다.
- 호출 출처: "/plan 스킬 Round N Iteration k 자동 리뷰"
- reviewer 는 bash 검증 결과와 무관하게 코드 리뷰만 수행한다.
- **출력**:
  - findings 항목마다 **연관 이슈(#N) 명시** — 다음 iteration developer 위임 시 이슈별 매핑에 활용
  - 각 finding 은 `파일:line` 과 근거를 함께 — 다음 iteration 의 developer 가 이유를 다시 찾지 않아도 되게
  - 묶음 전체 diff 를 보고 cross-issue 패턴 위반 / 중복 / 결합 직후 문제도 함께 검출

#### Step 4c: 루프 종료 판정

검증 P0 소스 + 4b-2 reviewer 의 P0 · P1 을 합산해 판정한다. 검증 P0 소스는 4b-1 실행 여부에 따라 결정된다: 4b-1 실행 시 → 4b-1 결과; 4b-1 skip 시 → developer REPORT 의 exit-code.

- **P0 == 0 AND P1 == 0** → 루프 정상 종료, Step 5 로 이동 (P2 는 개수만 보고)
- **P0 + P1 > 0 AND iteration < 3** → 다음 iteration 진행 (Step 4d)
- **P0 + P1 > 0 AND iteration == 3** → 루프 강제 종료, Step 5 로 이동. 잔여 P0 · P1 을 라운드 보고에 명시.

#### Step 4d: Iteration k+1 — P0 · P1 피드백 반영 재위임

`developer` 서브에이전트를 재호출한다. 프롬프트에 다음을 포함:

- 직전 iteration reviewer findings 중 **P0 · P1 항목**, 이슈별 매핑 그대로 (P2 는 전달 X — qa 「P2 처리」)
- 이슈별로 매핑된 항목만 해당 이슈 담당 developer 에게 전달 — 무관한 피드백 섞임 방지
- "/plan 스킬 Round N Iteration k+1 (P0 · P1 피드백 반영) 위임됨" 컨텍스트
- 같은 증상이 다시 지적된 항목은 이전 iteration 의 수정 시도 요약과 횟수 — developer 는 매번 새로 떠서 이 기록 없이는 "같은 증상 3회" 를 세지 못한다

피드백이 여러 이슈에 분산되면 다시 병렬 위임 (Step 4a 의 격리 worktree 규칙 그대로 — 기준은 이 iteration 의 시작 SHA). 메인 세션은 iteration k+1 시작 시점의 HEAD SHA 를 기록하고, **Step 4b 로 복귀**하여 자동 리뷰 → Step 4c 판정 → (필요 시) 다시 Step 4d 의 사이클을 돌린다.

### Step 5: 라운드 종료 보고 + 가변 라운드

라운드 완료 후 다음을 안내한다.

```markdown
## Round N 완료

### Iteration 별 결과
- Iteration 1
  - developer: #N, #P (병렬 위임)
  - 자동 리뷰 reviewer: P0 K개 / P1 L개 / P2 M개 · Pre-existing J개
- Iteration 2 (있으면)
  - developer: <P0 · P1 피드백 대상 이슈>
  - 자동 리뷰 reviewer: P0 K'개 / P1 L'개 / P2 M'개 · Pre-existing J'개
- Iteration 3 (있으면)
  - ...

### 루프 종료 사유
- ✅ P0 · P1 0건 도달 (정상 종료) / ⚠️ 3회 소진 후 P0 · P1 잔여 (강제 종료)

### 잔여 findings
- [ ] [이슈 #N] [P0/P1 항목] (`file:line`)

다음 단계:
1. 잔여 P0 · P1 이 있으면 (루프 3회 소진 시) 자동으로 Round N+1 을 추가했습니다.
2. Pre-existing(이 라운드가 만들지 않은 결함) 은 `/create-issue` 를 묻지 않고 호출해 등록했습니다. P2 는 고치지 않고 개수만 보고합니다(qa 「P2 처리」).
3. 모든 라운드 완료 후 `/qa --branch` 로 사이클 종합 검증(build 포함)을 진행합니다 — `/qa` 의 책임 경계는 [qa/SKILL.md](../qa/SKILL.md) 의 "/plan 자동 iteration 과의 책임 경계" 섹션 참조.
```

**가변 라운드 처리**:

- 잔여 P0·P1 (3회 소진 후) → 묻지 않고 Round N+1 을 추가해 동일한 자동 검토 루프를 반복한다. 단, developer REPORT 비고에 "같은 증상 3회 실패 — 구조 의심" 이 있으면 Round N+1 대신 stop + 보고. Round N+1 도 3회 소진하면 stop + 보고(아키텍처 의심 신호).
- P1 → 같은 루프에서 P0 와 함께 처리 (3회 상한 공유). P2 → 고치지 않는다 (qa 「P2 처리」).
- 남은 라운드가 있으면 Step 4 로 복귀.

### Step N: 최종 리포트 (사이클 구현 완료 → /release 안내)

모든 라운드와 `/qa` 게이트를 통과하면 다음을 출력한다.

```markdown
아직입니다 — 남은 일: PR · 머지 · 배포 확인 · 릴리스

## <milestone> 사이클 구현 · 검증 완료

완료 이슈: #N, #M, #P
라운드 수: N 라운드

다음 단계:
1. PR 생성: `/pr` 호출
2. 릴리스: `/release vX.Y.Z`
```

---

## 기존 스킬과의 경계

스킬 경계·라우팅의 권위는 하네스 README 의 Skill Pipeline 흐름도 + 각 SKILL.md frontmatter — 여기에 표를 복제하지 않는다.

---

## 제약 / non_goals

- **승인 대기 없음** — 계획서는 알리려고 출력하는 것이지 승인을 받으려는 것이 아니다. 멈추는 것은 Step 3 「착수 전에 멈추는 경우」 와 사용자만 줄 수 있는 입력이 필요할 때뿐.
- **라운드당 최대 3회 iteration** — developer + 자동 리뷰가 한 iteration. 종료 조건은 P0 · P1 0건 (정상) 또는 3회 소진 (강제). 자동 루프는 **P0·P1 해결을 시도**하고, P2 는 qa 규칙대로 처리한다. 3회 후에도 남으면 자동으로 Round N+1 을 추가한다.
- **`docs/` 파일 편집 X** — `/plan` 범위 외.
- **새 GitHub Issue 생성 X** — `/create-issue` 권위. Pre-existing 은 `/create-issue` 를 묻지 않고 호출해 등록한다 (P2 는 이슈로도 등록하지 않는다 — qa 「P2 처리」).
- **설계 결정 X** — architect 에이전트에 위임. `/plan` 은 호출 시점만 정한다 (Step 2).
- **코드 직접 편집 X** — `developer` 서브에이전트 위임만. 메인 세션 = 오케스트레이터 원칙 (CLAUDE.md).
- **PR 생성 X** — `/pr` 권위.
- **릴리스 X** — `/release` 권위.
- **저장소에 출력물을 남기지 않는다** — 계획서와 진행 상태는 저장소 밖 상태 파일(Step 3)에만 적는다. `docs/` 편집 / GitHub Issue 코멘트 게시는 기본 X (사용자가 명시 요청하면 GitHub Issue 코멘트 게시 가능).

---

## 참조

- 메인 세션 = 오케스트레이터 원칙: 소비 프로젝트 루트 `CLAUDE.md` 작업 규약 코어 「오케스트레이터」
- 스킬 경계 전체: 하네스 README(`${CLAUDE_PLUGIN_ROOT}/README.md`) 의 Skill Pipeline 흐름도 + 각 SKILL.md
- 이슈 조회: `gh issue list --milestone "<milestone>" --state open`
- 라벨 정책: create-issue 스킬 (라벨 3축 단일 권위)
- 검증 분류 기준: [qa/SKILL.md](../qa/SKILL.md)
- 릴리스 흐름: [release/SKILL.md](../release/SKILL.md)

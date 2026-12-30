---
name: pr
description: >-
  GitHub PR 생성의 단일 진입점 + 브랜치 규약(네이밍·리네임 불변식)의 단일 권위.
  브랜치명(1순위) 또는 커밋 메시지(보조)에서 Closes 이슈 번호 검출, gh pr create 실행, gh pr view 검증.
  트리거 — "pr", "pull request", "PR 만들자".
---

# /pr

GitHub PR 생성의 단일 진입점. 브랜치명(1순위) 또는 커밋 메시지(보조)에서 `Closes #N` 을 자동 검출하고 PR 을 만든다. Summary / Test plan / Risk / How to revert 는 사용자가 자유 작성하고, QA 발견 요약은 `/qa --branch` marker 내용을 그대로 싣는다.

> **gh 명령이 GraphQL 403 으로 거부되면** (클라우드 세션) `${CLAUDE_PLUGIN_ROOT}/references/github-rest.md` 를 읽고 그 목록의 REST 호출로 바꿔 부른다. 거부되지 않으면 읽지 않는다.

## 언제 호출하는가

- 명시 호출: "/pr", "PR 만들자", "pull request"
- ⚠️ 자동 호출 X — 사용자가 작업 완료 시점에 명시 호출.
- `/qa --branch` 통과 marker 게이트를 Step 0 에서 기계 확인한다. marker 가 없으면 묻지 않고 `/qa --branch` 를 먼저 돌린다. 사용자가 미리 skip 을 지시했을 때만 건너뛴다.

## 브랜치 규약 (본 스킬이 단일 권위)

- **세션이 작업 브랜치를 지정했으면 그 이름이 우선한다.** 클라우드 세션처럼 push 할 브랜치를 세션 지시가 정해 둔 경우, 아래 이름 규약을 적용하지 않고 리네임도 하지 않는다 — 다른 이름으로는 push 가 허용되지 않는다.
- **한 worktree = 한 브랜치.** 이름은 **첫 push 전에** 최종 이름으로 확정하고 push 뒤에는 바꾸지 않는다 — 원격에 옛 이름 브랜치가 남고, 이미 열린 PR 은 head 를 잃는다.
- 단발 이슈: `(feat|fix|chore|refactor|docs|ci)/issue-N-<slug>`. 연관 이슈 동시 처리 시 `-N-M-` 형태 허용.
  - **`docs/`** = 문서 파일만 바꾸는 작업, **`ci/`** = CI·워크플로(`.github/**`)만 바꾸는 작업. 코드가 한 줄이라도 섞이면 `chore/`·`fix/` 등을 쓴다.
- 마일스톤 사이클 (`/plan` 단위): `cycle/<slug>` — 버전 숫자를 브랜치명에 박지 않는다 (버전 SSOT = git tag max, `/release` 시점 계산). type-free prefix.
- `<slug>` 는 kebab-case (소문자 + 하이픈).

> 머지 규약(squash 만·`--delete-branch` 금지)은 /pr 미호출 세션의 머지 시점에도 필요해 **루트 CLAUDE.md 상시 코어**가 권위다.

## 동작

### Step 0: 사전 확인

각 조건 실패 시 stop (QA marker 는 자동 실행) + 안내:

- **QA marker 게이트 (없으면 자동 실행)**: `test -f "/tmp/qa-pass-$(basename -s .git "$(git remote get-url origin)")-$(git rev-parse HEAD)"` —
  - 파일 존재 → 조용히 통과.
  - 파일 부재 → **묻지 않고** `/qa --branch` 를 실행한다. 통과하면(P0 0) 이어서 진행, P0 가 남으면 stop + 보고.
    사용자가 호출 시점에 "qa 건너뛰어/skip" 을 미리 말했을 때만 건너뛰고, 아래 "QA marker 없음" 라인을 본문에 넣는다.
  - 비고: `/tmp` 는 재부팅 시 휘발되어 파일이 사라진다. 이때 안전한 방향(재검증 권고)으로 폴백된다.
- 현재 브랜치 = `main` → "feature 브랜치에서 호출해 주세요"
- 브랜치명이 `^claude/` 또는 `^worktree-` (auto-worktree 패턴 — 앱 세션은 `claude/<이름>`, `--worktree` 와 서브에이전트 격리 worktree 는 `worktree-<이름>`) → 세션이 지정한 작업 브랜치면 그대로 진행한다. 아니면 **묻지 않고** 아래 "브랜치 규약" 이름으로 `git branch -m` 한 뒤 진행한다 (예: `chore/issue-N-<slug>`, 사이클이면 `cycle/<slug>`). 이미 push 된 브랜치면 리네임하지 않고 stop + 안내. (위 "브랜치 규약").
- `git status` 결과 dirty → status 출력 + "commit 먼저"
- `gh auth status >/dev/null 2>&1 || gh api 'repos/{owner}/{repo}' --silent` 실패 (미인증 — 클라우드 세션은 토큰이 유효해도 앞 명령이 실패해 뒤 명령으로 가린다) → "`gh auth login` 후 재호출"
- `gh pr list --head <branch>` 결과 있음 → 기존 PR URL 안내

push 처리 로직:

```
B=$(git branch --show-current)
U=$(git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null)
```

- `U` 가 비어있음 **또는** `${U#origin/}` != `B` (upstream 이 현재 브랜치 자신의 remote ref 가 아님 — 대표적으로 auto-worktree 가 `origin/main` 을 추적하는 경우) → **`git push -u origin "$B"`** (명시 refspec + upstream 재설정). 이 분기에서 plain `git push` 는 절대 쓰지 않는다.
  - auto-worktree 만의 문제가 아니다 — `git checkout -b <branch> origin/main` 처럼 원격 ref 에서 분기해 만든 브랜치도 upstream 이 그 ref(`origin/main`)로 잡힌다.
- `${U#origin/}` == `B` (upstream 이 현재 브랜치 자신) → `git log @{u}.. --oneline` 으로 unpushed commits 출력 + 묻지 않고 `git push`.

> **왜**: auto-worktree 브랜치(`claude/*` · `worktree-*`)는 생성 시 upstream 이 `origin/main` 으로 잡히는 경우가 있어, plain `git push` 가 main 에 직접 push 되는 위험이 있다. upstream 의 remote-basename 이 현재 브랜치명과 일치할 때만 plain push 가 안전하고, 그 외에는 항상 feature 브랜치 ref 로 명시 push 한다.

### Step 1: Closes 자동 검출

```bash
# 1순위: 브랜치명에서 issue-N 패턴 추출 (base 무관, 워크트리 내부 정보)
git branch --show-current | grep -oE 'issue-[0-9]+' | grep -oE '[0-9]+' | head -1

# 2순위(1순위 비면): @{u}..HEAD — push 후 빈 출력(exit 0) 가능 → 빈지 검사 후 fallback
CLOSES_LOG=$(git log @{u}..HEAD --pretty=format:%B 2>/dev/null)
[ -z "$CLOSES_LOG" ] && CLOSES_LOG=$(git log -5 --pretty=format:%B)
# fallback: 최근 5개 (다른 브랜치 커밋 포함 가능)
printf '%s\n' "$CLOSES_LOG" | grep -iE '^closes' | grep -oE '#[0-9]+' | head -1
```

세션이 지정한 브랜치는 이름에 이슈 번호가 없다 — 이번 작업이 다룬 이슈를 세션이 알고 있으면 그 번호를 쓴다.

미발견 시 조용히 `Closes` 라인 없이 진행. 사용자 prompt X.

### Step 1.5: 로컬 실행 안내

PR 생성 전, 사용자가 로컬에서 브랜치를 띄워 변경을 눈으로 확인하도록 **로컬 실행 진입점을 안내**한다. 명령어·포트·환경 셋업은 `docs/development.md` "로컬 실행" 섹션이 권위 — 스킬 본문에 명령어를 복제하지 않고(툴 중립 유지), 해당 섹션 경로를 사용자에게 안내한다. 로컬 검증은 사용자 책임이며 PR 진행을 막는 게이트가 아니다.

### Step 2: title + body 작성 (확인 없이 진행)

- **title**: `git log -1 --pretty=%s` 그대로. (multi-commit 도 동일 — 고칠 점은 PR 생성 뒤 `gh pr edit` 로 반영.)
- **body 초안**:

```bash
# sketch: @{u}..HEAD — push 후 빈 출력(exit 0) 가능 → 빈지 검사 후 fallback
SKETCH=$(git log @{u}..HEAD --pretty=format:"%s%n%b" 2>/dev/null)
[ -z "$SKETCH" ] && SKETCH=$(git log -5 --pretty=format:"%s%n%b")
# fallback: 최근 5개 (다른 브랜치 커밋 포함 가능)
# QA 발견 요약 + 위험 경로 · 사람이 머지: /qa --branch 가 marker 에 남긴 내용 (Step 0 게이트와 같은 경로). 부재 시 빈 문자열.
QA_SUMMARY=$(cat "/tmp/qa-pass-$(basename -s .git "$(git remote get-url origin)")-$(git rev-parse HEAD)" 2>/dev/null)
```

```markdown
## Summary
<위 커밋 메시지들의 제목·본문에서 "무엇을/왜" sketch — 사용자 자유 편집>
(정확한 변경 내역은 생성된 PR 페이지 Files changed 탭에서 확인)

## Test plan
- [ ] <변경 영역 기반 빈 체크리스트>

## Risk
<Low / Medium / High> — <한 줄 이유. $QA_SUMMARY 의 "위험 경로" 가 "없음" 이 아니면 High 로 제안하고 그 경로를 적는다.
High 면 적용 순서까지 (예: 머지 → prod 마이그레이션 → 화면 확인). "사람이 머지" 가 "없음" 이 아니면 자동 머지가 거부되니 사람이 머지한다고 함께 적는다.
High 조건만 루트 CLAUDE.md 작업 규약 코어가 정의한다("위험 등급" · "정책 노브" 의 사람이 머지 · High 경로 집합) —
Low/Medium 은 사용자 판단(기본 제안 Low)>

## How to revert
<squash 커밋 revert 로 끝나는가, 아니면 마이그레이션·데이터 되돌림이 따로 필요한가 — 한두 줄>

## QA 발견 요약
<$QA_SUMMARY 그대로 — 발견 N건 (P0 0 · P1 b · P2 c) · Pre-existing d + 미해결 P1 사유 + Pre-existing>

Closes #N
```

Risk / How to revert 는 PR 템플릿(`.github/pull_request_template.md`)이 있으면 그 제목을 그대로 쓴다. 자동 리뷰어는 PR 생성 후에는 돌지 않으므로, 이 두 절과 QA 발견 요약이 "어느 층이 무엇을 봤고 무엇을 남겼는가" 를 PR 에 남기는 유일한 기록이다.

QA marker 부재 상태에서 사용자가 미리 skip 을 지시해 진행한 경우, "QA 발견 요약" 절 본문 대신 다음 라인을 자동 포함한다:

```
> ⚠️ QA marker 없음 — 사용자 skip 으로 진행 (qa 미통과 상태에서 PR 생성)
```

같은 경우 "Risk" 절의 등급 자리에는 다음 라인을 넣는다 — `/pr` 은 변경 파일을 계산하지 않으므로(아래 로컬 base 비교 금지) 위험 경로를 산출할 주체가 없고, 판정은 사용자 몫이다:

```
> ⚠️ QA marker 없음 — 위험 경로 미산출. 변경 파일이 루트 CLAUDE.md 작업 규약 코어의 High 조건에 닿는지 직접 판정
```

초안을 보여주고 기다리지 않는다 — 바로 Step 3 으로 가서 PR 을 만든다. 사용자가 고칠 점을 말하면 `gh pr edit` 로 반영한다.

### Step 3: gh pr create

본문에 인라인 백틱이 있을 때 명령 치환 재해석 회피 위해 BODY 변수 경유:

```bash
BODY=$(cat <<'EOF'
<Step 2 본문>
EOF
) && gh pr create \
  --base main \
  --title "<title>" \
  --body "$BODY"
```

생성 실패 시 stderr 사용자 전달 + stop.

**`automerge` 라벨 (루트 CLAUDE.md 정책 노브가 `automerge` 라벨을 정한 프로젝트만)** — 만든 직후 묻지 않고 붙인다. 사람이 머지 경로에 걸린 PR 이어도 붙인다 — 거부는 공용 automerge 의 risk guard 가 하고, 라벨 여부를 여기서 판정하지 않는다(등급은 라벨 여부를 정하지 않는다 — 코어 「위험 등급」).

```bash
grep -q '`automerge` 라벨' CLAUDE.md && gh pr edit "$(gh pr view --json number -q .number)" --add-label automerge
```

라벨 붙이기 실패(저장소에 라벨 없음 등)는 stderr 를 사용자에게 전달하고 PR 생성 결과 리포트는 계속한다.

### Step 4: 검증 + 리포트

```bash
gh pr view --json url,number,title,state --jq '{url, number, title, state}'
```

```markdown
## PR 생성 완료

- **URL**: <PR URL>
- **번호**: #N
- **제목**: <title>
- **Closes**: #M (검출 시) / 없음
```

## 컨벤션

- 본문에 인라인 백틱이 있으면 BODY 변수 경유 필수 (외부 double-quote 의 명령 치환 재해석 회피).
- title 은 last commit (`git log -1 --pretty=%s`) 을 따른다. 한국어 conventional commits 톤은 CLAUDE.md 컨벤션 참조.
- Closes 검출은 브랜치명 `issue-N` 패턴이 1순위(워크트리 내부 정보, base 무관), 커밋 메시지 `Closes #N` grep 은 보조. 단일 이슈 가정.
- trailer(`Co-Authored-By` / "🤖 Generated with Claude Code") 포함 여부의 권위 = 루트 `CLAUDE.md`. 명시가 없으면 미포함.

## 제약

- 메인 세션이 절차를 오케스트레이션한다. 코드 / 문서 편집 X — git/gh 명령만 (브랜치 push / PR 생성 / 라벨 / view).
- PR body 의 Summary / Test plan / Risk / How to revert 본문은 사용자가 자유 작성. 자동 생성은 sketch 제안만 — Risk 등급 제안과 QA 발견 요약은 `/qa --branch` 가 남긴 marker 내용에서만 가져오고, `/pr` 이 diff 를 따로 계산하지 않는다 (아래 로컬 base 비교 금지).
- **로컬 base 비교 금지**: PR 의 변경분 계산·충돌 표시는 GitHub(origin/main merge-base 기준) 책임. `/pr` 은 로컬 base diff(`main..HEAD` 등)를 계산하지 않는다 — 로컬 main ref 는 워크트리와 독립적으로 움직여 신뢰 불가하며, 로컬 비교는 격리를 침범한다.

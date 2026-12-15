---
role: "Railway 가 자동 머지 커밋의 배포를 승인 대기에 세우는 저장소가 하네스 공용 승인 재사용 워크플로를 부르는 배선 — 호출 파일 전문 · 토큰 준비 · 확인 방법."
kind: operational
non_goals:
  - "승인 로직 자체(무엇을 승인하고 무엇을 두는가) — 하네스 `.github/workflows/railway-approve.yml` 머리말이 권위"
  - "자동 머지 배선 — `automerge-wiring.md`"
  - "Railway 프로젝트 · 환경 · 배포 설정 — 각 저장소의 운영 문서"
---

# Railway 승인 배선

자동 머지된 커밋의 Railway 배포가 승인 대기(`NEEDS_APPROVAL` · 사유 `EXTERNAL_CONTRIBUTOR`)에 서는 저장소용이다 — 왜 서는지와 무엇만 승인하는지는 워크플로 머리말이 권위다. 승인 로직은 하네스 저장소의 재사용 워크플로 [`.github/workflows/railway-approve.yml`](https://github.com/mongshell-io/claude-harness/blob/main/.github/workflows/railway-approve.yml) 한 곳에 있고, 걸리는 저장소만 **호출 파일 하나**를 둔다.

## 이 배선이 필요한 저장소인가

자동 머지된 커밋의 배포가 승인 대기에 멈추는 프로젝트만 단다. 프로젝트마다 다르고(같은 워크스페이스 안에서도 걸리는 곳과 안 걸리는 곳이 있다), Railway 가 정하는 기준은 공개돼 있지 않다 — 설정이 아니라 배포 기록으로 판정한다.

```bash
railway deployment list -p <프로젝트 id> -s <서비스> -e production --limit 10 --json \
  | jq -r '.[] | [.status, .meta.commitAuthor, (.meta.approvalReason // "-")] | @tsv'
```

`github-actions[bot]` 줄에 `EXTERNAL_CONTRIBUTOR` 가 붙어 있으면 필요하다.

## 토큰

- 배선을 단 저장소마다 저장소 secret **`RAILWAY_API_TOKEN`** 을 둔다(저장소 Settings → Secrets and variables → Actions, 또는 `gh secret set RAILWAY_API_TOKEN --repo <조직>/<저장소>` — 값은 묻는 창에 붙여 넣는다). 조직 secret 으로 두지 않는다 — GitHub 무료 요금제의 조직 secret 은 비공개 저장소에 전달되지 않는다.
- 값은 Railway **워크스페이스 토큰**이다(Railway 계정 설정의 Tokens 에서 워크스페이스를 골라 만든다). 프로젝트의 모든 환경(production · development)의 대기 배포를 본다.
- 프로젝트 토큰(한 환경 전용)을 같은 이름으로 넣어도 워크플로가 스스로 가려 그 환경만 본다. 프로젝트 토큰으로 승인 mutation 이 허용되는지는 Railway 문서에 없다 — 첫 실행에서 승인이 거부되면 워크스페이스 토큰으로 바꾼다.

## 호출 파일 — `.github/workflows/railway-approve.yml`

`workflows:` 의 값은 그 저장소 자동 머지 호출 파일의 **`name:`**(`automerge`)이다. `project_id` 는 Railway 프로젝트 id(UUID — 비밀값이 아니다)다.

```yaml
# Railway 승인 대기 배포 승인 — 로직은 하네스 공용 재사용 워크플로(mongshell-io/claude-harness .github/workflows/railway-approve.yml).
# 자동 머지(github-actions[bot])가 올린 기본 브랜치 맨 위 커밋의 「외부 기여자」 승인 대기 배포만 승인한다.
name: railway-approve

on:
  workflow_run:
    workflows: [automerge]
    types: [completed]
  # 손으로 돌려 토큰 · 프로젝트 id 를 확인한다 — 승인 조건은 같다.
  workflow_dispatch:

permissions: {}

jobs:
  approve:
    # 재사용 쪽에도 같은 조건이 있다. 여기 두면 자동 머지가 실패 · 취소 · 건너뜀으로 끝난 실행에서 러너를 잡지 않는다.
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    uses: mongshell-io/claude-harness/.github/workflows/railway-approve.yml@main
    permissions:
      # contents: read — 재사용 쪽이 기본 브랜치의 맨 위 커밋을 읽는다.
      contents: read
    with:
      project_id: 00000000-0000-0000-0000-000000000000
    secrets:
      railway_token: ${{ secrets.RAILWAY_API_TOKEN }}
```

**저장소마다 달라도 되는 것**은 `project_id` 뿐이다. 러너는 기본값(GitHub 호스트 러너 — 이유는 워크플로 머리말)을 쓰고 `runner` 입력을 적지 않는다 — 트리거 · `if:` · `permissions` · `uses:` 는 전문 그대로 둔다.

- **concurrency 를 호출 파일에 두지 않는다** — 재사용 쪽 잡이 저장소 단위 concurrency 를 갖는다.
- 자동 머지 워크플로가 `.github/workflows/` 를 항상 거부하므로, 이 파일을 다는 PR · 고치는 PR 은 사람이 머지한다.
- 자동 머지 호출 파일의 `name:` 을 바꾸면 이 트리거가 끊긴다(승인이 멈춘다 — 배포가 다시 대기에 선다).

## 확인

1. secret 을 넣고 호출 파일 PR 을 머지한다.
2. Actions 에서 `railway-approve` 를 손으로 돌린다(`gh workflow run railway-approve.yml`). 로그 첫 줄이 토큰 종류를, 마지막 줄이 승인 건수를 말한다. 그때 기본 브랜치 맨 위 커밋에 승인 대기 배포가 있으면 승인까지 간다.
3. 다음 자동 머지 뒤 `railway-approve` 실행이 「승인: 배포 …」 를 남기고 Railway 배포가 빌드로 넘어가는지 본다.

잡이 빨갛게 끝나면(토큰 만료 · API 오류 · 승인 거부) 그 배포는 승인되지 않은 것이다 — Railway 콘솔에서 손으로 승인하거나, 원인을 고친 뒤 `railway-approve` 를 손으로 다시 돌린다.

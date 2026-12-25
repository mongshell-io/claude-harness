# mongshell-seller

셀러 운영 에이전트 플러그인. 개발 하네스(`mongshell-dev`)가 코드 작업의 절차라면, 이쪽은 **운영 자료를 읽고 사람이 결정할 거리를 추리는** 일을 에이전트 여럿에게 나눠 맡긴다.

| 구성 | 역할 |
|---|---|
| `skills/weekly-review/SKILL.md` | 주간 운영 회의의 진행 — 분석 → 검증 → 되돌림 → 제안 → 게시. 주장 형식과 공통 규칙의 권위 |
| `agents/ad-analyst.md` · `stock-analyst.md` · `product-analyst.md` | 분석가 — 각자 자기 영역의 읽기 도구만 가진다 |
| `agents/claim-verifier.md` | 검증자 — 주장을 같은 도구로 다시 조회해 대조한다. 주장을 고치지 않는다 |
| `agents/action-proposer.md` | 제안자 — 통과한 주장만으로 우선순위를 정한다. 운영 자료 도구가 없다 |
| `scripts/seller-review` | 채널 설정 · Slack 게시 · 회의 기록 저장과 읽기. Python 3 표준 라이브러리만 쓴다 |

## 구조

```
                 ┌─ ad-analyst ──────┐
weekly-review ───┼─ stock-analyst ───┼──▶ claim-verifier ──▶ action-proposer ──▶ Slack 채널
 (진행자)        └─ product-analyst ─┘        │  ▲
                        ▲                     │  │ 고쳐 온 주장만 다시
                        └── 되돌림(사유) ─────┘──┘   (한 주장 두 번까지)
```

### 왜 이렇게 나눴나

- **분석과 검증을 같은 에이전트가 하지 않는다.** 분석가는 "손볼 만한 것"을 찾으려 하므로 숫자를 유리하게 읽기 쉽다. 검증자는 주장만 받고(분석가의 설명은 받지 않는다) 출처를 직접 다시 조회한다.
- **분석가는 서로의 영역을 못 본다.** 도구 목록이 영역별로 다르다. 광고 분석가가 재고를 짐작해 섞는 것을 지시문이 아니라 권한으로 막는다. 영역을 가로지르는 판단(광고 늘림 판정인데 품절)은 제안자 한 곳에서만 한다.
- **제안자는 운영 자료를 조회하지 못한다.** 검증을 통과한 숫자만 쓰게 하려는 것이다. 가진 도구는 화면·버튼 이름을 확인하는 안내 도구뿐이다.
- **아무도 쓰지 못한다.** 어떤 에이전트의 도구 목록에도 수정 제안 저장 · 발주 초안 담기 · 파일 쓰기 · 셸이 없다. Slack 게시와 기록 저장만 진행자가 스크립트로 한다.
- **수량과 금액은 권하지 않는다.** 발주 수량 · 가격 · 광고 예산은 사람이 정한다. 회의는 방향과 근거까지만 낸다.

### 도구 권한

| 에이전트 | 도구 |
|---|---|
| `ad-analyst` | 광고 효율 |
| `stock-analyst` | 발주 관리 쪽 판매·재고 · 브리핑 · 품절 기회손실 · 재고 수불 |
| `product-analyst` | 대표 판매자 지위 · 반품 · 리뷰 요약 |
| `claim-verifier` | 위 읽기 도구 전부 |
| `action-proposer` | 기능 안내 |

정확한 도구 이름은 각 에이전트의 frontmatter `tools` 가 권위다.

## 전제

- MCP 서버 `sellcaddie`(셀캐디) 가 세션에 연결돼 있어야 한다. `gambau`(감바우) 는 지금 재고의 기준 자료다 — 없으면 재고 분석가는 "지금 품절"을 주장하지 않고 끝난 품절의 놓친 크기만 내며, 그 사실을 글에 적는다. 두 서버 모두 사용자 범위(user scope)로 연결해 두면 어느 폴더에서 돌려도 붙는다.
- Slack 은 `mongshell-ops` 와 같은 봇(**Mongshell-Claude**)과 같은 키체인 항목을 쓴다(클라우드에서는 키체인 대신 환경의 network secret — 「클라우드 예약 작업으로 돌리기」) — 토큰 셋업은 [mongshell-ops README](../mongshell-ops/README.md) 「새 PC 셋업」 2번. Slack MCP 커넥터는 다른 워크스페이스에 묶여 있을 수 있어 쓰지 않는다.

## 셋업

1. 플러그인 설치

   ```
   /plugin marketplace update mongshell
   /plugin install mongshell-seller@mongshell
   ```

2. 결과를 받을 Slack 채널에 봇을 초대한다 — 그 채널에서 `/invite @Mongshell-Claude`.

3. 채널을 정한다(이름 또는 채널 ID). 설정은 `~/.claude/mongshell-seller/config.json` 에 저장된다. 아래는 이 저장소 루트에서 실행하는 꼴이고, 설치본만 있는 PC 에서는 플러그인 캐시(`~/.claude/plugins/cache/mongshell/mongshell-seller/<버전>/`) 아래의 같은 스크립트를 부른다.

   ```bash
   plugins/mongshell-seller/scripts/seller-review channel <채널 이름>
   ```

   환경 변수 `SELLER_REVIEW_CHANNEL`(채널 ID)이 있으면 설정 파일보다 먼저 쓴다. 채널 목록을 읽을 권한이 봇에 없으면 스크립트가 채널 ID 를 직접 달라고 한다.

4. 봇 권한을 확인한다 — [api.slack.com/apps](https://api.slack.com/apps) › Mongshell-Claude › OAuth & Permissions › Bot Token Scopes. 모자라면 더하고 워크스페이스에 다시 설치한다(토큰은 그대로다).
   - `files:write` — 회의 기록과 이미지 카드를 올린다.
   - `files:read` — 지난 회의 기록을 읽는다.

## 실행

- 직접: `/mongshell-seller:weekly-review` — 올리지 않고 보기만 하려면 `/mongshell-seller:weekly-review dry-run`.
- 매주: Claude 앱의 예약 작업에 위 명령을 프롬프트로 넣는다. PC 예약 작업은 이 PC 에서 돌므로 PC 가 깨어 있고 앱이 열려 있어야 한다. PC 없이 돌리려면 아래 「클라우드 예약 작업으로 돌리기」.

채널에는 **한눈에 보기** 이미지 한 장(할 일마다 요약 · 대상 · 첫 지표)이 올라가고, 그 글의 스레드에 할 일마다 **지표 카드** 이미지와 할 일 전문 · 근거 · 단서가 붙는다. 막대의 세로선이 기준(리드타임 · 손익분기 등)이고, 색은 값 ÷ 기준이다 — 빨강 절반 미만 · 주황 기준 미만 · 초록 기준 이상(작을수록 좋은 지표는 반대로, 기준의 1.5배까지 주황).

이미지 카드에는 둘이 필요하다 — 없으면 같은 내용이 글 카드(이모지 막대)로 올라가고, 스크립트가 사유를 stderr 에 적는다.

- 돌리는 기기의 Chrome 계열 브라우저(Chrome · Edge · Chromium · Brave) — 카드를 그린다. 다른 경로는 `SELLER_REVIEW_BROWSER`, 그다음 `CHROME_PATH`.
- 봇의 `files:write` 권한(셋업 4번).

회의 기록은 회의 글의 스레드에 `weekly-review-<날짜>.json` 파일로 남는다. 다음 회의가 채널에서 이 봇이 올린 직전 기록을 읽어 지난 조치의 숫자가 어떻게 변했는지 추적한다 — 파일을 지우면 그 회의는 추적되지 않는다. PC 와 클라우드가 같은 채널을 쓰면 기록도 이어진다.

## 클라우드 예약 작업으로 돌리기

클라우드 예약 작업은 실행마다 새 Linux 환경에서 돈다. 키체인도 설정 파일도 없으므로 환경에 아래를 둔다. 「전제」 의 MCP 서버와 이 플러그인도 그 세션에 있어야 한다.

| 환경 설정 | 값 |
|---|---|
| network secret | 허용 사이트 `*.slack.com`, 헤더 `Authorization`, 접두어 `Bearer`, 값은 봇 토큰 |
| 환경 변수 | `SELLER_REVIEW_CHANNEL` = 채널 ID |
| setup script | 아래 한 줄 |

```bash
(apt-get update && apt-get install -y fonts-noto-cjk fonts-noto-color-emoji) || true
```

- network secret 이 그 호스트의 접속도 함께 연다 — 허용 도메인을 따로 넣지 않는다. 허용 사이트는 `*.slack.com` 하나다(`slack.com` 을 같이 넣으면 거절되고, 이 규칙은 하위 호스트에만 토큰을 붙인다). 그래서 스크립트는 API 를 `www.slack.com` 으로 부른다.
- 토큰은 프록시가 Slack 요청에 붙인다 — 스크립트는 macOS 가 아니면 `Authorization` 헤더 없이 보낸다. 봇 토큰을 환경 변수에 넣지 않는다(환경 사용자 모두에게 보이고, 스크립트도 읽지 않는다).
- setup script 는 한글 · 이모지 글꼴을 깐다. 글꼴이 없으면 이미지 카드의 한글이 깨질 수 있다.
- `not_authed` · `invalid_auth`(종료 코드 4)는 network secret 이, 네트워크 오류(`URLError`)는 network secret 의 허용 사이트(`*.slack.com`)가 빠졌거나 틀렸다는 신호다.

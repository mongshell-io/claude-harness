---
role: "`gh pr` · `gh issue` 등이 GraphQL 차단으로 거부되는 세션(클라우드 세션)에서 스킬의 gh 명령을 대신하는 REST 호출 목록"
kind: operational
non_goals:
  - "각 명령을 언제 · 왜 부르는가 (그 명령이 적힌 스킬 본문)"
  - "라벨 · 브랜치 · 머지 정책 (create-issue 스킬 · pr 스킬 · 루트 CLAUDE.md 코어)"
---

# gh 명령의 REST 대체

스킬 본문의 `gh pr` · `gh issue` · `gh label` · `gh release` 명령은 GitHub GraphQL 을 쓴다. 클라우드 세션은 GraphQL 을 막아 이 명령들이 `HTTP 403: GitHub GraphQL is not available …` 로 끝난다. **그 오류를 받았을 때만** 아래 목록의 같은 항목으로 바꿔 부르고, 그 세션에서는 이후 명령도 처음부터 이 목록으로 부른다. 오류가 없으면 본문 명령을 그대로 쓴다. 절차 · 판정 · 출력 형식은 바뀌지 않는다.

`{owner}/{repo}` 는 그대로 적는다 — `gh api` 가 현재 저장소로 채운다. `<…>` 만 값으로 바꾼다.

## 조회

- `gh issue list --search "<검색어>"`
  → `gh api -X GET search/issues -f q='repo:<owner>/<repo> is:issue is:open <검색어>' --jq '.items[] | {number, title, state, labels: [.labels[].name]}'`
- `gh issue list --label <라벨>`
  → `gh api 'repos/{owner}/{repo}/issues?state=open&labels=<라벨>&per_page=100' --jq '.[] | select(.pull_request | not) | {number, title}'`
- `gh issue list --milestone "<제목>" --state <상태>`
  → `gh api 'repos/{owner}/{repo}/issues?milestone=<번호>&state=<상태>&per_page=100' --jq '.[] | select(.pull_request | not) | {number, title, body, labels: [.labels[].name]}'`
- `gh issue view <N>`
  → `gh api 'repos/{owner}/{repo}/issues/<N>' --jq '{number, title, body}'`
- `gh pr list --head <브랜치>`
  → `gh api 'repos/{owner}/{repo}/pulls?state=open&head={owner}:<브랜치>' --jq '.[].html_url'`
- `gh pr view <N> --json …`
  → `gh api 'repos/{owner}/{repo}/pulls/<N>' --jq '{url: .html_url, number, title, state, headRefName: .head.ref}'`
- `gh label list`
  → `gh api 'repos/{owner}/{repo}/labels?per_page=100' --jq '.[].name'`
- `gh release list`
  → `gh api 'repos/{owner}/{repo}/releases?per_page=10' --jq '.[].tag_name'`
- `gh release view <태그>`
  → `gh api 'repos/{owner}/{repo}/releases/tags/<태그>' --jq '{html_url, body}'`

주의:

- 이슈 목록 API 는 PR 도 함께 준다 — `select(.pull_request | not)` 를 빼지 않는다.
- 마일스톤은 제목이 아니라 **번호**로 거른다. 번호는 `gh api 'repos/{owner}/{repo}/milestones?state=all&per_page=100' --jq '.[] | {number, title}'` 로 찾는다.
- 한 번에 100건까지다. 거르기 전 응답이 100건이면 `&page=2` 부터 이어서 읽는다.

## 쓰기

본문은 스킬이 정한 대로 `BODY` 변수를 거친다. 문자열은 `-f`(그대로 보냄), 숫자 · `null` 은 `-F` 다.

- `gh issue create`
  → `gh api 'repos/{owner}/{repo}/issues' -f title='<제목>' -f body="$BODY" -f 'labels[]=<라벨>' --jq .html_url` — 라벨마다 `-f 'labels[]=…'` 하나, 마일스톤은 `-F milestone=<번호>`
- `gh issue edit <N> --add-label <라벨>` · `gh pr edit <N> --add-label <라벨>`
  → `gh api 'repos/{owner}/{repo}/issues/<N>/labels' -f 'labels[]=<라벨>'` (PR 도 `issues` 경로)
- `gh issue edit <N> --remove-label <라벨>`
  → `gh api -X DELETE 'repos/{owner}/{repo}/issues/<N>/labels/<라벨>'`
- `gh issue edit <N> --milestone "<제목>"` · `--remove-milestone`
  → `gh api -X PATCH 'repos/{owner}/{repo}/issues/<N>' -F milestone=<번호>` · `-F milestone=null`
- `gh pr create`
  → `gh api 'repos/{owner}/{repo}/pulls' -f base=main -f head='<브랜치>' -f title='<제목>' -f body="$BODY" --jq '{url: .html_url, number}'`
- `gh pr edit <N>` (제목 · 본문)
  → `gh api -X PATCH 'repos/{owner}/{repo}/pulls/<N>' -f title='<제목>' -f body="$BODY"`
- `gh pr merge <N> --squash`
  → `gh api -X PUT 'repos/{owner}/{repo}/pulls/<N>/merge' -f merge_method=squash`
- `gh release create <태그>`
  → `gh api 'repos/{owner}/{repo}/releases' -f tag_name='<태그>' -f name='<태그>' -f body="$NOTES" --jq .html_url`

주의:

- 라벨을 붙이기 전에(이슈를 만들며 다는 라벨 포함) `gh api 'repos/{owner}/{repo}/labels/<라벨>' --silent` 로 있는지 본다. 없으면(404) 붙이지 않고 본문의 「라벨 붙이기 실패」 로 다룬다 — `gh … --add-label` 과 달리 REST 는 없는 라벨을 새로 만들 수 있다.
- 이미 있는 릴리스를 또 만들면 REST 는 HTTP 422 와 `already_exists` 코드로 답한다 — 본문의 「already exists」 와 같은 경우로 본다.

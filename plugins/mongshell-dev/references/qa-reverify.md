---
role: "/qa 재검증 모드의 절차 — 직전 라운드의 findings 를 고친 직후 재호출했을 때 범위를 줄여 다시 검증하는 법."
kind: operational
non_goals:
  - "어떤 검증이 언제 도는가 (qa 스킬 Step 1 조건표)"
  - "리포트 본문 형식 · marker 블록 (qa 스킬 Step 5)"
  - "P2 를 어떻게 다루는가 (qa 스킬 「P2 처리」)"
---

# /qa 재검증 (findings 수정 후 재호출)

**동일 브랜치·동일 사이클 흐름**에서 직전 `/qa` 라운드의 findings 를 수정한 직후 재호출하는 경우에만 읽는다. 그 밖의 호출에서는 이 파일을 읽지 않는다. 아래에서 「Step N」 은 qa 스킬 본문(SKILL.md)의 Step 이다.

## 트리거 판정

다음이 모두 충족될 때 "재검증 모드" 로 진입한다:
1. 직전 /qa 라운드가 이번 세션에서 실행됐다 (결과가 메모리에 있음). 세션 재시작 등으로 직전 라운드 findings 를 신뢰 가능하게 확보할 수 없으면 항상 일반 /qa 다.
2. 직전 라운드 이후의 변경이 그 findings 의 수정뿐이다 (신규 기능 추가 없음).
3. 아래 명령이 폴백 문구를 내지 않는다.

```bash
# 직전 /qa 라운드 이후 바뀐 파일(커밋한 것 + 아직 커밋하지 않은 것)을 뽑는다.
# 직전 SHA 파일이 없거나 · 그 SHA 가 지금 브랜치의 조상이 아니거나(rebase · 브랜치 전환) · 바뀐 파일이 없으면
# 빈 목록으로 조용히 통과하지 않고 폴백 문구를 낸다.
QA_TMP="/tmp/qa-$(basename "$(git rev-parse --show-toplevel)")"
LAST_QA_SHA=$(cat "$QA_TMP.last-sha" 2>/dev/null)
if [ -n "$LAST_QA_SHA" ] && git merge-base --is-ancestor "$LAST_QA_SHA" HEAD 2>/dev/null; then
  rm -rf "$QA_TMP" && mkdir -p "$QA_TMP"   # 직전 라운드 산출물을 지운다 — 재검증에서는 qa 스킬 Step 1 의 init 을 다시 돌리지 않는다
  git diff "$LAST_QA_SHA" --name-only --diff-filter=d > "$QA_TMP/reverify-changed.txt"
  [ -s "$QA_TMP/reverify-changed.txt" ] || echo "직전 라운드 이후 바뀐 파일 없음 — 일반 /qa 로 폴백"
else
  echo "직전 QA SHA 없음 또는 조상 아님 — 일반 /qa 로 폴백"
fi
```

조건을 충족하지 않으면 일반 /qa 절차(Step 0~6)를 그대로 실행한다.

## 생략 조건 (reviewer 재호출 자체를 생략)

수정이 **표현·한 줄 수준의 기계적 텍스트 변경**(변수명 오타 수정, 주석 문구 교정, 공백 정리 등 검증 대상 의미 변화 없음)이면:
- reviewer 재호출을 생략한다.
- developer 완료 보고 + 오케스트레이터 spot-check(해당 라인 직접 확인)로 갈음한다.
- toolchain(typecheck/test/lint) 은 코드 변경이면 정상 실행한다. 정적 검사 전수는 코드 · 문서 무관하게 정상 실행한다.

## 범위 축소 절차

생략 조건에 해당하지 않으면 다음을 실행한다.

**1. 수정 diff 도메인 산출**

「트리거 판정」 의 명령이 만든 `$QA_TMP/reverify-changed.txt` 가 입력이다.

**2. 도메인 매칭**

수정 diff 파일 목록(`reverify-changed.txt` — `git diff $RANGE` 가 아니다)을 Step 1 과 동일한 split(하네스 루트 유도 포함. 그 블록의 init `rm -rf` 는 다시 돌리지 않는다)으로 재분류해 하네스 README "Reviewer 라우팅" 표로 매칭한다 — 닿은 도메인의 reviewer 만 재실행하고, 닿지 않은 도메인의 직전 라운드 결과는 그대로 승계한다. `security-reviewer` 는 실질 delta(새 로직·새 파일·의미 변경) + (`--branch`/`--security`) 조건 충족 시에만 재실행.

**3. reviewer 프롬프트 제한**

재검증 reviewer 호출 시 프롬프트에 다음을 명시한다:

```
재검증 호출입니다. 전체 재검증 금지.
확인 사항:
1. 직전 P0 · P1 의 반영 정확성 확인 — 아래 목록의 각 항목이 수정됐는지 확인.
2. 신규 위반만 보고 — 직전 findings 에 없던 새로운 문제만 보고.

직전 P0 · P1 (P2 는 고치지 않으므로 싣지 않는다):
<직전_라운드_P0_P1_목록>

출력:
- 새 finding 은 파일:line 과 근거를 함께 적는다 — 고치는 쪽이 이유를 다시 찾지 않아도 되게.
- 수정이 확인된 항목은 항목당 한 줄로만 적는다.
- 끝에 요약 카운트(P0/P1/P2/Pre-existing 건수).
```

**4. 풀 검증 항목 승계 원칙**

security-reviewer / build 등 `--branch` 전용 항목은 재검증 라운드에서 기본 재실행하지 않는다. 실질 delta(새 로직·새 파일·의미 변경)가 있을 때만 재실행한다.

단, browser 검증은 다르다 — 직전 라운드에서 P0 · P1 이 난 화면 · 핵심 흐름과, 수정 diff 가 「핵심 흐름」 표의 「소스」 칸에 걸린 행은 다시 밟는다. 다시 밟지 못했으면 그 P0 · P1 은 해소되지 않은 것으로 센다.

## marker 합성 판정

재검증 모드의 marker 기록 조건: "풀 라운드 1회 + 후속 재검증(들)" 의 합성 결과로 P0==0 이면 최종 HEAD 에 기록한다. 리포트 헤더에 "합성 판정 (풀 라운드 + 재검증 N회)" 임을 명시한다.

marker 내용은 Step 5 와 동일한 형식이다 — 개수는 승계 도메인 + 재실행 도메인의 합성값, 위험 경로 · 사람이 머지 줄은 같은 스크립트([`scripts/risk-paths.sh`](../scripts/risk-paths.sh)) 패턴으로 `RANGE=main...HEAD` 에서 다시 계산한다 (수정 diff 범위 `LAST_QA_SHA..HEAD` 가 아니다 — PR 전체의 위험이므로).

## 재검증 리포트 헤더

```markdown
## QA 재검증 리포트 — YYYY-MM-DD
**모드**: 재검증 (직전 풀 라운드 SHA: <sha>)
**판정**: 합성 (풀 라운드 + 재검증 N회)
**승계 도메인**: <직전 결과 그대로 승계된 도메인 목록>
**재실행 도메인**: <이번에 재실행된 reviewer 목록>
```

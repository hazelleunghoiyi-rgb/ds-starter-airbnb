---
kind: tokens
revision: 1
status: approved
source_url: https://www.figma.com/design/xWDFTD0yqu0S1CpVekp0ya/Airbnb-UI-Kit--Community-?node-id=245-3518&m=dev
palette_hash: fd33d71e96ab219061f7a6b36839cfd9d82bedd4afc1690578e8c39bb08ed8d6
content_hash: e0e1b235d24dc42101e7cf368f14d7e0ac2579995c0682f2001117cd309ee2bd
open_questions: 0
---
# 학생 색 역할 제안

학생 Figma 파일/노드·조회 시점: `xWDFTD0yqu0S1CpVekp0ya` 노드 `245:3518`, 2026-12-09 가져옴 (`.ds/figma-variables.json`). 색 20개, layout 값 0개. Gradient 01·02·03은 Figma가 값을 보내지 않아 토큰을 만들지 않았고, 부품 계획의 Gradient converted 줄에서 다룬다.

역할 선택의 근거와 학생이 결정할 질문: Figma는 이 노드에서 semantic 역할을 선언하지 않았다(20개 색이 전부 primitive로 계산됨). 그래서 아래 15개 역할 매핑은 전부 AI 제안이다. 근거는 Figma 색 이름(Shade·Neutral·Primary·Accent·Error·Link·Discounts)과 Airbnb UI Kit의 용례, 그리고 흰 바탕 위 대비비다.

글자는 기본값을 유지한다(가져온 SF Pro 텍스트 스타일 2개는 `--text-type-*`로만 들어갔고 기존 텍스트 역할은 그대로). 글자 질문은 이 계획의 미해결 수에 넣지 않는다.

Figma 이름이 곧 용도인 색은 그 이름을 따라 배정했다: Primary 02 → primary, Error 02 → danger, Link → info, Discounts(유일한 초록) → success. 무채색 램프(#F7F7F7 → #222222)는 밝기 순서대로 bg·surface·border·text 역할에 나눠 썼다. 팔레트에 주황·노랑이 없어서 warning만 남는 따뜻한 색을 재사용한다(아래 근거 참고).

<!-- token-mappings:start -->
| 역할 | 학생 primitive | 가져온 Figma 노드 번호 (예: 0:1) | 원시 값 | 근거 |
|---|---|---|---|---|
| bg | shade-01 | 245:3518 | #FFFFFF | Figma가 Shade 01로 선언한 가장 밝은 무채색. Airbnb 키트의 화면 바탕이 흰색이라 bg로 제안 |
| surface | neutral-01 | 245:3518 | #F7F7F7 | 흰 바탕과 한 단계 차이 나는 가장 밝은 회색(Neutral 01). 키트에서 구역·카드 바탕용 회색으로 쓰임 |
| surface-raised | shade-01 | 245:3518 | #FFFFFF | #F7F7F7 surface 위에 올라오는 카드·모달은 흰색. bg와 같은 primitive를 다시 쓰는 이유는 띄운 면과 화면 바탕이 같은 흰색이기 때문 |
| border | neutral-03 | 245:3518 | #DDDDDD | 키트의 기본 헤어라인 구분선 색(Neutral 03). 흰 바탕·#F7F7F7 위 모두에서 옅게 보임 |
| border-strong | neutral-06 | 245:3518 | #B0B0B0 | 입력창 테두리처럼 더 진해야 하는 구분선(Neutral 06). border(#DDDDDD)보다 두 단계 진하고 흰 바탕 대비 2.4:1로 보임 |
| text | shade-02 | 245:3518 | #222222 | 키트의 본문 글자 색(Shade 02). 흰 바탕 대비 15.9:1, #F7F7F7 대비 14.9:1 |
| text-secondary | neutral-07 | 245:3518 | #717171 | 보조 글자 색(Neutral 07). 흰 바탕 4.88:1, #F7F7F7 위 4.56:1로 본문 기준(4.5:1) 통과 |
| text-disabled | neutral-05 | 245:3518 | #C2C2C2 | 비활성 글자(Neutral 05). 대비 기준이 면제되는 역할이라 일부러 옅게 둠 |
| primary | primary-02 | 245:3518 | #FF385C | Figma가 Primary로 선언한 브랜드 색(에어비앤비 Rausch). 두 Primary 중 더 선명한 쪽을 기본 상태로 제안 |
| primary-hover | primary-01 | 245:3518 | #F6475F | Figma가 Primary로 선언한 다른 단계. 팔레트에 #FF385C보다 진한 브랜드 빨강이 없어서 남은 Primary 단계를 hover로 제안 |
| primary-active | accent-02 | 245:3518 | #D03660 | 눌린 상태를 보여 줄 수 있는 가장 진한 따뜻한 색(Accent 02). primary보다 어두워 눌림이 보임 |
| on-primary | shade-01 | 245:3518 | #FFFFFF | #FF385C 위에는 흰 글자가 표준. 대비 3.52:1로 큰 글자·굵은 글자(3:1)는 통과하고 일반 본문(4.5:1)은 미달이라 대비표에 경고로 남음 |
| danger | error-02 | 245:3518 | #C13515 | Figma가 Error로 선언한 색. 흰 바탕 대비 5.9:1로 본문 통과 |
| success | discounts | 245:3518 | #008A05 | Figma가 Discounts로 선언한 팔레트의 유일한 초록. 할인·긍정 상태에 쓰이는 색이라 success로 제안. 흰 바탕 대비 4.6:1 |
| warning | accent-02 | 245:3518 | #D03660 | 팔레트에 주황·노랑이 없어 경고 색으로 쓸 만한 남은 따뜻한 색이 이것 하나다. danger(#C13515)와는 다른 색이고 흰 바탕 대비 5.6:1로 본문 통과. primary-active와 같은 primitive를 다시 쓰는 이유도 같다(진한 따뜻한 색이 하나뿐) |
| info | link | 245:3518 | #004CC4 | Figma가 Link로 선언한 팔레트의 유일한 파랑. 링크·정보 상태에 쓰임. 흰 바탕 대비 8.4:1 |
<!-- token-mappings:end -->

<!-- token-contrast:start -->
Normal text needs 4.5:1; disabled text is exempt. Colors are never adjusted automatically.
| Text | Background | Contrast | Result |
|---|---|---|---|
| text | bg | 15.91:1 | pass |
| text | surface | 14.85:1 | pass |
| text | surface-raised | 15.91:1 | pass |
| text-secondary | bg | 4.88:1 | pass |
| text-secondary | surface | 4.56:1 | pass |
| text-secondary | surface-raised | 4.88:1 | pass |
| text-disabled | bg | 1.78:1 | disabled (exempt) |
| text-disabled | surface | 1.66:1 | disabled (exempt) |
| text-disabled | surface-raised | 1.78:1 | disabled (exempt) |
| on-primary | primary | 3.52:1 | warning |
| on-primary | primary-hover | 3.51:1 | warning |
| on-primary | primary-active | 4.80:1 | pass |
| danger | bg | 5.54:1 | pass |
| danger | surface | 5.18:1 | pass |
| warning | bg | 4.80:1 | pass |
| warning | surface | 4.48:1 | warning |
| success | bg | 4.53:1 | pass |
| success | surface | 4.23:1 | warning |
| info | bg | 7.42:1 | pass |
| info | surface | 6.92:1 | pass |
<!-- token-contrast:end -->

## 학생 검토

- 미해결 질문 0개: 학생 답변을 아래에 기록했고 open_questions를 0으로 줄였다.
- Q: AI가 제안한 15개 역할 표를 그대로 쓸까요? (바꾸려면 어느 역할을 어떤 색으로 바꿀지만 알려 주세요) → A: "Use these roles (Recommended)"를 선택 — 15개 역할 전부 제안표 그대로 적용. warning이 주황이 아니라 #D03660을 재사용하는 것과 on-primary 대비 3.52:1 경고를 대화창에서 확인하고 승인함 (AI proposal, chosen in chat)
- `pnpm ds:apply-token-plan docs/plans/tokens.md --prepare`로 대비표와 해시를 고정한다. 이 명령은 승인하지 않는다.
- 준비 뒤 AI가 역할→색을 대화창에 짧게 요약하고 "Approve revision 1" / "Change something"으로 승인을 묻는다. 학생이 승인을 고른 뒤에만 AI가 `status: approved` 한 줄을 쓰고 `pnpm ds:apply-token-plan docs/plans/tokens.md`를 실행한다.
- 승인 뒤 내용 변경은 새 revision과 재검토가 필요하다.

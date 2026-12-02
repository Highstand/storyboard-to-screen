# storyboard-to-screen

기획자가 준 화면설계서(스토리보드) PDF에서 출발해, 디자이너가 시안과 프로토타입을 만들고 검수까지 하는 흐름을 묶은 플러그인이에요.

## 전체 흐름

```
화면설계서 PDF
  ├─ ① 정리 (screen-spec)        → output/<PDF 파일명>_screen-spec.md
  │    ◆ 확인 1: '꼭 확인' 질문에 기획 답을 받았나요?
  ├─ ② 시안 (screen-design)      → 피그마 '<프로젝트명> 시안' + output/<프로젝트명>_screen-design.md
  │    ◆ 확인 2: 이 시안대로 프로토타입을 만들까요?
  ├─ ③ 프로토타입 (screen-design) → prototype/index.html
  └─ ④ 검수 (design-check)       → output/<프로젝트명> 시안·구현 검토.md
       ◆ 확인 3: 지금 고칠까요, 판단 기록(output/<프로젝트명>_판단기록.md)으로 남길까요?
```

스킬 3개를 `/storyboard-to-screen` 명령어로 이어서 실행해요. 단계 사이 결과는 파일로 넘기고, ◆ 지점에서는 객관식 질문 카드로 확인을 받아요. 진행 상황은 `output/<프로젝트명>_진행.md`에 남아서 멈춘 곳부터 이어서 할 수 있어요.

## 들어 있는 것

스킬 3개와, 그 셋을 이어서 실행하는 명령어 1개가 들어 있어요.

| 구성 | 하는 일 |
|---|---|
| `/storyboard-to-screen` 명령어 | 지휘. 세 스킬을 순서대로 부르고 확인 지점마다 질문 카드로 물어요. Figma 연결도 시작할 때 확인해요. |
| `screen-spec` 스킬 | 화면설계서 PDF를 디자이너용 `screen-spec.md`로 정리해요(화면·UI 요소·상태 4종·인터랙션·원문 문구·기획 질문). |
| `screen-design` 스킬 | 팀 디자인 시스템의 컴포넌트·변수만으로 피그마 시안을 그리고, 확인받은 뒤 모바일 HTML 프로토타입을 만들어요. |
| `design-check` 스킬 | screen-spec.md 기준으로 시안과 구현 화면을 검수해요. |

## 필요한 것

**Figma 연결이 필요해요.** 이 플러그인에는 Figma 커넥터(`.mcp.json`)가 들어 있지 않고 자동으로 설치하지도 않아요. 아래 둘 중 하나만 되어 있으면 돼요.

- Figma 공식 플러그인 (`claude plugin install figma@claude-plugins-official` 후 `/mcp`에서 figma 로그인) — Figma 커넥터와 `figma-use`·`figma-generate-design` 스킬이 함께 들어 있어요
- 또는 claude.ai의 Customize → Connectors에서 Figma 연결

연결이 안 되어 있으면 `/storyboard-to-screen`이 ② 시안 앞에서 멈추고 연결 방법을 안내해요.

## 규칙 요약

- 설계서에 없는 요소·문구·상태는 지어내지 않고 `미정의`로 두고 질문으로 올려요.
- 문구는 원문 그대로 옮겨요.
- '디자인 전에 꼭 확인'은 7건을 넘기지 않아요. 질문 번호는 한 번 붙이면 바꾸지 않아요.
- 시안 확인 전에는 프로토타입을 만들지 않고, 검수에서 고치는 건 확인을 받은 뒤에 해요.

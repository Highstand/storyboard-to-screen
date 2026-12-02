# storyboard-to-screen

기획자가 준 화면설계서(스토리보드) PDF에서 출발해, 디자이너가 시안과 프로토타입을 만들고 검수까지 하는 흐름을 담은 Claude Code 플러그인이에요.

## 전체 흐름

스킬 3개(`screen-spec` → `screen-design` → `design-check`)를 `/storyboard-to-screen` 명령어로 이어서 실행해요. 단계 사이 결과는 `output/` 폴더의 파일로 넘기고, ◆ 지점에서는 객관식 질문 카드로 확인을 받은 뒤 다음 단계로 가요.

```
화면설계서 PDF
  │
  ├─ ① 정리 ─ screen-spec ──────▶ output/<PDF 파일명>_screen-spec.md
  │    ◆ 확인 1: '디자인 전에 꼭 확인' 질문에 기획 답을 받았나요?
  │              (답은 screen-spec.md에 적고, 답 없는 건 시안에 메모로 남겨요)
  │
  ├─ ② 시안 ─ screen-design ────▶ 피그마 '<프로젝트명> 시안' 페이지
  │                                 output/<프로젝트명>_screen-design.md
  │    ◆ 확인 2: 이 시안대로 프로토타입을 만들까요?
  │
  ├─ ③ 프로토타입 ─ screen-design ▶ prototype/index.html, prototype/img/
  │
  └─ ④ 검수 ─ design-check ─────▶ output/<프로젝트명> 시안·구현 검토.md
       ◆ 확인 3: 고칠 것을 지금 고칠까요, 판단 기록으로 남길까요?
                 (기록을 고르면 output/<프로젝트명>_판단기록.md)
```

진행 상황은 `output/<프로젝트명>_진행.md`에 남아서, 중간에 멈춰도 `/storyboard-to-screen`을 다시 실행하면 끝나지 않은 단계부터 이어서 해요.

## 들어 있는 것

스킬 3개와, 그 셋을 이어서 실행하는 명령어 1개가 들어 있어요. Claude Code의 목록에서는 명령어도 스킬과 함께 `storyboard-to-screen:storyboard-to-screen`으로 보여요.

| 구성 | 하는 일 |
|---|---|
| `/storyboard-to-screen` 명령어 | 지휘. 아래 세 스킬을 순서대로 부르고, 확인 지점마다 질문 카드로 묻고, 진행 파일을 관리해요. 시작할 때 Figma 연결도 확인해요. |
| `screen-spec` 스킬 | 화면설계서 PDF를 읽고 `output/<PDF 파일명>_screen-spec.md`를 만들어요. 화면 목록, 화면별 UI 요소·상태 4종(기본/빈/에러/로딩)·인터랙션·원문 문구, 원본 페이지 번호, 기획자 질문('디자인 전에 꼭 확인' 7건 이하 + '나중에 확인')을 정리해요. |
| `screen-design` 스킬 | screen-spec.md와 피그마 링크로 팀 디자인 시스템의 컴포넌트·변수만 써서 시안을 그려요. '꼭 확인' 답이 없는 부분은 메모로 남기고, 공통 팝업은 컴포넌트로 묶어 표로 알려줘요. 시안을 확인받은 뒤 디자인 시스템 변수 이름 그대로의 CSS 변수로 눌러볼 수 있는 모바일 HTML 프로토타입을 만들어요. |
| `design-check` 스킬 | screen-spec.md를 기준으로 피그마 시안과 구현 화면을 함께 검수해요. 구현 화면은 로컬 서버에서 직접 눌러보고, 찾은 것을 '고칠 것 · 맞출 것 · 정상(기획 미정)'으로 나눠 저장해요. |

## 필요한 것

- [Claude Code](https://claude.com/claude-code)
- **Figma 연결** — **이 플러그인에는 Figma 커넥터(`.mcp.json`)가 들어 있지 않고, 자동으로 설치하지도 않아요.** 아래 둘 중 하나만 되어 있으면 돼요.
  - Figma 공식 플러그인(`figma@claude-plugins-official`) — Figma 커넥터와 `figma-use`·`figma-generate-design` 스킬이 함께 들어 있어요
  - 또는 claude.ai의 Customize → Connectors에서 Figma 연결

`/storyboard-to-screen`은 시작할 때 Figma 연결을 확인해요. 연결이 안 되어 있으면 ① 정리까지만 하고 ② 시안 앞에서 멈춘 뒤 아래 방법을 안내해요.

```bash
claude plugin install figma@claude-plugins-official
```

그다음 Claude Code에서 `/mcp` → figma → 로그인해요(또는 claude.ai의 Customize → Connectors에서 Figma를 연결해요). 그리고 새 세션에서 `/storyboard-to-screen`을 다시 실행하면 ② 시안부터 이어서 해요.

## 설치

```bash
claude plugin marketplace add Highstand/storyboard-to-screen
```

```bash
claude plugin install storyboard-to-screen@figmatutor
```

Claude Code 안에서는 `/plugin marketplace add Highstand/storyboard-to-screen`, `/plugin install storyboard-to-screen@figmatutor` 두 줄로 해도 같아요.

플러그인 파일을 직접 올려야 하는 곳에서는 GitHub의 **Code → Download ZIP**으로 받은 ZIP을 그대로 올리면 돼요. ZIP 안의 `storyboard-to-screen-main/` 폴더 바로 아래에 `.claude-plugin/plugin.json`이 있어요.

## 써 보기

`example/` 폴더에 예시 화면설계서 PDF가 있어요. 작업 폴더에 `storyboard/` 폴더를 만들어 PDF를 넣고 실행해 보세요.

- 처음부터 끝까지: `/storyboard-to-screen` 명령어 (전체 이름 `/storyboard-to-screen:storyboard-to-screen`)
- 한 단계만 (스킬):
  - "storyboard 폴더의 화면설계서 정리해줘" → `screen-spec`
  - "screen-spec으로 피그마에 시안 그려줘" / "프로토타입 만들어줘" → `screen-design`
  - "피그마 시안이랑 구현 화면 검토해줘" → `design-check`

## 규칙 요약

- 설계서에 없는 요소·문구·상태는 지어내지 않고 `미정의`로 두고 질문으로 올려요.
- 문구는 원문 그대로 옮겨요.
- '디자인 전에 꼭 확인'은 7건을 넘기지 않아요. 질문 번호는 한 번 붙이면 바꾸지 않아요.
- 시안 확인 전에는 프로토타입을 만들지 않고, 검수에서 고치는 건 확인을 받은 뒤에 해요.

## 폴더 구조

저장소 맨 위가 곧 플러그인이에요. 마켓플레이스(figmatutor)도 같은 자리를 가리켜요(`source: "./"`).

```
.claude-plugin/marketplace.json      마켓플레이스(figmatutor)
.claude-plugin/plugin.json           플러그인
commands/storyboard-to-screen.md     지휘 명령어
skills/screen-spec/SKILL.md
skills/screen-design/SKILL.md
skills/design-check/SKILL.md
example/                             예시 화면설계서 PDF
```

## 라이선스

MIT — [LICENSE](LICENSE)

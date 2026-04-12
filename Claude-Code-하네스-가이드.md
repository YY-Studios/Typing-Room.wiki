# Claude Code 하네스 가이드

Claude Code를 이 프로젝트에서 최대한 활용하기 위한 자동화 환경 설정 모음입니다.
`.claude/` 폴더에 모든 설정이 들어 있으며, 저장소를 클론하면 자동으로 적용됩니다.

---

## 구성 요소

### Rules (`.claude/rules/`)
클로드가 항상 참조하는 프로젝트 컨벤션 규칙입니다.

| 파일 | 내용 |
|---|---|
| `fsd-architecture.md` | FSD 레이어 구조, 의존성 방향, 파일 네이밍 |
| `supabase-auth.md` | BFF 패턴, 커스텀 JWT, clientApi/serverApi 사용법 |
| `figma-to-component.md` | Figma MCP → 컴포넌트 변환 워크플로우 |
| `ai-generated-to-component.md` | Google AI Studio 등 AI 생성 코드 → 프로젝트 변환 워크플로우 |
| `accessibility.md` | 시맨틱 HTML, ARIA, 키보드 네비게이션, 색상 대비 기준 |
| `responsive.md` | 모바일 퍼스트, 터치 타겟, 브레이크포인트 기준 |
| `kidcore-design.md` | 키드코어 디자인 시스템 — 컬러, 타이포, 카드/버튼/태그 스타일 원칙 |
| `pub-only.md` | 퍼블 작업 규칙 — mock 데이터, TODO 주석, 스토어 연결 금지 |
| `theme-system.md` | 테마 시스템 — 소리+키보드+배경 데코 통합, 테마 추가 체크리스트 |
| `supabase-schema.md` | DB 테이블 스키마 (themes, theme_sounds, theme_decos 등) |
| `shared-ui-first.md` | 공통 UI 컴포넌트 우선 사용 규칙 |
| `wiki-sync.md` | 위키 업데이트 규칙 |

### Hooks (`.claude/settings.json`)
클로드가 특정 행동을 할 때 자동으로 실행되는 명령어입니다.

| 이벤트 | 대상 | 동작 |
|---|---|---|
| `PreToolUse` | Bash | `rm -rf`, `git push --force`, `git reset --hard` 실행 시 자동 차단 |
| `PostToolUse` | Write / Edit | 파일 수정 후 자동으로 ESLint fix → Prettier format 실행 |
| `Stop` | — | 작업 완료 시 Windows 토스트 알림 팝업 |

### Slash Commands (`.claude/commands/`)
대화창에 `/명령어`를 입력하면 클로드가 해당 작업을 수행합니다.

| 커맨드 | 설명 |
|---|---|
| `/check` | `pnpm lint` + `pnpm type-check` 순서로 실행하고 결과 리포트 |
| `/new-slice` | FSD 슬라이스 스캐폴딩 — 레이어·이름 입력받고 구조 생성 |
| `/a11y` | 현재 컴포넌트 접근성 감사 — ARIA, 키보드, 대비 등 리포트 |
| `/responsive` | 현재 컴포넌트 반응형 이슈 감사 — 고정 너비, 터치 타겟 등 리포트 |
| `/pub` | 퍼블 전용 모드로 컴포넌트 구현 — mock 데이터, 키드코어 디자인, barrel export 자동화 |
| `/kidcore` | 키드코어 UI 섹션 스캐폴딩 — card / section / page 유형 선택 |
| `/connect` | 퍼블 완료 컴포넌트의 TODO 주석을 실제 스토어/API로 연결 |
| `/ship` | 작업 마무리 — 이슈 생성 → 커밋 → PR → 위키 업데이트 |

### MCP 서버 (`.mcp.json`)
클로드가 외부 도구에 직접 접근할 수 있게 연결된 서버입니다.

| 서버 | 용도 |
|---|---|
| Figma Developer MCP | Figma 디자인 컨텍스트 읽기, 컴포넌트 변환 |

---

## 팀원 로컬 세팅

저장소 클론 후 아래 두 가지를 추가로 설정해야 합니다.

### 1. `.claude/settings.local.json` 생성
git에 올라가지 않는 로컬 전용 설정 파일입니다. (`.gitignore`에 포함됨)

```json
{
  "permissions": {
    "allow": ["*"]
  },
  "env": {
    "FIGMA_API_KEY": "여기에_본인_Figma_API_키_입력"
  }
}
```

> `"allow": ["*"]` — 모든 툴을 자동 승인합니다. 개인 로컬에서만 사용하세요.

Figma API 키 발급: [figma.com/settings](https://www.figma.com/settings) → Personal access tokens

### 2. `.env.local` 생성

```
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
JWT_SECRET=
KAKAO_CLIENT_ID=
KAKAO_CLIENT_SECRET=
KAKAO_REDIRECT_URI=
```

팀 채널에서 값 공유받아 입력하세요.

---

## 슬래시 커맨드 사용법

### `/check` — PR 올리기 전 품질 검사
lint 에러, 타입 에러를 한 번에 확인합니다. 자동 수정은 하지 않고 리포트만 출력합니다.

### `/new-slice` — 새 FSD 슬라이스 생성
클로드가 레이어(features/widgets/shared)와 슬라이스 이름을 물어본 뒤 dev-craft 패턴에 맞게 구조를 생성합니다.

### `/a11y` — 접근성 감사
현재 작업 중인 컴포넌트의 접근성 이슈를 리포트합니다.

- 시맨틱 HTML (div onClick → button 등)
- ARIA 누락 (aria-label, alt 등)
- 키보드 네비게이션 및 포커스 스타일
- 색상 대비

### `/responsive` — 반응형 감사
현재 작업 중인 컴포넌트의 모바일 대응 이슈를 리포트합니다.

- 고정 px 너비
- 44px 미만 터치 타겟
- hover 전용 인터랙션
- 가로 스크롤 위험 요소

---

## 디자인 → 코드 워크플로우

### Figma에서 가져올 때
1. Figma URL 공유 → 클로드가 `get_design_context`로 디자인 컨텍스트 자동 수집
2. `.claude/rules/figma-to-component.md` 규칙에 따라 FSD 구조로 변환

### AI 생성 코드 가져올 때 (Google AI Studio, v0 등)
1. 생성된 코드 파일 경로 공유
2. `.claude/rules/ai-generated-to-component.md` 규칙에 따라 변환
   - 외부 라이브러리 제거 (framer-motion → CSS animation 등)
   - 불필요한 비즈니스 로직 제거
   - 프로젝트 스택(Tailwind, FSD)으로 재작성

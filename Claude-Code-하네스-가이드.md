# Claude Code 하네스 가이드

Claude Code를 이 프로젝트에서 최대한 활용하기 위한 자동화 환경 설정 모음입니다.
`.claude/` 폴더에 모든 설정이 들어 있으며, 저장소를 클론하면 자동으로 적용됩니다.

---

## ⚠️ 팀원 필수 세팅 (PR 머지 후 바로 하세요)

Rules, Commands, Hooks는 git에 포함되어 **자동 적용**됩니다.
아래 두 가지는 **본인이 직접** 만들어야 합니다.

### 1. `.claude/settings.local.json` 생성
git에 올라가지 않는 로컬 전용 파일입니다. Figma API 키를 여기에 넣습니다.

```json
{
  "env": {
    "FIGMA_API_KEY": "여기에_본인_Figma_API_키_입력"
  }
}
```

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

## 구성 요소

### Rules (`.claude/rules/`)
클로드가 항상 참조하는 프로젝트 컨벤션 규칙입니다.

| 파일 | 내용 |
|---|---|
| `fsd-architecture.md` | FSD 레이어 구조, 의존성 방향, 파일 네이밍 |
| `supabase-auth.md` | BFF 패턴, 커스텀 JWT (Access+Refresh), clientApi/serverApi, CSRF 방지 |
| `supabase-schema.md` | Supabase 테이블 스키마 정의 |
| `figma-to-component.md` | Figma MCP → 컴포넌트 변환 워크플로우 |
| `ai-generated-to-component.md` | AI 생성 코드(v0, AI Studio 등) → 프로젝트 스택 변환 워크플로우 |
| `kidcore-design.md` | 키드코어 디자인 시스템 (컬러, 타이포, 컴포넌트 스타일) |
| `pub-only.md` | 퍼블 전용 작업 규칙 (mock 데이터, API 연결 금지) |
| `shared-ui-first.md` | 공통 UI 컴포넌트 우선 사용 규칙 |
| `theme-system.md` | 테마 = 소리 + 키보드 + 배경 데코 통합 규칙 |
| `api-testing.md` | API 라우트 작업 시 curl 테스트 필수 |
| `form-validation.md` | Zod + React Hook Form 패턴, 검증 케이스 보고 필수 |
| `wiki-sync.md` | 세션 마지막에 위키 업데이트 기준 및 방법 |

### Hooks (`.claude/settings.json`)
클로드가 특정 행동을 할 때 자동으로 실행되는 명령어입니다.

| 이벤트 | 대상 | 동작 |
|---|---|---|
| `PreToolUse` | Bash | `rm -rf`, `git push --force`, `git reset --hard` 실행 시 자동 차단 |
| `PostToolUse` | Write / Edit | 파일 수정 후 자동으로 ESLint fix → Prettier format 실행 |
| `PostToolUse` | Write / Edit | API 라우트(`src/app/api/`) 변경 감지 시 테스트 리마인더 출력 |
| `Stop` | — | 작업 완료 시 Windows 토스트 알림 표시 |

### Slash Commands (`.claude/commands/`)
대화창에 `/명령어`를 입력하면 클로드가 해당 작업을 수행합니다.

| 커맨드 | 설명 |
|---|---|
| `/check` | `pnpm lint` + `pnpm type-check` 순서로 실행하고 결과 리포트 |
| `/new-slice` | FSD 슬라이스 스캐폴딩 — 레이어·이름 입력받고 파일 생성 |
| `/pub` | 퍼블 전용 모드로 UI 컴포넌트 구현 |
| `/connect` | 퍼블 완료 컴포넌트에 스토어/API 연결 |
| `/kidcore` | 키드코어 스타일로 새 UI 섹션 스캐폴딩 |
| `/form` | Zod + React Hook Form 기반 폼 컴포넌트 스캐폴딩 |
| `/ship` | 이슈 생성 → 커밋 → PR → 위키 업데이트 워크플로우 |
| `/a11y` | 컴포넌트 접근성 감사 |
| `/responsive` | 컴포넌트 반응형 감사 |

### MCP 서버 (`.mcp.json`)
클로드가 외부 도구에 직접 접근할 수 있게 연결된 서버입니다.

| 서버 | 용도 |
|---|---|
| Figma Developer MCP | Figma 디자인 컨텍스트 읽기, 컴포넌트 변환 |

---

## 슬래시 커맨드 사용법

### `/check` — PR 올리기 전 품질 검사
```
/check
```
lint 에러, 타입 에러를 한 번에 확인합니다. 자동 수정은 하지 않고 리포트만 출력합니다.

### `/new-slice` — 새 FSD 슬라이스 생성
```
/new-slice
```
클로드가 레이어와 슬라이스 이름을 물어본 뒤 FSD 구조에 맞게 파일을 생성합니다.

### `/form` — 폼 컴포넌트 생성
```
/form 프로필 수정 폼
```
Zod 스키마 + React Hook Form 연결 폼 컴포넌트를 스캐폴딩합니다. 완료 시 검증 케이스 표도 함께 출력합니다.

### `/ship` — 작업 마무리
```
/ship
```
main 동기화 → 이슈 생성 → 커밋 → PR → 위키 업데이트를 순서대로 실행합니다.

### `/a11y` — 접근성 감사
```
/a11y
```
현재 컴포넌트를 아래 기준으로 검사합니다. 자동 수정은 하지 않고 리포트만 출력합니다:
- 시맨틱 HTML (div onClick → button)
- ARIA (icon-only 버튼 aria-label, alt 텍스트)
- 키보드 접근성 (focus-visible 스타일, focus trap)
- 색상 대비 (일반 텍스트 4.5:1, 큰 텍스트 3:1)
- 터치 타겟 최소 44×44px

### `/responsive` — 반응형 감사
```
/responsive
```
현재 컴포넌트를 모바일 퍼스트 기준으로 검사합니다:
- 고정 px 너비 (`w-[800px]` 등) 사용 여부
- hover only 인터랙션 (터치 기기 대응 누락)
- 모바일 최소 폰트 크기
- 수평 스크롤 유발 요소

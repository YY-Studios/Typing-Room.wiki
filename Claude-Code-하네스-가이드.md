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

### Hooks (`.claude/settings.json`)
클로드가 특정 행동을 할 때 자동으로 실행되는 명령어입니다.

| 이벤트 | 대상 | 동작 |
|---|---|---|
| `PreToolUse` | Bash | `rm -rf`, `git push --force`, `git reset --hard` 실행 시 자동 차단 |
| `PostToolUse` | Write / Edit | 파일 수정 후 자동으로 ESLint fix → Prettier format 실행 |

### Slash Commands (`.claude/commands/`)
대화창에 `/명령어`를 입력하면 클로드가 해당 작업을 수행합니다.

| 커맨드 | 설명 |
|---|---|
| `/check` | `pnpm lint` + `pnpm type-check` 순서로 실행하고 결과 리포트 |
| `/new-slice` | FSD 슬라이스 스캐폴딩 — 레이어·이름 입력받고 `ui/`, `model/`, `index.ts` 생성 |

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
    "allow": [
      "Bash(git *)",
      "Bash(gh *)"
    ]
  },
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

클로드가 레이어와 슬라이스 이름을 물어본 뒤 아래 구조를 생성합니다:

```
src/{layer}/{slice-name}/
├── ui/
├── model/
└── index.ts
```

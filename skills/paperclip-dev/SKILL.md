---
name: paperclip-dev
required: false
description: >
  로컬 Paperclip 인스턴스를 개발하고 운영합니다 — 서버 시작/중지, master에서
  업데이트 가져오기, 빌드 및 테스트 실행, worktree 관리, 데이터베이스 백업,
  문제 진단. Paperclip 코드베이스 자체를 작업하거나 실행 중인 인스턴스를
  건강하게 유지해야 할 때 사용하세요.
---

# Paperclip Dev

이 스킬은 로컬 Paperclip 인스턴스를 개발하고 운영하는 일상적인 워크플로를 다룹니다. `origin`이 `git@github.com:paperclipai/paperclip.git`을 가리키는 Paperclip 저장소 checkout 안에서 작업한다고 가정합니다.

> **OPEN SOURCE HYGIENE:** 이 저장소는 공개되어 있습니다. `origin`으로 push하는 모든 것은 발행물로 취급하세요. 시크릿, API 키, 토큰, 비공개 로그, PII, 고객 데이터, 또는 비공개로 유지해야 할 머신-로컬 구성을 절대 commit하거나 push하지 마세요. git history도 정돈된 상태로 유지하세요: 일회용 브랜치, 시끄러운 체크포인트 commit, 또는 upstream에 공유할 필요가 없는 투기적 작업을 push하지 마세요.

> **MANDATORY:** CLI 명령어 실행, 빌드, 테스트, worktree 관리 전에 반드시 Paperclip 저장소의 `doc/DEVELOPING.md`를 읽어야 합니다. 모든 `paperclipai` CLI 명령어와 그 옵션, 빌드/테스트 워크플로, 데이터베이스 작업, worktree 관리, 진단의 정식 레퍼런스입니다. 플래그나 옵션을 추측하지 마세요. 먼저 문서를 읽으세요.

## 자주 쓰는 명령어 (Quick Command Reference)

가장 일반적인 명령어들입니다. 전체 옵션 표와 자세한 내용은 `doc/DEVELOPING.md`를 참조하세요.

| 작업 | 명령어 |
|------|---------|
| 서버 시작 (첫 실행 또는 일반) | `npx paperclipai run` |
| 핫 리로드와 함께 개발 모드 | `pnpm dev` |
| 개발 서버 중지 | `pnpm dev:stop` |
| 빌드 | `pnpm build` |
| 타입 체크 | `pnpm typecheck` |
| 테스트 실행 | `pnpm test` |
| 마이그레이션 실행 | `pnpm db:migrate` |
| Drizzle 클라이언트 재생성 | `pnpm db:generate` |
| 데이터베이스 백업 | `npx paperclipai db:backup` |
| 상태 확인 (Health check) | `npx paperclipai doctor --repair` |
| 환경 변수 출력 | `npx paperclipai env` |
| 에이전트 하트비트 트리거 | `npx paperclipai heartbeat run --agent-id <id>` |
| 로컬에 에이전트 스킬 설치 | `npx paperclipai agent local-cli <agent> --company-id <id>` |

## Master에서 Pull 받기 (Pulling from Master)

```bash
git fetch origin && git pull origin master
pnpm install && pnpm build
```

스키마 변경이 적용되었다면 `pnpm db:generate && pnpm db:migrate`도 실행하세요.

## Worktree

Paperclip worktree는 git worktree와 격리된 Paperclip 인스턴스를 결합합니다. 각각 자체 데이터베이스, 서버 포트, 그리고 주(primary) 인스턴스에서 시드된 환경을 가집니다.

> **MANDATORY:** Worktree를 생성하거나 관리하기 전에 반드시 `doc/DEVELOPING.md`의 "Worktree-local Instances"와 "Worktree CLI Reference" 섹션을 읽어야 합니다. 그것이 모든 worktree 명령어와 그 옵션, seed 모드, 환경 변수에 대한 정식 레퍼런스입니다.

### Worktree를 언제 사용하는가 (When to Use Worktrees)

- 자체 Paperclip 환경이 필요한 기능 브랜치를 시작할 때
- 주 인스턴스를 오염시키지 않고 병렬 에이전트 작업을 실행할 때
- 머지 전에 격리 상태에서 Paperclip 변경 사항을 테스트할 때

### 명령어 개요 (Command Overview)

CLI는 두 단계 구조입니다 (전체 옵션 표는 `doc/DEVELOPING.md`를 참조):

| 명령어 | 목적 |
|---------|---------|
| `worktree:make <name>` | Worktree + 격리된 인스턴스를 한 번에 생성 |
| `worktree:list` | Worktree와 그 Paperclip 상태 목록 |
| `worktree:merge-history` | Worktree 간 issue 히스토리 미리보기/가져오기 |
| `worktree:cleanup <name>` | Worktree, 브랜치, 인스턴스 데이터 제거 |
| `worktree init` | 기존 worktree 내에 인스턴스 부트스트랩 |
| `worktree env` | Worktree 인스턴스용 shell export 출력 |
| `worktree reseed` | 다른 인스턴스로부터 worktree DB 새로고침 |
| `worktree repair` | 손상/누락된 worktree 인스턴스 메타데이터 수정 |

### 일반적인 워크플로 (Typical Workflow)

```bash
# 1. 기능용 worktree 생성
npx paperclipai worktree:make my-feature --start-point origin/main

# 2. worktree로 이동 (worktree:make가 출력한 경로)하고 환경 source
cd <worktree-path>
eval "$(npx paperclipai worktree env)"

# 3. 격리된 Paperclip 서버 시작
npx paperclipai run

# 4. 작업 수행

# 5. 완료되면 필요한 경우 히스토리 다시 머지
npx paperclipai worktree:merge-history --from paperclip-my-feature --to current --apply

# 6. 정리
npx paperclipai worktree:cleanup my-feature
```

## Fork — 사용자 fork에 push하기를 선호 (Forks — Prefer Pushing to a User Fork)

사용자가 `paperclipai/paperclip`의 개인 fork를 git remote로 구성해 두었다면, 메인 저장소에 브랜치를 만드는 대신 **그 fork에** 기능 브랜치를 push하세요. 이렇게 하면 upstream 브랜치 목록이 깨끗하게 유지되고 표준 오픈소스 contribution 흐름과 일치합니다.

### Fork remote 감지 (Detect a fork remote)

push 또는 PR을 생성하기 전에, remote를 나열하고 비-`paperclipai` GitHub fork를 가리키는 remote가 있는지 확인하세요:

```bash
git remote -v
```

`github.com:<user>/paperclip` 또는 `github.com/<user>/paperclip.git`을 가리키는 URL의 remote는 사용자의 fork로 취급하세요. 흔한 이름은 `fork`, `<username>`, `myfork`입니다. `paperclipai/paperclip`을 가리키는 `origin` 또는 `upstream` remote가 정식 upstream입니다. fork가 있다면 기능 브랜치를 거기로 push하지 마세요.

### Fork로 push하기 (Pushing to the fork)

```bash
# 현재 브랜치를 사용자 fork로 push하고 upstream 설정
git push -u <fork-remote> HEAD
```

그런 다음 fork 브랜치에서 PR을 생성하세요:

```bash
gh pr create --repo paperclipai/paperclip --head <fork-owner>:<branch-name> ...
```

`gh pr create`는 fork를 추적하는 브랜치에서 실행하면 head ref를 보통 자동으로 찾아냅니다. 명시적 `--head <owner>:<branch>` 형식은 자동 감지가 실패할 때 신뢰할 수 있는 대체 방법입니다.

### Fork가 없을 때 (When no fork exists)

`git remote -v`가 `paperclipai/paperclip` remote만 보여준다면(사용자 fork 없음), 이전처럼 `origin`에 브랜치를 push하는 fallback을 사용하세요. 사용자를 대신해 fork를 생성하지 **마세요**. 먼저 물어보세요.

### Fork를 최신으로 유지 (Keeping the fork up to date)

`paperclipai/paperclip`을 가리키는 정식 remote의 이름은 사용자가 저장소를 어떻게 설정했는지에 따라 `origin` **또는** `upstream`일 수 있습니다. "Detect a fork remote" 단계와 같은 방식으로 감지한 다음, 두 규약 모두에서 sync가 동작하도록 해당 remote에서 가져오고 push하세요:

```bash
UPSTREAM_REMOTE=$(git remote -v | awk '/paperclipai\/paperclip.*\(fetch\)/{print $1; exit}')
git fetch "$UPSTREAM_REMOTE"
git push <fork-remote> "${UPSTREAM_REMOTE}/master:master"
```

## Pull Request

> **MANDATORY PRE-FLIGHT:** PR을 생성하기 전에 반드시 아래 나열된 정식 소스 파일들을 읽어야 합니다. 이 파일들을 읽고 PR 본문이 모든 필수 섹션과 일치하는지 확인할 때까지 `gh pr create`를 실행하지 마세요.

### Step 1 — 정식 파일 읽기 (Read the canonical files)

PR을 생성하기 전에 반드시 다음 세 파일을 모두 읽어야 합니다:

1. **`.github/PULL_REQUEST_TEMPLATE.md`** — 필수 PR 본문 구조
2. **`CONTRIBUTING.md`** — contribution 규약, PR 요건, thinking-path 예시
3. **`.github/workflows/pr.yml`** — 머지를 게이트하는 CI 체크

### Step 2 — 체크리스트로 PR 본문 검증 (Validate your PR body against this checklist)

템플릿을 읽은 뒤, `--body`에 다음 섹션들이 모두 포함되어 있는지 확인하세요(이름이 정확히 일치해야 합니다):

- [ ] `## Thinking Path` — blockquote 스타일, 5~8개의 추론 단계
- [ ] `## What Changed` — 구체적인 변경 사항의 bullet 목록
- [ ] `## Verification` — 리뷰어가 동작을 확인하는 방법
- [ ] `## Risks` — 무엇이 잘못될 수 있는지
- [ ] `## Model Used` — 제공자, 모델 ID, 버전, 능력
- [ ] `## Checklist` — 템플릿에서 복사, 항목 체크 완료

섹션 중 하나라도 누락되었거나 비어 있다면 PR을 제출하지 마세요. 돌아가서 채우세요.

### Step 3 — PR 생성 (Create the PR)

Step 1과 2를 완료한 후에만 `gh pr create`를 실행하세요. 자유 형식 요약을 작성하지 말고 `--body`의 구조로 템플릿 내용을 사용하세요.

## 엄격 규칙 — 우회 금지 (Hard Rules — Do NOT Bypass)

이 규칙들은 에이전트가 CLI 실패를 즉흥적으로 회피하다가 실제 피해를 입혔기 때문에 존재합니다. 정확히 따르세요.

1. **CLI가 worktree와 데이터베이스의 유일한 인터페이스입니다.** 모든 worktree 및 데이터베이스 작업은 반드시 `npx paperclipai` / `pnpm paperclipai` 명령을 통해 이루어져야 합니다. 다음을 해서는 **안 됩니다**:
   - `pg_dump`, `pg_restore`, `psql`, `createdb`, `dropdb` 또는 raw postgres 명령 실행
   - worktree 서버를 다른 인스턴스의 데이터베이스로 가리키기 위해 `DATABASE_URL` 수동 설정
   - 어떤 `.paperclip/`, `.paperclip-worktrees/`, `db/` 디렉터리에 `rm -rf` 실행
   - 임베디드 postgres 데이터 디렉터리를 직접 조작
   - PID로 postgres 프로세스 종료

2. **CLI 명령이 실패하면, 멈추고 보고하세요.** 우회를 시도하지 **마세요**. `worktree:make`, `worktree reseed`, `worktree init`, `worktree:cleanup`, 또는 다른 `paperclipai` 명령이 실패하면:
   - 정확한 에러 메시지를 작업 코멘트에 보고하세요
   - task를 `blocked`로 설정하세요
   - `npx paperclipai doctor --repair` 실행 또는 worktree를 처음부터 다시 생성할 것을 제안하세요
   - CLI가 하는 일을 수동으로 복제하려 하지 마세요

3. **인스턴스 간 데이터베이스를 절대 공유하지 마세요.** 각 worktree 인스턴스는 자체 격리된 데이터베이스를 가집니다. 한 인스턴스를 다른 인스턴스의 데이터베이스로 가리키기 위해 `DATABASE_URL`을 절대 오버라이드하지 마세요. 이는 격리를 파괴하고 프로덕션 데이터를 손상시킬 수 있습니다.

4. **Worktree에서 개발 서버를 시작하려면 먼저 설정이 필요합니다.** 올바른 순서는 다음과 같습니다:
   ```bash
   # worktree는 이미 존재하지만 실행 중인 인스턴스가 없는 경우:
   cd <worktree-path>
   eval "$(npx paperclipai worktree env)"
   pnpm install && pnpm build
   npx paperclipai run          # 또는 pnpm dev

   # worktree에 새 데이터베이스가 필요한 경우:
   npx paperclipai worktree reseed --seed-mode full

   # worktree가 복구 불가능하게 손상된 경우:
   npx paperclipai worktree:cleanup <name>
   npx paperclipai worktree:make <name> --seed-mode full
   ```
   어떤 단계든 실패하면 규칙 2를 따르세요 — 멈추고 보고합니다.

5. **시딩은 CLI 작업입니다.** worktree 데이터베이스를 주 인스턴스에서 시드하라는 요청을 받으면 `worktree reseed`를 사용하거나 `worktree:make --seed-mode full`로 다시 생성하세요. 전체 옵션 표는 `doc/DEVELOPING.md`를 읽으세요. 수동 데이터베이스 복사를 시도하지 마세요.

## 영속적인 개발 서버 (수동 테스트용) (Persistent Dev Servers for Manual Testing)

에이전트가 현재 하트비트를 넘어 유지되어야 하는 개발 서버를 시작해야 할 때(예: 사람이나 QA 에이전트가 이를 대상으로 수동 테스트를 할 수 있도록), 서버 프로세스는 **반드시** 분리된(detached) 세션에서 시작해야 합니다. 하트비트 shell에서 직접 시작된 프로세스는 하트비트가 종료될 때 함께 종료됩니다.

### 영속 서버에는 `tmux` 사용 (Use `tmux` for persistent servers)

```bash
# 1. worktree(또는 메인 저장소)로 cd하고 환경 source
cd <worktree-path>
eval "$(npx paperclipai worktree env)"   # 주 인스턴스를 사용하는 경우 생략

# 2. 이름이 있는 분리된 tmux 세션에서 개발 서버 시작
tmux new-session -d -s <session-name> 'pnpm dev'

# 설명적인 이름을 가진 예시:
tmux new-session -d -s auth-fix-3102 'pnpm dev'
```

### 세션 관리 (Managing the session)

| 작업 | 명령어 |
|------|---------|
| 세션 살아있는지 확인 | `tmux has-session -t <session-name> 2>/dev/null && echo running` |
| 서버 출력 보기 | `tmux capture-pane -t <session-name> -p` |
| 세션 종료 | `tmux kill-session -t <session-name>` |
| 모든 tmux 세션 목록 | `tmux list-sessions` |

### 서버 도달 가능성 검증 (Verifying the server is reachable)

시작한 후, 성공을 보고하기 전에 포트가 listening 상태인지 확인하세요:

```bash
# 시작을 위해 잠시 대기한 후 검증
sleep 3
curl -sf http://127.0.0.1:<port>/api/health && echo "Server is up"
lsof -nP -iTCP:<port> -sTCP:LISTEN
```

### 핵심 규칙 (Key rules)

1. **개발 서버가 하트비트 종료 후에도 계속 실행되어야 한다면 항상 `tmux`(또는 동등한 것)를 사용하세요.** 에이전트 shell에서 직접 시작된 서버는 잠시 전에 건강해 보였더라도 하트비트가 종료되면 죽습니다.
2. **세션 이름을 설명적으로 지으세요** — worktree 이름과 포트를 포함하세요(예: `auth-fix-3102`).
3. **누구에게든 URL을 보고하기 전에 서버가 listening인지 검증하세요**.
4. **`nohup`이나 `&` 단독으로 사용하지 마세요** — 이는 전체 프로세스 그룹이 종료될 수 있는 에이전트 shell에서 신뢰할 수 없습니다.
5. **완료되면 정리하세요** — 테스트가 완료되면 tmux 세션을 종료하세요.

## 자주 발생하는 실수 (Common Mistakes)

| 실수 | 수정 |
|---------|-----|
| 서버가 시작되지 않음 | `npx paperclipai doctor --repair` 실행하여 진단 및 자동 수정 |
| worktree 환경 source 하지 않음 | worktree로 cd 후 `eval "$(npx paperclipai worktree env)"` 실행 |
| pull 후 오래된 의존성 | pull 후 `pnpm install && pnpm build` 실행 |
| pull 후 스키마가 오래됨 | `pnpm db:generate && pnpm db:migrate` 실행 |
| 대상 DB가 실행 중일 때 reseed | 대상 서버를 먼저 중지하거나 `--allow-live-target` 사용 |
| 머지되지 않은 commit으로 cleanup | 먼저 머지하거나 push하거나, 의도적으로 폐기하려면 `--force` 사용 |
| 잘못된 인스턴스에 에이전트 실행 | `PAPERCLIP_API_URL`이 올바른 포트를 가리키는지 확인 |
| CLI 명령어 실패 | 우회하지 마세요 — 에러를 보고하고 block 처리(위의 엄격 규칙 참조) |
| 에이전트가 수동 postgres 작업 시도 | 절대 하지 마세요 — 모든 DB 작업은 CLI를 통해(위의 엄격 규칙 참조) |
| 하트비트 사이에 개발 서버 죽음 | 분리된 `tmux` 세션에서 시작 — 위의 "영속적인 개발 서버" 참조 |
| fork가 있는데 `paperclipai/paperclip`에 기능 브랜치 push | 사용자 fork remote에 push하세요 — 위의 "Forks" 참조 |

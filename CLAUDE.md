# Paperclip Korean Dashboard Project

## 프로젝트 목표

이 프로젝트는 Paperclip 대시보드를 한국어 사용자에게 더 이해하기 쉽게 바꾸는 작업입니다.

주요 목표는 다음과 같습니다.

1. 대시보드 UI의 영어 문구를 자연스러운 한국어로 번역한다.
2. 초보자도 이해할 수 있도록 메뉴와 기능에 설명 문구를 추가한다.
3. Paperclip의 기존 구조를 최대한 유지한다.
4. 타입 체크, 테스트, 빌드가 통과되도록 변경한다.
5. Harness를 활용해 UI 분석, 한글화, UX 설명, QA 역할의 에이전트 팀을 구성한다.

## 작업 디렉터리

Paperclip:
`/Users/soo/workspace-agents/paperclip`

Harness:
`/Users/soo/workspace-agents/harness`

## 개발 명령어

의존성 설치:

pnpm install

개발 서버 실행:

pnpm dev

개발 서버 중지:

pnpm dev:stop

타입 체크:

pnpm typecheck

테스트:

pnpm test

빌드:

pnpm build

상태 확인:

curl http://localhost:3100/api/health

## 접속 주소

http://localhost:3100

## 한글화 기준

Dashboard → 대시보드
Company → 조직
Companies → 조직 목록
Agent → 에이전트
Agents → 에이전트 목록
Issue → 작업
Issues → 작업 목록
Project → 프로젝트
Goal → 목표
Budget → 예산
Settings → 설정
Activity → 활동 기록
Approval → 승인
Governance → 운영 통제
Routine → 정기 작업
Skill → 스킬
Workspace → 작업공간
Secrets → 시크릿

## 설명 문구 방향

각 메뉴와 기능에는 다음처럼 초보자가 이해하기 쉬운 설명을 추가한다.

예:

에이전트:
실제 사람 직원처럼 역할, 예산, 작업 범위를 가진 AI 실행자입니다.

작업:
에이전트가 처리해야 할 구체적인 일입니다. 목표, 프로젝트, 담당 에이전트와 연결됩니다.

목표:
조직이 달성하려는 큰 방향입니다. 작업은 목표와 연결되어 에이전트가 왜 이 일을 하는지 이해하게 됩니다.

예산:
에이전트별 비용 한도를 관리합니다. 모델 사용량이나 토큰 비용이 과도하게 늘어나는 것을 막는 데 사용합니다.

승인:
중요한 실행이나 변경 전에 사람이 검토하고 허가하는 단계입니다.

## 작업 원칙

1. 큰 구조 변경보다 작은 단위의 안전한 변경을 우선한다.
2. 한 번에 모든 화면을 바꾸지 말고, 대시보드 핵심 화면부터 바꾼다.
3. 변경 후 반드시 pnpm typecheck를 실행한다.
4. UI 문자열이 하드코딩되어 있으면 우선 핵심 화면만 한글화한다.
5. 가능하면 번역 사전 또는 i18n 구조로 확장 가능한 방향을 제안한다.
6. 변경 전후 파일 목록을 설명한다.

## 하네스: Paperclip 한국어 대시보드

**목표:** Paperclip 대시보드 UI와 에이전트 프롬프트를 자연스러운 한국어로 한글화하면서 API contract·도메인 불변량을 보존한다.

**트리거:** 한글화 · 대시보드 번역 · 한국어로 바꿔 · ko-dashboard · 다시 실행 · 번역 보완 · 부분 수정 요청 시 `ko-dashboard` 스킬을 사용한다. 단순 질문이나 단일 문자열 교정은 직접 응답해도 된다.

**팀 구성:** ui-analyzer · localizer (또는 ko-ui-localizer · ko-prompt-localizer) · ux-writer · qa-agent. 보안 검토가 필요하면 security-reviewer · verification-qa 추가 호출.

**규칙:** `.claude/rules/korean-output.md`, `.claude/rules/sensitive-files.md`, `.claude/rules/common/localization.md`, `.claude/rules/typescript/localization.md` 를 항상 적용한다.

**변경 이력:**

| 날짜 | 변경 내용 | 대상 | 사유 |
|------|----------|------|------|
| 2026-05-14 | 초기 구성 | 에이전트 8종 + 스킬 9종 + 규칙 4종 | 한글화 하네스 신규 구축 |
| 2026-05-16 (1차) | UI 컴포넌트/페이지 9종 + 외부 스킬 SKILL.md 3종 한글화, QA typecheck 통과 | CommandPalette · NewProjectDialog · NewIssueDialog · NewGoalDialog · NewAgentDialog · CompanySettingsSidebar · ScheduleEditor · RoutineRunVariablesDialog · Projects · Activity 및 당시 글로벌 스킬 3종(paperclip · paperclip-create-agent · paperclip-dev)의 SKILL.md ※ 신규 paperclip-dev 오케스트레이터(`.claude/skills/paperclip-dev/`, 2026-05-16 추가)와는 별개 자산 | 대시보드 1순위 화면 한글화 |
| 2026-05-16 (2차) | IssuesList.tsx · IssueRunLedger.tsx 한글화 + 테스트 어셔션 동기화 | UI 컴포넌트 2종 + 테스트 2종 | 작업 목록 화면 1순위 잔여 처리 (runStatusLabel/childIssueStatusLabel 매핑 헬퍼 도입) |
| 2026-05-16 | CLAUDE.md 하네스 포인터 등록, settings.local.json에 Edit 권한 추가 | CLAUDE.md, .claude/settings.local.json | 운영 체계 정비 — 새 세션 자동 트리거 + 서브에이전트 위임 가능 |

## 하네스: Paperclip 일반 개발 워크플로우

**목표:** Paperclip의 일반 개발 작업(기능 추가·버그 수정·리팩터링·API 변경·UI 추가)을 PM 주도하에 프론트엔드/백엔드 병렬 → QA/보안 감사 병렬 → 문서화 순서로 조율하면서 도메인 불변량을 보존한다.

**트리거:** 기능 추가 · 버그 수정 · 리팩터링 · API 변경 · UI 변경 · 엔드포인트 · 컴포넌트 추가 · paperclip-dev · 개발 요청 · 다시 실행 · 부분 수정 · 재실행 · 검토 보완 요청 시 `paperclip-dev` 스킬을 사용한다. 한글화 전용 작업은 `ko-dashboard`를 사용.

**팀 구성:** pm · frontend-developer · backend-developer · qa-engineer · security-auditor · doc-writer.

**규칙:** `.claude/rules/korean-output.md`, `.claude/rules/sensitive-files.md`, `.claude/rules/common/localization.md`(도메인 불변량), `.claude/rules/typescript/localization.md` 를 항상 적용한다.

**변경 이력:**

| 날짜 | 변경 내용 | 대상 | 사유 |
|------|----------|------|------|
| 2026-05-16 | 초기 구성 | 에이전트 6종 + 스킬 1종 | 일반 개발 하네스 신규 구축 — PM 중심 6인 팀(PM·FE·BE·QA·보안·문서)으로 ko-dashboard와 분리된 도메인 |
| 2026-05-16 | 운영 점검 후 수정 — ① qa-agent / security-reviewer description을 한글화 도메인 한정 표현으로 좁혀 qa-engineer / security-auditor와 트리거 분리 ② ko-dashboard SKILL.md 모델을 sonnet → opus로 통일(메타 가이드 일치) ③ 위 1차 변경 이력의 'paperclip-dev SKILL.md' 표기 오류 정정(외부 글로벌 스킬임을 명시) | qa-agent.md · security-reviewer.md · skills/ko-dashboard/SKILL.md · CLAUDE.md | 하네스 점검 결과 발견된 트리거 충돌·모델 정책 불일치·표기 오류 해소 |
| 2026-05-16 | 도구 화이트리스트 정책 적용 — frontend-developer/backend-developer/doc-writer에 `tools: Read, Edit, Write, Grep, Glob`(Bash 차단) / qa-engineer에 `tools: Read, Grep, Glob, Bash`(Edit·Write 차단, 검증 시 환원만) / pm은 위임 역할 광범위 도구 필요로 미지정 유지. security-auditor는 이미 화이트리스트 적용됨 | agents/frontend-developer.md · backend-developer.md · qa-engineer.md · doc-writer.md | 책임 분리·임의 명령 실행 방지·무단 수정 방지를 위한 도구 접근 최소화 |
| 2026-05-16 | 커맨드 정리 — `security-scan.md`, `verification-loop.md` 삭제(동명 스킬과 100% 중복). `ko-dashboard-audit.md`, `ko-prompt-audit.md`는 'audit-only(변경 없는 사전 점검)' 역할 명시 후 유지 | commands/(security-scan.md 삭제) · commands/(verification-loop.md 삭제) · commands/ko-dashboard-audit.md · commands/ko-prompt-audit.md | harness 메타 가이드 정렬(커맨드 최소화) + 스킬과의 역할 중복 제거. ko audit 두 개는 변경 전 가벼운 점검 가치가 있어 유지 |

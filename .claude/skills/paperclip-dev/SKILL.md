---
name: paperclip-dev
description: Paperclip 컨트롤 플레인의 일반 개발 작업(기능 추가, 버그 수정, 리팩터링, API 변경, UI 추가)을 6종 에이전트 팀(PM·프론트엔드·백엔드·QA·보안 감사·문서화)으로 조율하는 오케스트레이터. '기능 추가', '버그 수정', '리팩터링', 'API 변경', 'UI 변경', 'paperclip-dev', '개발 요청', '다시 실행', '부분 수정', '재실행', '검토 보완' 요청 시 반드시 이 스킬을 사용. (한글화 전용 작업은 ko-dashboard를 사용.)
---

# Paperclip-Dev 오케스트레이터

Paperclip의 일반 개발 워크플로우를 PM → 프론트엔드/백엔드 병렬 → QA + 보안 감사 병렬 → 문서화 순서로 조율한다.

## 실행 모드: 에이전트 팀

6명 모두 활성 협업이 필요하므로 `TeamCreate` 기반의 에이전트 팀 모드를 사용한다. 팀원 간 `SendMessage`로 직접 통신하고 `TaskCreate`로 작업 의존을 관리한다.

## 에이전트 구성

| 팀원 | 에이전트 타입 | 역할 | 산출물 |
|------|-------------|------|--------|
| pm | claude | 요구사항 분석 + 작업 분해 + 위임 | `_workspace/01_pm-spec.md` |
| frontend-developer | claude | ui/src/ React/TS 구현 | `_workspace/02_frontend-changes.md` + 코드 |
| backend-developer | claude | server/src/ + packages/ 구현 | `_workspace/03_backend-changes.md` + 코드 |
| qa-engineer | claude | typecheck/test/build + 경계면 정합 | `_workspace/04_qa-report.md` |
| security-auditor | claude | OWASP + 도메인 불변량 + 시크릿 노출 점검 | `_workspace/05_security-report.md` |
| doc-writer | claude | README/CHANGELOG/온보딩/주석 갱신 | `_workspace/06_doc-changes.md` + 문서 |

모든 에이전트는 `model: "opus"`로 호출한다.

## 워크플로우

### Phase 0: 컨텍스트 확인

`_workspace/` 디렉토리 상태를 본다:
- **미존재** → 초기 실행. Phase 1로 진행.
- **존재 + "부분 수정"·"재실행"·"보완" 요청** → 해당 에이전트만 재호출, 기존 산출물 유지.
- **존재 + 새 작업 요청** → 기존 `_workspace/`를 `_workspace_YYYYMMDD_HHMMSS/`로 이동 후 Phase 1.

요청 분류 키워드:
- "다시 실행", "재실행", "보완", "수정" → 부분 재실행 모드
- "이전 결과 기반으로", "개선" → 부분 재실행 모드
- 새 요구사항 표현 → 신규 실행 모드

### Phase 1: 준비

1. `_workspace/` 생성 (혹은 이전 디렉토리 이동 후 재생성)
2. 사용자 요청 원문을 `_workspace/00_request.md`에 저장
3. 기존 한글화 하네스(`ko-dashboard`) 트리거 단어가 포함되어 있다면 사용자에게 어느 하네스를 쓸지 확인

### Phase 2: 팀 구성

```
TeamCreate(
  team_name: "paperclip-dev-team",
  members: [
    { name: "pm", agent_type: "claude", model: "opus",
      prompt: "PM 에이전트 역할. /Users/soo/workspace-agents/paperclip/.claude/agents/pm.md 참조. 작업 디렉토리: /Users/soo/workspace-agents/paperclip" },
    { name: "frontend-developer", agent_type: "claude", model: "opus",
      prompt: "프론트엔드 개발 에이전트. /Users/soo/workspace-agents/paperclip/.claude/agents/frontend-developer.md 참조. pm-spec 완료 후 시작." },
    { name: "backend-developer", agent_type: "claude", model: "opus",
      prompt: "백엔드 개발 에이전트. /Users/soo/workspace-agents/paperclip/.claude/agents/backend-developer.md 참조. pm-spec 완료 후 시작." },
    { name: "qa-engineer", agent_type: "claude", model: "opus",
      prompt: "QA 엔지니어 에이전트. /Users/soo/workspace-agents/paperclip/.claude/agents/qa-engineer.md 참조. frontend + backend 완료 후 시작." },
    { name: "security-auditor", agent_type: "claude", model: "opus",
      prompt: "보안 감사 에이전트. /Users/soo/workspace-agents/paperclip/.claude/agents/security-auditor.md 참조. qa와 병렬." },
    { name: "doc-writer", agent_type: "claude", model: "opus",
      prompt: "문서화 에이전트. /Users/soo/workspace-agents/paperclip/.claude/agents/doc-writer.md 참조. qa + security 통과 후 시작." },
  ]
)
```

### Phase 3: 작업 등록

```
TaskCreate(tasks: [
  { id: "T1", title: "요구사항 분석 및 작업 분해", assignee: "pm",
    description: "사용자 요청을 읽고 _workspace/01_pm-spec.md 작성" },
  { id: "T2", title: "프론트엔드 구현", assignee: "frontend-developer",
    description: "pm-spec의 프론트 작업 항목 구현 + 테스트", depends_on: ["T1"] },
  { id: "T3", title: "백엔드 구현", assignee: "backend-developer",
    description: "pm-spec의 백엔드 작업 항목 구현 + 테스트", depends_on: ["T1"] },
  { id: "T4", title: "QA 검증", assignee: "qa-engineer",
    description: "typecheck/test/build 실행 + 경계면 정합 확인", depends_on: ["T2","T3"] },
  { id: "T5", title: "보안 감사", assignee: "security-auditor",
    description: "OWASP + 도메인 불변량 + 시크릿 노출 점검", depends_on: ["T2","T3"] },
  { id: "T6", title: "문서화", assignee: "doc-writer",
    description: "사용자/개발자 가시 변경 사항 문서화", depends_on: ["T4","T5"] },
])
```

### Phase 4: 작업 실행

**통신 규칙:**
- pm → frontend-developer, backend-developer: `SendMessage("시작")` (T1 완료 시)
- frontend-developer ↔ backend-developer: API contract 협의 시 직접 `SendMessage`
- frontend-developer → qa-engineer, security-auditor: 완료 시 `SendMessage`
- backend-developer → qa-engineer, security-auditor: 완료 시 `SendMessage`
- qa-engineer, security-auditor → doc-writer: 둘 다 통과 시 `SendMessage`
- 모든 에이전트 → 리더(오케스트레이터): 최종 산출물 보고

**산출물 저장 규칙:**
- 중간 산출물: `_workspace/{NN}_{agent}_{artifact}.md`
- 코드 변경: 실제 파일에 Edit/Write로 직접 반영
- 최종 보고: 리더가 종합하여 사용자에게 한국어 요약

### Phase 5: 종합 및 보고

리더(오케스트레이터)는 각 산출물을 읽어 다음을 사용자에게 보고:
- 요구사항 처리 결과 (수용/거절/조건부)
- 변경 파일 목록 (frontend / backend / docs / tests)
- QA 결과 (PASS/FAIL + 명령별)
- 보안 감사 결과 (통과/조건부/차단)
- 도메인 불변량 영향 (위협 없음 또는 완화 방법)
- 후속 조치 권고 (있다면)

### Phase 6: 정리

- 사용자 피드백 요청: "결과에서 개선할 부분이 있나요? 워크플로우 자체에 바꾸고 싶은 점이 있나요?"
- 피드백 발생 시 `references/orchestrator-template.md`의 진화 경로 참조 (Phase 7-2)
- 팀 정리: `TeamDelete("paperclip-dev-team")` (다음 세션을 위해)

## 데이터 흐름 다이어그램

```
사용자 요청
   ↓
[pm] → _workspace/01_pm-spec.md
   ├──→ [frontend-developer] → _workspace/02_frontend-changes.md + ui/src/*
   └──→ [backend-developer]  → _workspace/03_backend-changes.md + server/src/*, packages/*
                ↓ (둘 다 완료)
         ┌──→ [qa-engineer]       → _workspace/04_qa-report.md
         └──→ [security-auditor]  → _workspace/05_security-report.md
                ↓ (둘 다 통과)
            [doc-writer] → _workspace/06_doc-changes.md + 문서 파일
                ↓
           리더가 종합 → 사용자 보고
```

## 에러 핸들링

| 상황 | 대응 |
|------|------|
| pm이 요구사항을 분해할 수 없음 (모호) | 작업 중단, 확인 질문 목록을 사용자에게 전달 |
| frontend·backend가 API contract 합의 실패 | pm 경유로 사용자 결정 요청 |
| qa-engineer 보류·거절 | 해당 개발 에이전트에 환원(`SendMessage`). 1회 재시도 후에도 실패 시 사용자 보고 |
| security-auditor 차단 | 차단 항목 명시. 사용자 명시 승인 없이 doc-writer로 진행하지 않음 |
| 도메인 불변량 위반 의심 | 즉시 사용자에게 보고. 자동 수정 시도 금지 |
| 환경 명령(pnpm) 실행 실패 | 환경 진단 결과 보고 후 사용자 개입 요청 |

## 테스트 시나리오

**정상 흐름:**
1. 사용자: "프로젝트 페이지에 즐겨찾기 토글을 추가해주세요"
2. pm: ui/src/pages/Projects.tsx + server/src/routes/projects.ts 영향 식별, 작업 분해
3. frontend-developer: 토글 컴포넌트 + 훅 + 테스트 작성
4. backend-developer: POST /api/projects/:id/favorite 엔드포인트 + 권한 검증
5. qa-engineer: typecheck PASS, test PASS, build PASS, contract 일치 확인
6. security-auditor: company-scoped access 검증 통과
7. doc-writer: README 사용자 가이드 섹션 갱신
8. 리더: 변경 요약 + QA/보안 결과 사용자 보고

**에러 흐름:**
1. 사용자: "공개 즐겨찾기 목록 페이지 추가 (인증 없이 누구나 접근)"
2. pm: 도메인 불변량(company-scoped access) 위반 감지
3. pm: 작업 중단, 사용자에게 "이 요구사항은 company-scoped access 원칙을 깨므로 명시적 승인 또는 별도 공개 API 설계 결정이 필요합니다" 보고
4. 리더: 작업 보류, 추가 입력 대기

## 트리거 키워드 요약

- 신규 작업: 기능 추가, 버그 수정, 리팩터링, API 변경, UI 변경, 엔드포인트, 컴포넌트, 페이지 추가
- 후속 작업: 다시 실행, 재실행, 부분 수정, 보완, 검토 보완, 이전 결과 기반으로, 개선
- 직접 호출: paperclip-dev, 개발 워크플로우, 개발 요청

이 스킬을 트리거하면 안 되는 경우:
- 한글화 전용 작업 → `ko-dashboard`
- 단순 정보 질의 → 직접 응답
- 단일 파일 한 줄 수정 → 직접 편집

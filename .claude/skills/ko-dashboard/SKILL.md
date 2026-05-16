---
name: ko-dashboard
description: Paperclip 대시보드를 한국어로 번역하고 초보자용 설명을 추가하는 에이전트 팀 오케스트레이터. '한글화', '대시보드 번역', '한국어로 바꿔', 'ko-dashboard', '다시 실행', '번역 보완', '부분 수정' 요청 시 반드시 이 스킬을 사용.
---

# Ko-Dashboard 오케스트레이터

Paperclip 대시보드 한글화를 위해 UI 분석 → 번역 → UX 설명 추가 → QA 검증 순서로 에이전트 팀을 조율한다.

## 실행 모드: 에이전트 팀

모든 멤버는 `model: "opus"`로 호출한다 (harness 메타 가이드와 일치).

## 에이전트 구성

| 팀원 | 에이전트 타입 | 역할 | 출력 |
|------|-------------|------|------|
| ui-analyzer | claude | UI 구조 분석 + 번역 대상 정리 | `_workspace/01_ui-analysis.md` |
| localizer | claude | 영어 → 한국어 번역 + 파일 수정 | `_workspace/02_localization-changes.md` |
| ux-writer | claude | 초보자용 설명 문구 추가 | `_workspace/03_ux-descriptions.md` |
| qa-agent | claude | 타입체크 · 테스트 · 빌드 검증 | `_workspace/04_qa-report.md` |

## 워크플로우

### Phase 0: 컨텍스트 확인

`_workspace/` 존재 여부 확인:
- **미존재** → 초기 실행. Phase 1로 진행
- **존재 + 부분 수정 요청** → 해당 에이전트만 재호출, 기존 산출물 유지
- **존재 + 새 입력** → `_workspace/`를 `_workspace_YYYYMMDD_HHMMSS/`로 이동 후 Phase 1 진행

### Phase 1: 준비

1. `_workspace/` 생성 (또는 이전 디렉토리 이동 후 재생성)
2. 작업 범위 확인: 전체 한글화 vs 특정 파일만 수정

### Phase 2: 팀 구성

```
TeamCreate(
  team_name: "ko-dashboard-team",
  members: [
    { name: "ui-analyzer", agent_type: "claude", model: "opus",
      prompt: "ui-analyzer 에이전트로서 역할 수행. /Users/soo/workspace-agents/paperclip/.claude/agents/ui-analyzer.md 참조. 작업 디렉토리: /Users/soo/workspace-agents/paperclip" },
    { name: "localizer", agent_type: "claude", model: "opus",
      prompt: "localizer 에이전트로서 역할 수행. /Users/soo/workspace-agents/paperclip/.claude/agents/localizer.md 참조. ui-analyzer 완료 후 시작." },
    { name: "ux-writer", agent_type: "claude", model: "opus",
      prompt: "ux-writer 에이전트로서 역할 수행. /Users/soo/workspace-agents/paperclip/.claude/agents/ux-writer.md 참조. localizer와 병렬 가능." },
    { name: "qa-agent", agent_type: "claude", model: "opus",
      prompt: "qa-agent로서 역할 수행. /Users/soo/workspace-agents/paperclip/.claude/agents/qa-agent.md 참조. localizer + ux-writer 완료 후 시작." },
  ]
)
```

작업 등록:
```
TaskCreate(tasks: [
  { title: "UI 구조 분석", assignee: "ui-analyzer",
    description: "ui/src/ 탐색, 영어 문자열 위치 정리, 번역 우선순위 작성" },
  { title: "1순위 파일 한글화", assignee: "localizer",
    description: "Sidebar, MobileBottomNav, Dashboard 번역 수정",
    depends_on: ["UI 구조 분석"] },
  { title: "UX 설명 문구 작성", assignee: "ux-writer",
    description: "에이전트·작업·목표·예산·승인 설명 문구 추가 또는 제안",
    depends_on: ["UI 구조 분석"] },
  { title: "QA 검증", assignee: "qa-agent",
    description: "변경 파일 검토, pnpm typecheck 실행, 문제 보고",
    depends_on: ["1순위 파일 한글화", "UX 설명 문구 작성"] },
])
```

### Phase 3: 작업 실행

**팀원 통신 규칙:**
- ui-analyzer → localizer: 분석 완료 시 SendMessage로 알림
- ui-analyzer → ux-writer: 분석 완료 시 SendMessage로 알림
- localizer → qa-agent: 수정 완료 시 SendMessage로 알림
- ux-writer → qa-agent: 완료 시 SendMessage로 알림
- qa-agent → 리더: 검증 결과 최종 보고

**산출물 저장:**

| 팀원 | 출력 경로 |
|------|----------|
| ui-analyzer | `_workspace/01_ui-analysis.md` |
| localizer | `_workspace/02_localization-changes.md` |
| ux-writer | `_workspace/03_ux-descriptions.md` |
| qa-agent | `_workspace/04_qa-report.md` |

### Phase 4: 통합 및 보고

1. 모든 팀원 작업 완료 확인 (TaskGet)
2. `_workspace/04_qa-report.md` 읽어 최종 상태 확인
3. 사용자에게 보고:
   - 변경된 파일 목록
   - 번역 문자열 수
   - 검증 결과 (typecheck pass/fail)
   - 남은 작업 또는 주의사항

### Phase 5: 정리

1. 팀원 종료 (SendMessage + TeamDelete)
2. `_workspace/` 보존 (삭제 금지)
3. 사용자에게 최종 요약 보고

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| localizer 실패 | 이미 수정된 파일 목록 확인 후 재시도 |
| pnpm typecheck 실패 | qa-agent가 에러 위치 특정 후 localizer에게 재수정 요청 |
| 번역 누락 발견 | 해당 파일만 localizer 재호출 |

## 작업 원칙

- 큰 구조 변경보다 작은 단위의 안전한 변경 우선
- 한 번에 모든 화면을 바꾸지 말고 1순위 화면부터 진행
- 변경 후 반드시 pnpm typecheck 실행
- 기존 테스트가 영어 문자열을 기대값으로 쓰면 테스트 수정 여부 사용자에게 확인

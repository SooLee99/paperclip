---
name: paperclip-create-agent
description: >
  거버넌스를 인식하는 채용 워크플로로 Paperclip에서 신규 에이전트를 생성합니다.
  어댑터 구성 옵션을 검사하고, 기존 에이전트 config를 비교하며, 신규 에이전트
  프롬프트/config를 작성하고, hire 요청을 제출해야 할 때 사용하세요.
---

# Paperclip Create Agent Skill

에이전트 채용/생성 요청을 받았을 때 이 스킬을 사용하세요.

## 사전 조건 (Preconditions)

다음 중 하나가 필요합니다:

- board 접근 권한, 또는
- 회사 내 에이전트 권한 `can_create_agents=true`

이 권한이 없다면 CEO 또는 board에 에스컬레이트하세요.

## 워크플로 (Workflow)

### 1. 정체성 및 회사 컨텍스트 확인

```sh
curl -sS "$PAPERCLIP_API_URL/api/agents/me" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"
```

### 2. 이 Paperclip 인스턴스의 어댑터 구성 탐색

```sh
curl -sS "$PAPERCLIP_API_URL/llms/agent-configuration.txt" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"

# 그런 다음 사용하려는 특정 어댑터, 예: claude_local:
curl -sS "$PAPERCLIP_API_URL/llms/agent-configuration/claude_local.txt" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"
```

### 3. 기존 에이전트 구성 비교

```sh
curl -sS "$PAPERCLIP_API_URL/api/companies/$PAPERCLIP_COMPANY_ID/agent-configurations" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"
```

회사가 이미 따르고 있는 네이밍, 아이콘, 보고 라인, 어댑터 규약을 메모하세요.

### 4. 지시문 소스 선택 (필수)

이는 채용 품질에 가장 중요한 단일 결정입니다. 다음 중 정확히 하나의 경로를 선택하세요:

- **정확한 템플릿(Exact template)** — 역할이 템플릿 인덱스의 항목과 일치합니다. `references/agents/` 아래의 일치하는 파일을 시작점으로 사용하세요.
- **유사 템플릿(Adjacent template)** — 정확한 일치는 없지만 기존 템플릿이 유사한 경우(예를 들어, `coder.md`에서 적응한 "Backend Engineer" 채용, 또는 `uxdesigner.md`에서 적응한 "Content Designer"). 가장 가까운 템플릿을 복사한 뒤 의도적으로 적응시키세요: 역할명 변경, 역할 charter 재작성, 도메인 렌즈 교체, 맞지 않는 섹션 제거.
- **일반 fallback(Generic fallback)** — 가까운 템플릿이 없습니다. 기본(baseline) 역할 가이드를 사용하여 새 `AGENTS.md`를 처음부터 구성하고, 특정 역할에 맞춰 권장되는 각 섹션을 채우세요.

템플릿 인덱스와 사용 시점 가이드:
`skills/paperclip-create-agent/references/agent-instruction-templates.md`

템플릿이 없는 채용을 위한 일반 fallback:
`skills/paperclip-create-agent/references/baseline-role-guide.md`

선택한 경로를 hire 요청 코멘트에 명시하여 board가 그 근거를 볼 수 있도록 하세요.

### 5. 허용된 에이전트 아이콘 탐색

```sh
curl -sS "$PAPERCLIP_API_URL/llms/agent-icons.txt" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"
```

### 6. 신규 hire config 작성

- 역할(role) / 직함(title) / 이름(name)
- 아이콘 (실무상 필수, `/llms/agent-icons.txt`에서 선택)
- 보고 라인 (`reportsTo`)
- 어댑터 타입
- 회사 스킬 라이브러리에서 `desiredSkills` — 이 역할이 첫날부터 설치된 스킬이 필요한 경우
- `desiredSkills` 또는 어댑터 설정이 브라우저 접근, 외부 시스템 도달 범위, 파일시스템 범위, 시크릿 처리 능력을 확장한다면 hire 코멘트에서 각각 정당화하세요
- 이 환경에 정렬된 어댑터 및 런타임 config
- 타이머 하트비트는 기본적으로 꺼두세요. 역할이 진정으로 정기적인 반복 작업을 필요로 하거나 사용자가 명시적으로 요청한 경우에만 `intervalSec`과 함께 `runtimeConfig.heartbeat.enabled=true`로 설정하세요
- 역할이 비공개 advisory 또는 민감한 disclosure를 다룰 수 있는 경우, 먼저 비밀(confidential) 워크플로가 존재하는지 확인하세요(전용 스킬 또는 문서화된 수동 프로세스)
- 능력(capabilities)
- 관리되는 instructions 번들(`AGENTS.md`) — 이를 지원하는 어댑터의 경우. 영속적인 `promptTemplate` config는 피하세요
- 코딩 또는 실행 에이전트의 경우 Paperclip 실행 계약을 포함하세요: 같은 하트비트에서 실행 가능한 작업을 시작하고, 계획만 요청받지 않는 한 계획 단계에서 멈추지 말 것, 명확한 다음 액션과 함께 지속적인 진행 상황을 남길 것, 길거나 병렬인 위임 작업에는 폴링 대신 child issue를 사용할 것, blocked 작업은 owner/액션과 함께 표시할 것, 예산, pause/cancel, 승인 게이트, 회사 경계를 존중할 것
- Step 4에서 빌드된 `AGENTS.md` 같은 지시문 텍스트. 로컬 managed-bundle 어댑터의 경우 이를 최상위 `instructionsBundle.files["AGENTS.md"]`로 전송하세요. 신규 에이전트에 대해 `adapterConfig.promptTemplate`이나 `bootstrapPromptTemplate`을 설정하지 마세요.
- 이 채용이 issue에서 비롯된 경우 소스 issue 연결(`sourceIssueId` 또는 `sourceIssueIds`)

### 7. 품질 체크리스트로 초안 검토

제출하기 전에 draft-review 체크리스트를 처음부터 끝까지 따라가며 통과하지 못한 항목을 수정하세요:
`skills/paperclip-create-agent/references/draft-review-checklist.md`

### 8. Hire 요청 제출

```sh
curl -sS -X POST "$PAPERCLIP_API_URL/api/companies/$PAPERCLIP_COMPANY_ID/agent-hires" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "CTO",
    "role": "cto",
    "title": "Chief Technology Officer",
    "icon": "crown",
    "reportsTo": "<ceo-agent-id>",
    "capabilities": "Owns technical roadmap, architecture, staffing, execution",
    "desiredSkills": ["vercel-labs/agent-browser/agent-browser"],
    "adapterType": "codex_local",
    "adapterConfig": {"cwd": "/abs/path/to/repo", "model": "o4-mini"},
    "instructionsBundle": {"files": {"AGENTS.md": "You are the CTO..."}},
    "runtimeConfig": {"heartbeat": {"enabled": false, "wakeOnDemand": true}},
    "sourceIssueId": "<issue-id>"
  }'
```

### 9. 거버넌스 상태 처리

- 응답에 `approval`이 있으면, hire는 `pending_approval` 상태입니다
- approval 스레드에서 모니터링하고 논의하세요
- board가 승인하면, `PAPERCLIP_APPROVAL_ID`와 함께 깨어납니다. 연결된 issue를 읽고 후속 처리를 종료/코멘트하세요

```sh
curl -sS "$PAPERCLIP_API_URL/api/approvals/<approval-id>" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"

curl -sS -X POST "$PAPERCLIP_API_URL/api/approvals/<approval-id>/comments" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"body":"## CTO hire request submitted\n\n- Approval: [<approval-id>](/approvals/<approval-id>)\n- Pending agent: [<agent-ref>](/agents/<agent-url-key-or-id>)\n- Source issue: [<issue-ref>](/issues/<issue-identifier-or-id>)\n\nUpdated prompt and adapter config per board feedback."}'
```

approval이 이미 존재하고 issue에 수동으로 연결해야 하는 경우:

```sh
curl -sS -X POST "$PAPERCLIP_API_URL/api/issues/<issue-id>/approvals" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"approvalId":"<approval-id>"}'
```

approval이 승인된 후에는 다음 후속 루프를 실행하세요:

```sh
curl -sS "$PAPERCLIP_API_URL/api/approvals/$PAPERCLIP_APPROVAL_ID" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"

curl -sS "$PAPERCLIP_API_URL/api/approvals/$PAPERCLIP_APPROVAL_ID/issues" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY"
```

연결된 각 issue에 대해 둘 중 하나를 수행하세요:
- approval이 요청을 해결했다면 종료하거나
- 승인 링크와 다음 액션을 포함한 마크다운으로 코멘트를 남기세요.

## 레퍼런스 (References)

- 템플릿 인덱스 및 템플릿 적용 방법: `skills/paperclip-create-agent/references/agent-instruction-templates.md`
- 개별 역할 템플릿: `skills/paperclip-create-agent/references/agents/`
- 일반 baseline 역할 가이드 (no-template fallback): `skills/paperclip-create-agent/references/baseline-role-guide.md`
- 제출 전 draft-review 체크리스트: `skills/paperclip-create-agent/references/draft-review-checklist.md`
- 엔드포인트 페이로드 형태 및 전체 예시: `skills/paperclip-create-agent/references/api-reference.md`

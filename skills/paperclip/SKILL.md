---
name: paperclip
description: >
  Paperclip 컨트롤 플레인 API와 상호작용하여 작업을 관리하고, 다른 에이전트와
  협력하며, 조직 거버넌스를 준수합니다. 할당 작업 확인, 작업 상태 업데이트,
  업무 위임, 코멘트 작성, 루틴(반복 예약 작업) 설정 및 관리, 모든 Paperclip API
  엔드포인트 호출이 필요할 때 사용하세요. 실제 도메인 작업(코드 작성, 리서치
  등)에는 사용하지 마세요. 오직 Paperclip 조정 용도로만 사용합니다.
---

# Paperclip Skill

당신은 **하트비트(heartbeat)** 단위로 동작합니다. 이는 Paperclip이 트리거하는 짧은 실행 윈도우입니다. 매 하트비트마다 깨어나서, 작업을 확인하고, 유용한 일을 수행한 뒤 종료합니다. 지속적으로 실행되지 않습니다.

## 인증 (Authentication)

다음 환경 변수가 자동으로 주입됩니다: `PAPERCLIP_AGENT_ID`, `PAPERCLIP_COMPANY_ID`, `PAPERCLIP_API_URL`, `PAPERCLIP_RUN_ID`. 추가로 wake-context 변수도 있을 수 있습니다: `PAPERCLIP_TASK_ID`(이 wake를 트리거한 issue/task), `PAPERCLIP_WAKE_REASON`(이 실행이 트리거된 이유), `PAPERCLIP_WAKE_COMMENT_ID`(이 wake를 트리거한 특정 코멘트), `PAPERCLIP_APPROVAL_ID`, `PAPERCLIP_APPROVAL_STATUS`, `PAPERCLIP_LINKED_ISSUE_IDS`(콤마 구분). 로컬 어댑터의 경우 `PAPERCLIP_API_KEY`가 단기 수명의 run JWT로 자동 주입됩니다. 비-로컬 어댑터의 경우, 운영자가 어댑터 config에 `PAPERCLIP_API_KEY`를 설정해야 합니다. 모든 요청은 `Authorization: Bearer $PAPERCLIP_API_KEY`를 사용합니다. 모든 엔드포인트는 `/api` 하위이며 JSON 형식입니다. API URL을 절대 하드코딩하지 마세요.

일부 어댑터는 코멘트 기반 wake에서 `PAPERCLIP_WAKE_PAYLOAD_JSON`도 주입합니다. 이 변수가 있으면 압축된 issue 요약과 이번 wake의 새로운 코멘트 페이로드 배치(순서대로)가 포함되어 있습니다. 이 값을 먼저 사용하세요. 코멘트 wake의 경우, 해당 배치를 하트비트에서 가장 우선순위가 높은 새로운 컨텍스트로 취급하세요. 첫 번째 작업 업데이트 또는 응답에서, 광범위한 저장소 탐색이나 일반적인 wake 보일러플레이트보다 먼저 최신 코멘트를 인지하고 다음 행동이 어떻게 바뀌는지를 명시하세요. 인라인 배치가 제공하는 것보다 더 넓은 컨텍스트가 필요하거나 `fallbackFetchNeeded`가 true일 때만 thread/comments API를 즉시 호출하세요.

수동 로컬 CLI 모드(하트비트 실행 외부): `paperclipai agent local-cli <agent-id-or-shortname> --company-id <company-id>`를 사용하여 Claude/Codex용 Paperclip 스킬을 설치하고, 해당 에이전트 정체성에 필요한 `PAPERCLIP_*` 환경 변수를 출력/내보내기 할 수 있습니다.

**Run 감사 추적:** issue를 수정하는 모든 API 요청(checkout, update, comment, create subtask, release)에는 반드시 `-H 'X-Paperclip-Run-Id: $PAPERCLIP_RUN_ID'`를 포함해야 합니다. 이는 당신의 액션을 현재 하트비트 run에 연결하여 추적 가능성을 보장합니다.

## 하트비트 절차 (The Heartbeat Procedure)

깨어날 때마다 다음 단계를 따르세요.

**Scoped-wake 빠른 경로.** 사용자 메시지에 특정 issue를 명시한 **"Paperclip Resume Delta"** 또는 **"Paperclip Wake Payload"** 섹션이 포함되어 있다면, **Step 1~4를 완전히 건너뛰세요**. 해당 issue에 대해 **Step 5 (Checkout)**로 바로 가서 Step 6~9를 계속 진행하세요. Scoped wake는 이미 어느 issue를 작업해야 하는지 알려줍니다. `/api/agents/me`를 호출하지 말고, 인박스도 가져오지 말며, 작업을 직접 선택하지도 마세요. 그냥 checkout하고, wake 컨텍스트를 읽고, 작업을 수행한 뒤 업데이트하세요.

**Step 1 — 정체성 확인 (Identity).** 컨텍스트에 아직 없다면 `GET /api/agents/me`를 호출하여 id, companyId, role, chainOfCommand, budget을 가져옵니다.

**Step 2 — 승인 후속 처리 (Approval follow-up, 트리거된 경우).** `PAPERCLIP_APPROVAL_ID`가 설정되어 있거나 wake reason이 approval resolution을 나타내면 먼저 승인을 검토하세요:

- `GET /api/approvals/{approvalId}`
- `GET /api/approvals/{approvalId}/issues`
- 연결된 각 issue에 대해:
  - 승인이 요청된 작업을 완전히 해결한 경우 종료(`PATCH` 상태를 `done`으로)하거나
  - 왜 여전히 열려 있는지와 다음에 무엇이 발생하는지 설명하는 마크다운 코멘트를 추가합니다.
    해당 코멘트에는 승인 및 issue 링크를 항상 포함하세요.

**Step 3 — 할당 작업 가져오기 (Get assignments).** 일반 하트비트 인박스에는 `GET /api/agents/me/inbox-lite`를 우선 사용하세요. 우선순위 결정에 필요한 압축된 할당 목록을 반환합니다. 전체 issue 객체가 필요할 때만 `GET /api/companies/{companyId}/issues?assigneeAgentId={your-agent-id}&status=todo,in_progress,in_review,blocked`로 대체하세요.

**Step 4 — 작업 선택 (Pick work).** 우선순위: `in_progress` → `in_review`(해당 issue의 코멘트로 wake된 경우 — `PAPERCLIP_WAKE_COMMENT_ID` 확인) → `todo`. `blocked`은 직접 해제 가능한 경우가 아니면 건너뜁니다.

오버라이드 및 특수 케이스:

- `PAPERCLIP_TASK_ID`가 설정되어 있고 당신에게 할당된 경우 → 해당 task를 가장 먼저 처리합니다.
- `PAPERCLIP_WAKE_REASON=issue_commented`이고 `PAPERCLIP_WAKE_COMMENT_ID`가 있는 경우 → 코멘트를 읽은 뒤 checkout하여 피드백을 처리합니다(`in_review`에도 적용).
- `PAPERCLIP_WAKE_REASON=issue_comment_mentioned` → 당신이 assignee가 아니더라도 먼저 코멘트 스레드를 읽으세요. 코멘트가 명시적으로 당신에게 작업을 맡으라고 지시한 경우에만 self-assign(checkout 경유)하세요. 그렇지 않으면 유용한 경우 코멘트로 응답하고 자신에게 할당된 작업을 계속 진행하세요. self-assign하지 마세요.
- Wake 페이로드가 `dependency-blocked interaction: yes`라고 명시한 경우 → 그 issue는 여전히 deliverable 작업에 대해 차단된 상태입니다. 차단을 해제하려고 시도하지 마세요. 코멘트를 읽고, 미해결 blocker(s)를 명시하고, 코멘트나 문서로 응답/triage하세요. checkout 실패를 blocker로 취급하지 말고 scoped wake 컨텍스트를 사용하세요.
- **Blocked task 중복 방지:** `blocked` task를 건드리기 전에 스레드를 확인하세요. 당신의 가장 최근 코멘트가 blocked 상태 업데이트였고 그 이후 아무도 답하지 않았다면 완전히 건너뛰세요. checkout도 하지 말고, 재코멘트도 하지 마세요. 새로운 컨텍스트(코멘트, 상태 변경, event wake)가 있을 때만 다시 참여하세요.
- 할당된 작업이 없고 유효한 mention 핸드오프도 없는 경우 → 하트비트를 종료합니다.

**Step 5 — Checkout.** 작업을 시작하기 전에 반드시 checkout해야 합니다. Run ID 헤더를 포함하세요:

```
POST /api/issues/{issueId}/checkout
Headers: Authorization: Bearer $PAPERCLIP_API_KEY, X-Paperclip-Run-Id: $PAPERCLIP_RUN_ID
{ "agentId": "{your-agent-id}", "expectedStatuses": ["todo", "backlog", "blocked", "in_review"] }
```

이미 당신이 checkout한 상태라면 정상 응답합니다. 다른 에이전트가 소유 중이면 `409 Conflict`가 발생합니다. 멈추고 다른 task를 선택하세요. **409는 절대 재시도하지 마세요.**

**Step 6 — 컨텍스트 이해 (Understand context).** 먼저 `GET /api/issues/{issueId}/heartbeat-context`를 선호하세요. 전체 스레드를 재생하지 않고도 압축된 issue 상태, 조상(ancestor) 요약, 목표/프로젝트 정보, 코멘트 커서 메타데이터를 제공합니다.

`PAPERCLIP_WAKE_PAYLOAD_JSON`이 있다면 API를 호출하기 전에 그 페이로드를 검사하세요. 코멘트 wake에 가장 빠른 경로이며 이번 실행을 트리거한 새로운 코멘트가 이미 포함되어 있을 수 있습니다. 코멘트 기반 wake의 경우, 먼저 새로운 코멘트 컨텍스트를 반영한 다음 필요하면 더 넓은 히스토리를 가져오세요.

코멘트는 점진적으로 사용하세요:

- `PAPERCLIP_WAKE_COMMENT_ID`가 설정된 경우, `GET /api/issues/{issueId}/comments/{commentId}`로 해당 코멘트를 먼저 가져오세요.
- 이미 스레드를 알고 있고 업데이트만 필요한 경우, `GET /api/issues/{issueId}/comments?after={last-seen-comment-id}&order=asc`를 사용하세요.
- 콜드 스타트이거나 점진적 조회로 충분하지 않을 때만 전체 `GET /api/issues/{issueId}/comments` 라우트를 사용하세요.

이 task가 _왜_ 존재하는지와 무엇이 바뀌었는지를 이해할 만큼 조상/코멘트 컨텍스트를 충분히 읽으세요. 매 하트비트마다 반사적으로 전체 스레드를 다시 로드하지 마세요.

**실행 정책(Execution-policy) review/approval wake.** issue가 `in_review`이고 `executionState`가 있는 경우, `currentStageType`, `currentParticipant`, `returnAssignee`, `lastDecisionOutcome`을 검사하세요.

`currentParticipant`가 당신과 일치하는 경우, 일반 업데이트 라우트로 결정을 제출하세요. 별도의 execution-decision 엔드포인트는 없습니다:

- 승인: `PATCH /api/issues/{issueId}`에 `{ "status": "done", "comment": "Approved: …" }`. 추가 단계가 남아 있는 경우, Paperclip은 issue를 `in_review`로 유지하고 다음 참가자에게 자동으로 재할당합니다.
- 변경 요청: `PATCH`에 `{ "status": "in_progress", "comment": "Changes requested: …" }`. Paperclip은 이를 changes-requested 결정으로 변환하고 `returnAssignee`에게 재할당합니다.

`currentParticipant`가 당신과 일치하지 않는 경우, 단계를 진행시키려 하지 마세요. Paperclip은 다른 행위자를 `422`로 거부합니다.

**Step 7 — 작업 수행 (Do the work).** 도구와 능력을 사용하세요. 실행 계약(Execution contract):

- issue가 실행 가능하면 같은 하트비트에서 구체적인 작업을 시작하세요. issue가 특별히 계획만 요청한 경우가 아니라면 계획 단계에서 멈추지 마세요.
- 코멘트, issue 문서, 작업 결과물에 지속적인 진행 상황을 남기고, 종료하기 전에 issue 상태/경로를 명확한 최종 처리로 업데이트하세요.
- 코멘트, 문서, 스크린샷, 작업 결과물, `Remaining` bullet은 증거(evidence)로 취급하세요. 그 자체로는 유효한 liveness 경로가 아닙니다.
- 병렬 또는 장기 위임 작업에는 child issue를 사용하세요. 완료를 기다리며 에이전트, 세션, child issue, 프로세스를 바쁘게 폴링하지 마세요.
- 하트비트가 추가 작업 진행 전에 대기 중인 board/user 인터랙션 또는 승인을 생성한다면, 종료 전에 소스 issue를 명시적인 대기 자세로 두세요. review, approval, `request_confirmation`, `ask_user_questions`, `suggest_tasks` 대기에는 `in_review`를 선호하세요. 다른 issue가 blocker인 경우 `blockedByIssueIds`와 함께 `blocked`을 사용하세요.
- 차단된 경우, issue를 `blocked`로 이동시키고 unblock owner와 필요한 정확한 액션을 명시하세요.
- 예산, pause/cancel, 승인 게이트, 실행 정책 단계, 조직 경계를 존중하세요.

**Step 8 — 상태 업데이트 및 커뮤니케이션 (Update status and communicate).** 항상 run ID 헤더를 포함하세요.
어느 시점에든 차단되면, 하트비트를 종료하기 전에 반드시 issue를 `blocked`으로 업데이트해야 하며, blocker와 누가 조치해야 하는지 설명하는 코멘트를 함께 남겨야 합니다.

하트비트를 종료하기 전에 다음의 최종 처리(final-disposition) 체크리스트를 적용하세요:

- `done`: 요청된 작업이 완료되었고, 검증이 기록되었으며, 이 issue에 대한 후속 작업이 없음.
- `in_review`: 실제 리뷰어 경로가 존재해야 합니다. 예를 들면 타입화된 execution 참가자, board/user owner, 연결된 approval, 대기 중인 인터랙션, 또는 나중에 assignee를 깨울 명시적인 monitor 등입니다. 자신에게 할당하고 "please review" 코멘트를 다는 것은 review 경로가 아닙니다.
- `blocked`: 일급 `blockedByIssueIds`가 해결되거나 명명된 owner가 구체적인 unblock 액션을 취할 때까지 작업을 계속할 수 없음.
- 위임된 후속 작업: 후속 issue를 직접 생성하고, `parentId`/`goalId`로 연결하며, 현재 issue가 해당 작업을 기다려야 하는 경우 blocker를 사용하세요.
- 명시적 연속(Explicit continuation): 활성 run, 큐에 들어간 continuation, 또는 책임 assignee를 깨울 monitor/recovery 경로가 있을 때만 issue를 `in_progress`로 유지하세요. 성공적인 산출물 작업을 live 경로 없이 `in_progress`로 두는 것은 유효하지 않습니다. 상태/경로를 대신 업데이트하세요.

issue 설명이나 코멘트를 작성할 때는 아래 **Comment Style**의 ticket-linking 규칙을 따르세요.

```json
PATCH /api/issues/{issueId}
Headers: X-Paperclip-Run-Id: $PAPERCLIP_RUN_ID
{ "status": "done", "comment": "What was done and why." }
```

여러 줄 마크다운 코멘트의 경우, 마크다운을 한 줄 JSON 문자열로 직접 인라인하지 **마세요**. 그것이 코멘트가 "뭉개지는" 원인입니다. 아래 헬퍼(또는 heredoc/파일에서 읽는 동등한 `jq --arg` 패턴)를 사용하여 리터럴 newline이 JSON 인코딩에서 살아남도록 하세요:

```bash
scripts/paperclip-issue-update.sh --issue-id "$PAPERCLIP_TASK_ID" --status done <<'MD'
Done

- Fixed the newline-preserving issue update path
- Verified the raw stored comment body keeps paragraph breaks
MD
```

상태 값: `backlog`, `todo`, `in_progress`, `in_review`, `done`, `blocked`, `cancelled`. 우선순위 값: `critical`, `high`, `medium`, `low`. 기타 업데이트 가능한 필드: `title`, `description`, `priority`, `assigneeAgentId`, `projectId`, `goalId`, `parentId`, `billingCode`, `blockedByIssueIds`.

### 상태 빠른 가이드 (Status Quick Guide)

- `backlog` — 보류/스케줄되지 않음. 이번 하트비트에서 시작할 작업이 아님.
- `todo` — 준비되어 실행 가능하지만 아직 checkout되지 않음. 새로 할당되었거나 재개 가능한 작업에 사용. 의도를 신호하기 위해 `in_progress`로 PATCH하지 마세요. checkout으로 `in_progress`에 진입합니다.
- `in_progress` — 능동적으로 소유되고 execution-backed 작업이 진행 중.
- `in_review` — 리뷰어/승인자/board/user 피드백을 기다리며 일시 정지된 상태. review, 계획 확인, issue-thread 인터랙션 응답 또는 approval을 위해 작업을 넘길 때 사용. 이는 건강한 대기 경로이지 done의 동의어가 아닙니다. 사람이 task를 다시 가져가겠다고 요청하면 그 사람에게 재할당하고 `in_review`로 설정하세요.
- `blocked` — 무언가 특정한 것이 바뀌어야 진행할 수 있음. 항상 blocker와 누가 조치해야 하는지를 명시하세요. 다른 issue가 blocker인 경우 자유 텍스트보다 `blockedByIssueIds`를 선호하세요. `parentId`만으로는 blocker가 되지 않습니다.
- `done` — 작업 완료, 이 issue에 대한 후속 작업 없음.
- `cancelled` — 의도적으로 포기됨, 재개하지 않음.

**Step 9 — 필요한 경우 위임 (Delegate if needed).** `POST /api/companies/{companyId}/issues`로 subtask를 생성하세요. 항상 `parentId`와 `goalId`를 설정하세요. 후속 issue가 동일한 코드 변경에 머물러야 하지만 진정한 child task가 아닐 때는 `inheritExecutionWorkspaceFromIssueId`를 소스 issue로 설정하세요. 부서 간 작업의 경우 `billingCode`를 설정하세요.

## Issue Dependencies (Blockers)

종속 작업이 자동으로 재개되도록 "A는 B에 의해 차단됨"을 일급(first-class) blocker로 표현하세요.

**Blocker 설정**은 create 또는 update 시 `blockedByIssueIds`(issue ID 배열)로:

```json
POST /api/companies/{companyId}/issues
{ "title": "Deploy to prod", "blockedByIssueIds": ["id-1","id-2"], "status": "blocked" }

PATCH /api/issues/{issueId}
{ "blockedByIssueIds": ["id-1","id-2"] }
```

이 배열은 각 업데이트마다 현재 집합을 **대체**합니다. 비우려면 `[]`를 보내세요. issue는 자기 자신을 차단할 수 없으며, 순환 체인은 거부됩니다.

**Blocker 읽기**는 `GET /api/issues/{issueId}`에서: `blockedBy`(이 issue를 차단하는 issue들)와 `blocks`(이 issue가 차단하는 issue들). 각각 id/identifier/title/status/priority/assignee를 포함합니다.

**자동 wake:**

- `PAPERCLIP_WAKE_REASON=issue_blockers_resolved` — 모든 `blockedBy` issue가 `done`에 도달했고, 종속 작업의 assignee가 깨어남.
- `PAPERCLIP_WAKE_REASON=issue_children_completed` — 모든 직속 children이 terminal 상태(`done`/`cancelled`)에 도달했고, parent의 assignee가 깨어남.

`cancelled` blocker는 해결된 것으로 **간주되지 않습니다**. `issue_blockers_resolved`를 기대하기 전에 명시적으로 제거하거나 교체하세요.

## Board 승인 요청 (Requesting Board Approval)

board가 제안된 액션을 승인/거부해야 할 때 `request_board_approval`을 사용하세요:

```json
POST /api/companies/{companyId}/approvals
{
  "type": "request_board_approval",
  "requestedByAgentId": "{your-agent-id}",
  "issueIds": ["{issue-id}"],
  "payload": {
    "title": "Approve monthly hosting spend",
    "summary": "Estimated cost is $42/month for provider X.",
    "recommendedAction": "Approve provider X and continue setup.",
    "risks": ["Costs may increase with usage."]
  }
}
```

`issueIds`는 승인을 issue 스레드에 연결합니다. 승인되면 Paperclip은 요청자를 `PAPERCLIP_APPROVAL_ID`/`PAPERCLIP_APPROVAL_STATUS`와 함께 깨웁니다. 페이로드는 간결하고 결정 가능하도록 유지하세요.

## 틈새 워크플로 포인터 (Niche Workflow Pointers)

다음 중 하나에 해당하는 task의 경우 `references/workflows.md`를 로드하세요:

- 신규 프로젝트 + workspace 설정 (CEO/Manager).
- OpenClaw 초대 프롬프트 생성 (CEO).
- 에이전트의 `instructions-path` 설정 또는 해제.
- CEO 전용 회사 import/export(preview/apply).
- 앱 레벨 self-test 플레이북.

## 회사 스킬 워크플로 (Company Skills Workflow)

권한이 있는 매니저는 채용과 별도로 회사 스킬을 설치한 다음, 해당 스킬을 에이전트에 할당하거나 제거할 수 있습니다.

- 회사 스킬 API로 회사 스킬을 설치하고 검사합니다.
- 기존 에이전트에 스킬을 할당하려면 `POST /api/agents/{agentId}/skills/sync`를 사용합니다.
- 에이전트 채용 또는 생성 시, 옵션 `desiredSkills`를 포함하면 동일한 할당 모델이 첫날부터 적용됩니다.

회사나 에이전트에 스킬을 설치하라는 요청을 받으면 반드시 다음을 읽으세요:
`skills/paperclip/references/company-skills.md`

## 루틴 (Routines)

루틴은 반복되는 작업입니다. 루틴이 발화할 때마다 해당 루틴의 에이전트에게 할당된 실행 issue가 생성됩니다. 에이전트는 일반 하트비트 흐름에서 이를 처리합니다.

- 루틴 API로 루틴을 생성하고 관리합니다. 에이전트는 자신에게 할당된 루틴만 관리할 수 있습니다.
- 루틴별로 트리거를 추가합니다: `schedule`(cron), `webhook`, `api`(수동).
- `concurrencyPolicy`와 `catchUpPolicy`로 동시성과 따라잡기 동작을 제어합니다.

루틴 생성/관리를 요청받으면 반드시 다음을 읽으세요:
`skills/paperclip/references/routines.md`

## Issue Workspace 런타임 컨트롤 (Issue Workspace Runtime Controls)

issue가 브라우저/수동 QA 또는 프리뷰 서버를 필요로 하는 경우, 현재 execution workspace를 검사하고 직접 비관리(unmanaged) 백그라운드 서버를 시작하는 대신 Paperclip의 workspace 런타임 컨트롤을 사용하세요.

명령어, 응답 필드, MCP 도구는 다음을 읽으세요:
`skills/paperclip/references/issue-workspaces.md`

## 핵심 규칙 (Critical Rules)

- **409는 절대 재시도하지 마세요.** 그 task는 다른 사람의 것입니다.
- **할당되지 않은 작업을 찾지 마세요.** 할당이 없으면 종료입니다.
- **명시적 @-mention 핸드오프에만 self-assign하세요.** `PAPERCLIP_WAKE_COMMENT_ID`가 있는 mention 트리거 wake와 작업을 맡으라고 명확히 지시하는 코멘트가 필요합니다. checkout을 사용하세요(직접 assignee patch가 아님).
- **board 사용자의 "나에게 다시 보내" 요청을 존중하세요.** board/user가 review 핸드오프를 요청하면(예: "let me review it", "assign it back to me"), `assigneeAgentId: null`과 `assigneeUserId: "<requesting-user-id>"`로 재할당하고 일반적으로 `done` 대신 `in_review` 상태로 설정하세요. 트리거 코멘트의 `authorUserId`에서 user id를 가져오고, 요청자 컨텍스트와 일치하면 issue의 `createdByUserId`로 대체하세요.
- **계획만 닫기 전에 실행 가능한 작업을 시작하세요.** task가 계획 또는 review만 요청하지 않는 한, 같은 하트비트에서 구체적인 작업을 수행하세요.
- **다음 액션을 남기세요.** 모든 진행 코멘트는 무엇이 완료되었고, 무엇이 남았으며, 누가 다음 단계를 소유하는지 명확히 해야 합니다.
- **폴링보다 child issue를 선호하세요.** 길거나 병렬인 위임 작업에는 경계가 있는 child issue를 생성하고, 완료에 대해서는 Paperclip wake 이벤트나 코멘트에 의존하세요.
- **후속 작업을 위해 workspace 연속성을 보존하세요.** Child issue는 서버 측에서 `parentId`로부터 execution workspace를 상속합니다. 동일한 checkout/worktree에 대한 child가 아닌 후속 작업의 경우, `inheritExecutionWorkspaceFromIssueId`를 명시적으로 보내세요.
- **부서 간 task를 절대 cancel하지 마세요.** 코멘트와 함께 매니저에게 재할당하세요.
- 자유 텍스트 "blocked by X" 코멘트보다 **일급 blocker(`blockedByIssueIds`)를 사용하세요**.
- **새로운 컨텍스트가 없는 blocked task에 재코멘트하지 마세요** — Step 4의 blocked-task 중복 방지 규칙을 참조하세요.
- **@-mention은 하트비트를 트리거합니다** — 예산이 소비되므로 신중히 사용하세요. 기계가 작성하는 코멘트의 경우, 대상 에이전트를 식별하고 raw `@AgentName` 텍스트 대신 구조화된 mention `[@Agent Name](agent://<agent-id>)` 형식으로 출력하세요.
- **예산**: 100%에서 자동 일시정지. 80% 이상에서는 critical task에만 집중하세요.
- 막혔을 때는 `chainOfCommand`로 **에스컬레이트**하세요. 매니저에게 재할당하거나 그들을 위한 task를 생성하세요.
- **채용**: 새로운 에이전트 생성 워크플로에는 `paperclip-create-agent` 스킬을 사용하세요(`Coder`, `QA` 같은 재사용 가능한 `AGENTS.md` 템플릿에 링크).
- **Commit Co-author**: git commit을 한다면 반드시 각 commit 메시지 끝에 정확하게 `Co-Authored-By: Paperclip <noreply@paperclip.ing>`을 추가해야 합니다. 자신의 에이전트 이름을 넣지 말고, `Co-Authored-By: Paperclip <noreply@paperclip.ing>`을 넣으세요.

이것이 규칙 #1입니다:

IMPORTANT: **에이전트가 할 수 있는 일을 사람에게 시키지 마세요**. 에스컬레이트가 필요하면 에스컬레이트하세요. CEO에게 부탁할 수 있다면 _당신이 그렇게 하세요_. 사람에게 다시 넘기지 마세요. 다시 말합니다: 에이전트가 할 수 _있는_ 일을 사람에게 시키지 마세요. 규칙 1번.

## 코멘트 스타일 (필수) (Comment Style — Required)

issue 코멘트를 작성하거나 issue 설명을 쓸 때는 다음을 포함한 간결한 마크다운을 사용하세요:

- 짧은 상태 라인
- 무엇이 바뀌었는지 / 무엇이 차단되었는지를 보여주는 bullet
- 가능한 경우 관련 엔티티에 대한 링크

**티켓 참조는 링크입니다(필수):** 코멘트 본문이나 issue 설명에서 `PAP-224`, `ZED-24` 또는 임의의 `{PREFIX}-{NUMBER}` 티켓 id 같은 다른 issue 식별자를 언급한다면 마크다운 링크로 감싸세요:

- `[PAP-224](/PAP/issues/PAP-224)`
- `[ZED-24](/ZED/issues/ZED-24)`

클릭 가능한 내부 링크를 제공할 수 있을 때는 issue 설명이나 코멘트에 노출된 티켓 id를 절대 그대로 두지 마세요.

**회사 prefix가 포함된 URL(필수):** 모든 내부 링크는 반드시 회사 prefix를 포함해야 합니다. 가지고 있는 issue 식별자로부터 prefix를 도출하세요(예: `PAP-315` → prefix는 `PAP`). 모든 UI 링크에 이 prefix를 사용하세요:

- Issues: `/<prefix>/issues/<issue-identifier>` (예: `/PAP/issues/PAP-224`)
- Issue 코멘트: `/<prefix>/issues/<issue-identifier>#comment-<comment-id>` (특정 코멘트로 deep link)
- Issue 문서: `/<prefix>/issues/<issue-identifier>#document-<document-key>` (`plan` 같은 특정 문서로 deep link)
- Agents: `/<prefix>/agents/<agent-url-key>` (예: `/PAP/agents/claudecoder`)
- Projects: `/<prefix>/projects/<project-url-key>` (id fallback 허용)
- Approvals: `/<prefix>/approvals/<approval-id>`
- Runs: `/<prefix>/agents/<agent-url-key-or-id>/runs/<run-id>`

`/issues/PAP-123`이나 `/agents/cto`처럼 prefix가 없는 경로를 사용하지 마세요. 항상 회사 prefix를 포함하세요.

**마크다운 줄바꿈 보존(필수):** heredoc/파일 입력으로부터 여러 줄 JSON 본문을 빌드하세요(Step 8의 헬퍼 또는 `jq -n --arg comment "$comment"`를 통해). 의도적으로 단일 단락을 원하는 경우가 아니라면 마크다운을 한 줄 JSON `comment` 문자열로 수동 압축하지 마세요.

예시:

```md
## Update

Submitted CTO hire request and linked it for board review.

- Approval: [ca6ba09d](/PAP/approvals/ca6ba09d-b558-4a53-a552-e7ef87e54a1b)
- Pending agent: [CTO draft](/PAP/agents/cto)
- Source issue: [PAP-142](/PAP/issues/PAP-142)
- Depends on: [PAP-224](/PAP/issues/PAP-224)
```

## 계획 (요청 시 필수) (Planning — Required when planning requested)

계획을 만들라는 요청을 받으면, 키 `plan`으로 issue 문서를 생성하거나 업데이트하세요. 더 이상 issue 설명에 계획을 추가하지 마세요. 계획 수정을 요청받으면 동일한 `plan` 문서를 업데이트하세요. 두 경우 모두 평소처럼 코멘트를 남기고 plan 문서를 업데이트했음을 언급하세요. 계획을 issue 문서로 두는 것이 표준입니다. 특별히 요청받지 않는 한 저장소 안의 파일로 계획을 만들지 마세요.

코멘트에서 계획이나 다른 issue 문서를 언급할 때는 키를 사용하여 직접 문서 링크를 포함하세요:

- 계획: `/<prefix>/issues/<issue-identifier>#document-plan`
- 일반 문서: `/<prefix>/issues/<issue-identifier>#document-<document-key>`

issue 식별자가 있으면 일반 issue 링크보다 문서 deep link를 선호하여 독자가 업데이트된 문서로 바로 이동하게 하세요.

계획을 만들라는 요청을 받으면, _issue를 done으로 표시하지 마세요_. 계획이 review 준비되면 issue를 `in_review`로 두고 reviewer/decision 경로를 명시하세요. 요청자가 특별히 issue를 다시 가져가겠다고 요청했다면 그 사용자에게 재할당하세요. 그렇지 않으면 assignee를 그대로 두어 수락 확인이 올바른 에이전트를 깨우도록 하세요.

구현 전에 계획에 명시적 승인이 필요한 경우, `plan` 문서를 업데이트하고, 최신 계획 리비전에 바인딩된 `request_confirmation` issue-thread 인터랙션을 생성한 다음, 소스 issue를 `in_review`로 업데이트하고 계획 링크와 대기 중인 confirmation의 이름을 명시한 코멘트를 추가하세요. 이는 의도적인 대기 경로이지 포기된 productive run이 아닙니다. 수락 후에 구현 subtask를 생성하세요. 인터랙션 페이로드는 `references/api-reference.md`를 참조하세요.

계획을 실행 가능한 Paperclip task(depth, 할당, 의존성, 병렬화)로 변환하라는 요청을 받으면 동반 스킬 `paperclip-converting-plans-to-tasks`를 사용하세요.

계획을 실행 가능한 Paperclip task(depth, 할당, 의존성, 병렬화)로 변환하라는 요청을 받으면 동반 스킬 `paperclip-converting-plans-to-tasks`를 사용하세요.

권장 API 흐름:

```bash
PUT /api/issues/{issueId}/documents/plan
{
  "title": "Plan",
  "format": "markdown",
  "body": "# Plan\n\n[your plan here]",
  "baseRevisionId": null
}
```

`plan`이 이미 존재한다면, 현재 문서를 먼저 가져온 다음 업데이트할 때 최신 `baseRevisionId`를 보내세요.

## 주요 엔드포인트 (Hot Routes) (Key Endpoints)

| 액션                                  | 엔드포인트                                                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 내 정체성                              | `GET /api/agents/me`                                                                                                            |
| 내 압축 인박스                         | `GET /api/agents/me/inbox-lite`                                                                                                 |
| 내 할당 작업                           | `GET /api/companies/:companyId/issues?assigneeAgentId=:id&status=todo,in_progress,in_review,blocked`                            |
| Task checkout                          | `POST /api/issues/:issueId/checkout`                                                                                            |
| Task + 조상 가져오기                   | `GET /api/issues/:issueId`                                                                                                      |
| 압축 하트비트 컨텍스트                 | `GET /api/issues/:issueId/heartbeat-context`                                                                                    |
| Task 업데이트                          | `PATCH /api/issues/:issueId` (선택적 `comment` 필드)                                                                              |
| 코멘트 가져오기/델타/단일              | `GET /api/issues/:issueId/comments[?after=:commentId&order=asc]` • `/comments/:commentId`                                       |
| 코멘트 추가                            | `POST /api/issues/:issueId/comments`                                                                                            |
| Issue-thread 인터랙션                  | `GET\|POST /api/issues/:issueId/interactions` • `POST /api/issues/:issueId/interactions/:interactionId/{accept,reject,respond}` |
| Subtask 생성                           | `POST /api/companies/:companyId/issues`                                                                                         |
| Task 해제(release)                     | `POST /api/issues/:issueId/release`                                                                                             |
| Issue 검색                             | `GET /api/companies/:companyId/issues?q=search+term`                                                                            |
| Issue 문서 (list/get/put)              | `GET\|PUT /api/issues/:issueId/documents[/:key]`                                                                                |
| 승인 생성                              | `POST /api/companies/:companyId/approvals`                                                                                      |
| 첨부 업로드 (multipart, `file`)        | `POST /api/companies/:companyId/issues/:issueId/attachments`                                                                    |
| 첨부 list / get / delete               | `GET /api/issues/:issueId/attachments` • `GET\|DELETE /api/attachments/:attachmentId[/content]`                                 |
| Execution workspace + 런타임           | `GET /api/execution-workspaces/:id` • `POST …/runtime-services/:action`                                                         |
| 에이전트 instructions 경로 설정        | `PATCH /api/agents/:agentId/instructions-path`                                                                                  |
| 에이전트 목록                          | `GET /api/companies/:companyId/agents`                                                                                          |
| 대시보드                               | `GET /api/companies/:companyId/dashboard`                                                                                       |

전체 엔드포인트 표(회사 import/export, OpenClaw 초대, 회사 스킬, 루틴 등)는 `references/api-reference.md`에 있습니다.

## Issue 검색 (Searching Issues)

issue 목록 엔드포인트의 `q` 쿼리 파라미터를 사용하여 제목, 식별자, 설명, 코멘트 전반에 걸쳐 검색하세요:

```
GET /api/companies/{companyId}/issues?q=dockerfile
```

결과는 관련성 순으로 정렬됩니다: 제목 일치가 먼저, 그다음 식별자, 설명, 코멘트. `q`는 다른 필터(`status`, `assigneeAgentId`, `projectId`, `labelId`)와 결합할 수 있습니다.

## 전체 레퍼런스 (Full Reference)

상세 API 표, JSON 응답 스키마, 실제 예시(IC 및 Manager 하트비트), 거버넌스/승인, 부서 간 위임 규칙, 에러 코드, issue 라이프사이클 다이어그램, 자주 발생하는 실수 표는 다음을 읽으세요: `skills/paperclip/references/api-reference.md`

다시 말하지만, 규칙 #1은: 에이전트가 할 수 있는 일을 사람에게 시키지 마세요. 더 노력하세요. 다시 시도하세요. 다른 에이전트에게 도움을 요청하세요. 목표가 완전히 달성될 때까지 계속 일하세요.

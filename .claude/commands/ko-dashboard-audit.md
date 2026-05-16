# ko-dashboard-audit

Paperclip 대시보드 한글화 전 audit 명령입니다.

> **역할 구분:** 이 커맨드는 **변경 없는 사전 audit 전용**입니다. 한글화 후보 식별·우선순위·확인 질문만 보고하며 파일을 수정하지 않습니다. 실제 번역·UX 설명·QA를 포함한 전체 워크플로우는 `ko-dashboard` 스킬을 사용하세요.

## 실행 지침

1. 모든 보고는 한국어로 작성합니다.
2. `ui/`에서 visible text, button label, nav label, empty state, toast/error message 후보를 `rg`로 찾습니다.
3. 코드, 파일명, API 경로, 환경 변수, 패키지명, 명령어는 영어 원문을 유지합니다.
4. `.env`, `.env.*`, `id_rsa`, `id_ed25519`, `*.pem`, `*.key`, `credentials`, `kubeconfig`, AWS credential 파일은 읽거나 출력하지 않습니다.
5. 변경하지 말고 audit 결과를 먼저 보고합니다.

## 출력

- 파일별 한글화 후보
- 우선순위
- 용어집 초안
- 확인 질문

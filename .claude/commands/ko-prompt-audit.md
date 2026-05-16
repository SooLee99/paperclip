# ko-prompt-audit

Paperclip 프롬프트/운영 문구 한국어화 전 audit 명령입니다.

> **역할 구분:** 이 커맨드는 **변경 없는 사전 audit 전용**입니다. 프롬프트/문구 후보 식별과 도메인 불변량 보존 점검만 보고하며 파일을 수정하지 않습니다. 실제 한국어화 작업은 `ko-prompt-localizer` 에이전트(또는 `ko-dashboard` 스킬)를 사용하세요.

## 실행 지침

1. 모든 보고는 한국어로 작성합니다.
2. `server/`, `packages/shared/`, `packages/adapters/`, `packages/adapter-utils/`에서 prompt, instruction, operator-facing message 후보를 찾습니다.
3. 코드, 파일명, API 경로, 환경 변수, 패키지명, 명령어는 영어 원문을 유지합니다.
4. 민감 파일은 읽거나 출력하지 않습니다.
5. approval gate, company boundary, budget hard-stop 의미가 바뀔 수 있는 문구는 별도 표시합니다.

## 출력

- 파일별 프롬프트/문구 후보
- 번역 시 보존해야 할 불변조건
- 용어집 초안
- 확인 질문

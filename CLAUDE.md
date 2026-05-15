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

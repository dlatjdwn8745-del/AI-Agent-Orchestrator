# 작업 인수인계

## 저장소
- GitHub: `dlatjdwn8745-del/AI-Agent-Orchestrator`
- 목적: 에이전트 지침과 안전한 공통 설정의 버전관리
- 기본 브랜치: GitHub 저장소의 기본 브랜치 확인 후 사용

## 현재 저장 범위
- 공통 작업 원칙: `AGENTS.md`
- 역할별 에이전트 지침: `.opencode/agents/`
- 저장소 안내 및 제외 규칙: `README.md`, `.gitignore`, `docs/SECURITY.md`

## 의도적으로 저장하지 않은 항목
- 실제 업무 입력자료와 결과물(input/output)
- HWP/HWPX, PDF, XLSX 등 행정문서
- OpenCode 로컬 설정과 인증정보
- 로컬 MCP 명령·계정 경로·DB·로그·백업
- 작업 중 생성된 개별 보고서와 사례관리 관련 자료

## 다음 작업
1. 집 PC의 프로젝트 경로에 이 저장소를 연결하거나 clone 상태를 확인한다.
2. 회사 PC에서는 승인된 업무공간에 clone한다.
3. 각 PC의 로컬 OpenCode 설정과 MCP 경로를 별도로 구성한다. 로컬 설정 파일은 Git에 올리지 않는다.
4. 비식별 가상자료로 연결과 에이전트 순서를 검증한다.
5. 변경사항을 반영하기 전 `git status`와 diff를 검토하고 민감자료가 없는지 확인한다.

## 미완료 / 주의
- 집 PC의 기존 작업 디렉터리와 이 안전한 GitHub 저장소의 로컬 연결은 별도 확인이 필요하다.
- 현재 저장소에는 실제 input/output 자료가 포함되어 있지 않다.
- OpenCode MCP 연결 및 최소 권한 설정은 각 PC에서 재검증해야 한다.

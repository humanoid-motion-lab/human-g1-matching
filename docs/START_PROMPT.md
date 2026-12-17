# Codex 시작 프롬프트 — human-g1-matching

아래 내용을 저장소 루트에서 Codex에 전달합니다.

```text
내 담당은 팀원 3이며 저장소는 human-g1-matching다. README.md, AGENTS.md, docs/WORKFLOW.md,
Organization의 협업·데이터·인수인계 규칙을 읽고 입력과 담당 경계를 요약하라.
WSL2 Ubuntu 또는 Linux x86-64에서 기존 gh 인증과 uv를 확인하고 `uv sync --locked`를 실행한다.
첫 Issue 초안 제목은 “M01 — 인간·G1 입력 인수 기준 검토”다. 목표, 입력·라이선스, 범위, 출력,
재현 가능한 완료 기준, 담당자와 검토자를 적어라. 승인된 Issue에는
analysis/issue-<번호>-<설명> 또는 feat/issue-<번호>-<설명> 브랜치로 작업하라.
M01에서 팀원 1·2의 예정 산출물과 DRAFT 계약의 키·출처·라이선스·좌표를
검토하고 intake_checklist.md와 미충족 항목을 작성하라. 승인 입력이 없으면 허용된
합성 예제로 스키마 및 파서 경계를 검증하라. 실제 매칭 단계는 승인된 입력을 받은 뒤
구간 대응, 관절 매핑, 리타게팅, 정렬 및 검수 Issue로 나누어 준비하라.
`uv run --locked ruff check .`와 `uv run --locked pytest`를 실행하고 로컬·호스팅 결과를 각각 기록한다.
출력 경로, 승인 대상 commit과 run ID, 계약/설정 버전, 입출력 SHA-256,
재현 명령, 접근 제한과 미충족 조건을 남겨라. 실제 입력이 없으면 BLOCKED로
기록하고 합성 검증을 명시하라. 후속 단계는 해당 Issue 범위에서만 착수하라.
팀 공통 인수인계 양식으로 승인 결과를 전달하고 교차 검토를 요청하라.
```

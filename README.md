# 인간–G1 행동 매칭

인간 행동과 실측 G1 성공 행동의 의미·동작 구간 대응을 검토합니다.

담당은 **팀원 3**입니다. 인간–G1 매칭·리타게팅·학습 적합성를 관리합니다.

## 시작하기

Organization 초대 수락과 저장소 접근 확인 후 실행합니다.

```bash
gh auth status
gh repo clone humanoid-motion-lab/human-g1-matching
cd human-g1-matching
```

WSL2 Ubuntu 또는 Linux x86-64에서 Git, GitHub CLI, uv를 사용합니다. Python 3.12는 uv가 선택합니다.

```bash
uv sync --locked
uv run --locked ruff check .
uv run --locked pytest
```

[시작 프롬프트](docs/START_PROMPT.md)를 저장소 루트의 Codex에 전달합니다. 첫 Issue는 **M01 — 인간·G1 입력 인수 기준 검토**로 준비합니다.

[입력 계약과 매칭 절차](docs/WORKFLOW.md) · [분석 등록부](configs/registry.toml)

[팀 온보딩](https://github.com/humanoid-motion-lab/.github/blob/main/docs/ONBOARDING.md) · [협업 규칙](https://github.com/humanoid-motion-lab/.github/blob/main/CONTRIBUTING.md) · [인수인계](https://github.com/humanoid-motion-lab/.github/blob/main/docs/HANDOFF.md)

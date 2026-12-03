# tools

Tools for programming with AI.
AI와 함께 프로그래밍할 때 쓰는 지침 파일 모음입니다.

## Choose a workflow / 작업 방식 선택

- One AI agent handles the work end to end. See the [single-agent guidelines](single-agent/README.md).<br>
  한 AI가 작업을 처음부터 끝까지 맡는다면 [단일 에이전트 지침](single-agent/README.md)을 사용하세요.

- GPT (Codex) coordinates, reviews, draws 2D art, and refines 3D models generated mainly by Tripo. Claude writes code and integrates assets in a separate Orca worker session. Add support workers when needed.<br>
  GPT(Codex)가 지휘·검수와 2D 그림을 맡고, Tripo가 주로 생성한 3D 모델을 다듬습니다. Claude는 별도 Orca 워커 세션에서 코딩과 에셋 반영을 맡습니다. 필요한 경우 보조 워커를 배정합니다.

## Orchestration setup / 오케스트레이션 설정

Each file comes in Korean (`.kr`) and English (`.en`). Pick one and remove the language tag from the name.
각 파일은 한국어(`.kr`)와 영어(`.en`) 버전이 있습니다. 하나를 골라 이름에서 언어 표시를 지우세요.

```
CLAUDE.kr.md     →  CLAUDE.md
AGENTS.kr.md     →  AGENTS.md
CHECKLIST.kr.md  →  CHECKLIST.md
SKILL.kr.md      →  SKILL.md
AUTOMATION.kr.md →  AUTOMATION.md
```

Place the files in the root of each project, not in a drive root containing several projects.
여러 프로젝트가 있는 드라이브 루트가 아니라 각 프로젝트 루트에 두세요.

In the GPT session, load the installed Orca guide with `ORCA skills get orchestration`. See the detailed workflow in [Korean](CLAUDE.kr.md#3-orca-작업-배정과-구현) or [English](CLAUDE.en.md#3-orca-assignment-and-implementation). Use the session’s Orca executable in place of `ORCA`.
GPT 세션에서 `ORCA skills get orchestration`으로 설치된 가이드를 확인하세요. `ORCA`는 현재 세션의 Orca 실행 파일로 바꿉니다.

## Files / 파일

### CLAUDE.md
- **Role:** Defines responsibilities, Orca assignment and reporting, GPT review and rework, and the 2D/3D artwork pipeline (GPT art, Tripo 3D, `art-handoff/` folder).
- **역할:** 역할 분담, Orca 배정과 보고, GPT 검수와 재작업, 2D·3D 아트 작업 절차(GPT 그림, Tripo 3D, `art-handoff/` 폴더)를 정합니다.

### AGENTS.md
- **Role:** Sets common project rules for all agents and summarizes the GPT coordinator and Claude worker roles.
- **역할:** 공통 프로젝트 작업 규칙과 GPT 지휘자·Claude 워커의 책임을 정리합니다.

### CHECKLIST.md
- **Role:** Tracks each task’s scope, Orca IDs, implementation evidence, GPT verification, and remaining work.
- **역할:** 작업 범위, Orca ID, 구현 근거, GPT 검증 결과와 남은 일을 기록합니다.

### AUTOMATION.md
- **Role:** Defines the multi-worker automation workflow for art pipeline, development, and testing: planning discussion, reconciliation, checklist and task dependencies, plan gate, execution, separate test verification, and merge gate. Includes always-current handoff notes for usage-limit stops, and plan, task spec, and handoff templates.
- **역할:** 아트 파이프라인·개발·테스트 워커가 함께 진행하는 자동화 절차를 정합니다. 계획 상의, 조율, 체크리스트와 작업 의존 관계, 계획 게이트, 실행, 분리된 테스트 검증, 병합 게이트와 사용량 한도 중단에 대비한 상시 인수인계와 계획안·지시서·인수인계 양식을 담습니다.

### SKILL.md
- **Role:** Guides when to read the project instructions, start or resume orchestration, and update the checklist.
- **역할:** 프로젝트 지침을 읽고 오케스트레이션을 시작·재개하며 체크리스트를 갱신하는 시점을 안내합니다.

## How they fit together / 파일 간 관계

| File | Keeps | 담는 내용 |
|---|---|---|
| `CLAUDE.md` / `AGENTS.md` | Lasting rules | 오래 유지할 규칙 |
| `CHECKLIST.md` | Current task status | 현재 작업 상태 |
| `SKILL.md` | When to read and update the others | 다른 파일을 언제 읽고 갱신할지 |
| `AUTOMATION.md` | Multi-worker automation stages and gates | 여러 워커 자동화의 단계와 게이트 |

## Notes / 참고

- Fill in items marked `[To confirm]` / `[확인 필요]` with facts verified from your project.
  `[To confirm]` / `[확인 필요]` 표시는 프로젝트에서 확인한 사실로 채우세요.
- Do not put secrets (keys, tokens, passwords) in these files.
  비밀키, 토큰, 비밀번호는 이 파일들에 넣지 마세요.

# Single-agent guidelines / 단일 에이전트 지침

Use this profile when one AI agent handles investigation, implementation, verification, and reporting.
한 AI 에이전트가 조사, 구현, 검증, 결과 보고를 맡는 프로젝트에 적용합니다.

| File | 한국어 | English | 용도 / Purpose |
|---|---|---|---|
| `AGENTS.md` | [한국어](AGENTS.kr.md) | [English](AGENTS.en.md) | 프로젝트에 지속적으로 적용할 규칙 / Standing project rules |
| `CLAUDE.md` | [한국어](CLAUDE.kr.md) | [English](CLAUDE.en.md) | Claude Code 단일 작업 지침 / Single-agent instructions for Claude Code |
| `CHECKLIST.md` | [한국어](CHECKLIST.kr.md) | [English](CHECKLIST.en.md) | 작업 상태와 검증 기록 / Task status and verification |
| `SKILL.md` | [한국어](SKILL.kr.md) | [English](SKILL.en.md) | 지침과 체크리스트를 읽고 갱신하는 절차 / Workflow for using the rules and checklist |

Claude Code용으로 설치하려면 원하는 언어의 `CLAUDE` 파일을 프로젝트 루트에 `CLAUDE.md`로 배치하세요. 기존 지침이 있다면 필요한 규칙을 병합하세요.<br>
For Claude Code, place the `CLAUDE` file for your preferred language at the project root as `CLAUDE.md`. If the project already has instructions, merge the applicable rules.

1. 원하는 언어의 `AGENTS` 파일을 프로젝트 루트에 `AGENTS.md`로 배치합니다. 기존 지침이 있다면 필요한 규칙을 병합합니다.<br>
   Copy your language’s `AGENTS` file to the project root as `AGENTS.md`. If the project already has instructions, merge in the applicable rules.
2. 진행 기록이 필요한 작업에는 프로젝트 관례에 따라 체크리스트를 두고, 별도 규칙이 없으면 `CHECKLIST.md`를 사용합니다.<br>
   For work that needs a progress record, use the project’s checklist convention or default to `CHECKLIST.md`.
3. 스킬을 사용하려면 에이전트 도구가 지원하는 위치에 `SKILL.md`를 배치합니다. 도구에 맞게 지침을 참조하도록 설정합니다.<br>
   To use the skill, place `SKILL.md` where your agent tool expects it and configure the tool to reference the project rules.

복원 기준 / Restoration source · [`997d7e07`](https://github.com/SeoSuHyeon1213/tools/commit/997d7e07f39fe15370ec77f64cc6d3bafe40fcdf)

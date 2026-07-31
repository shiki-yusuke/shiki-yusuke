# Yusuke Shiki

Frontend engineer based in Tokyo, building reliable and measurable workflows for AI coding agents.

AIコーディングエージェントを、単にコードを生成する道具ではなく、
実行証拠・評価・仕様・コスト・人間の判断ゲートによって信頼できる開発フローに組み込むためのツールを作っています。

現在はTypeScript / Reactを中心としたフロントエンド開発に取り組んでおり、
過去にはRuby / Ruby on Railsを使用したWebアプリケーション開発も経験しています。

## Current focus

- Delivery workflows and human decision gates for AI coding agents
- Evidence-based verification of agent completion claims
- Mutation-based evaluation and test harness design
- Specification-driven impact analysis
- Token usage and cost observability
- Frontend architecture with TypeScript and React
- Local-first tooling for Claude Code and Codex CLI

## Featured projects

| Project | Description |
|---|---|
| [lane](https://github.com/shiki-yusuke/lane) | Local-first delivery-lane orchestrator with human gates, cost calibration, spec consensus, and reusable review knowledge. |
| [evigate](https://github.com/shiki-yusuke/evigate) | Verifies AI coding agents' completion claims against actual execution evidence. |
| [acyclic-eval](https://github.com/shiki-yusuke/acyclic-eval) | Mutation-based evaluation framework designed to avoid circular dependencies between test generation and the judge under evaluation. |
| [agent-cost](https://github.com/shiki-yusuke/agent-cost) | Measures token usage and estimates costs from local Claude Code and Codex CLI logs. |
| [spec-impact-analyzer](https://github.com/shiki-yusuke/spec-impact-analyzer) | Case study of evidence-backed specification impact analysis and blind-replay evaluation. |
| [ai-agent-skills-playbook](https://github.com/shiki-yusuke/ai-agent-skills-playbook) | Reusable AI-agent skills, guardrails, procedures, and evaluation patterns. |

## Published packages

| Package | Install | Purpose |
|---|---|---|
| [`spec-lane`](https://www.npmjs.com/package/spec-lane) | `npm install -g spec-lane` | Delivery-lane orchestration CLI |
| [`acyclic-eval`](https://www.npmjs.com/package/acyclic-eval) | `npm install acyclic-eval` | Mutation-based evaluation library and CLI |

## Experience

- Frontend: TypeScript, React
- Developer tooling: Node.js, Python, CLI, SQLite
- AI-assisted development: Claude Code, Codex CLI
- Previous backend experience: Ruby, Ruby on Rails

## Principles

- Claims should be backed by execution evidence.
- Evaluation design should avoid grading itself.
- Unknown should remain unknown rather than being guessed.
- Human judgment should remain explicit at consequential gates.
- Developer tooling should be inspectable, reproducible, and local-first.

## Links

- [npm](https://www.npmjs.com/~shiki-yusuke)
- [Facebook](https://www.facebook.com/yusuke.shiki.3)

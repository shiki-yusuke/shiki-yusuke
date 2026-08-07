# Yusuke Shiki

Frontend engineer based in Tokyo, building reliable and measurable workflows for AI coding agents.

AIコーディングエージェントを、単にコードを生成する道具ではなく、
実行証拠・評価・仕様・コスト・人間の判断ゲートによって信頼できる開発フローに組み込むためのツールを作っています。

現在はTypeScript / Reactを中心としたフロントエンド開発に取り組んでおり、
過去にはRuby / Ruby on Railsを使用したWebアプリケーション開発も経験しています。

## Start here

| If you want to... | Start with |
|---|---|
| Stop an AI-assisted change before an unverified assumption becomes implementation | [`spec-lane`](https://github.com/shiki-yusuke/lane) |
| Measure Claude Code / Codex token usage and estimated cost | [`agent-cost`](https://github.com/shiki-yusuke/agent-cost) |
| Emit tool-neutral PR telemetry from a delivery workflow | `spec-lane` + `agent-metrics:v1` |
| Collect agent-metrics markers into a queryable store | [`agent-metrics-harvester`](https://github.com/shiki-yusuke/agent-metrics-harvester) |
| Report estimated AI-assisted coding cost per merged PR | `agent-metrics-report` (in the harvester repo) |
| Verify an agent's completion claims against execution evidence | [`evigate`](https://github.com/shiki-yusuke/evigate) |
| Evaluate a judge without letting it shape its own test cases | [`acyclic-eval`](https://github.com/shiki-yusuke/acyclic-eval) |

## Two toolchains

**Delivery / measurement** — control a change and carry its cost/telemetry through to a report:

```text
Measure            Control          Emit               Collect                     Report
agent-cost   →   spec-lane   →   agent-metrics:v1  →  agent-metrics-harvester  →  agent-metrics-report
```

`agent-metrics:v1` is a normative, tool-neutral protocol (spec'd in
[`ai-agent-skills-playbook`](https://github.com/shiki-yusuke/ai-agent-skills-playbook)), not a
spec-lane-specific format. `spec-lane` is a reference emitter; `agent-metrics-harvester` is the
reference harvester. The protocol has a frozen contract, `agent-metrics-v1.0.0`.

**Verification / evaluation** — check what an agent claims, then check the checker:

```text
Verify agent claims        Evaluate the verifier/judge
evigate              →     acyclic-eval
```

`acyclic-eval` is evaluation infrastructure; `evigate` is a real adapter that consumes it. They
share the same evidence-first thinking as the delivery toolchain but are not wired into it.

## Principles

- Verify premises before implementation.
- Bind acceptance criteria to evidence.
- Keep consequential gates explicit for a human reviewer.
- Measure actual agent usage rather than assuming it.
- Make missing coverage visible instead of hiding it.
- Do not turn unknown data into clean-looking numbers.
- Do not let an evaluator select its own exam.

## Featured projects

| Project | Description |
|---|---|
| [lane](https://github.com/shiki-yusuke/lane) | Local-first delivery workflow for AI-assisted changes, with premise checks, acceptance gates, spec consensus, cost calibration, and optional agent-metrics emission. Published as [`spec-lane`](https://www.npmjs.com/package/spec-lane) on npm. |
| [agent-cost](https://github.com/shiki-yusuke/agent-cost) | Measures token usage and estimates costs from local Claude Code and Codex CLI logs. |
| [agent-metrics-harvester](https://github.com/shiki-yusuke/agent-metrics-harvester) | Reference harvester and store for `agent-metrics:v1` markers, plus a cost-per-merged-PR reporter. Public repository, GitHub Action, and CLI source — not distributed as an npm package. |
| [evigate](https://github.com/shiki-yusuke/evigate) | Verifies AI coding agents' completion claims against actual execution evidence. |
| [acyclic-eval](https://github.com/shiki-yusuke/acyclic-eval) | Mutation-based evaluation framework designed to avoid circular dependencies between test generation and the judge under evaluation. |
| [ai-agent-skills-playbook](https://github.com/shiki-yusuke/ai-agent-skills-playbook) | Reusable AI-agent skills, guardrails, procedures, and evaluation patterns, including the `agent-metrics:v1` protocol. |
| [spec-impact-analyzer](https://github.com/shiki-yusuke/spec-impact-analyzer) | Case study applying evidence-backed specification impact analysis and blind-replay evaluation to a real change set. |

## Evidence so far

- `spec-lane` has driven two of its own public changes end to end through the full lane workflow
  (an agent-metrics emitter, and a follow-up round of dogfood fixes).
- `agent-metrics:v1` has a frozen public contract (`agent-metrics-v1.0.0`) and conformance
  fixtures in `ai-agent-skills-playbook`.
- The emit → GitHub PR comment → harvest → store → idempotent re-fetch path has been exercised
  live on GitHub.
- `agent-metrics-report`'s cost-per-merged-PR figure is deliberately withheld when the sample
  size or cost coverage is insufficient, rather than rendered as a confident number.
- `agent-metrics-harvester`'s CI has an open Node.js 22 compatibility fix in progress; until it's
  green, treat the pipeline as public and live-canary verified, not as fully CI-green end to end.

## Published packages

| Package | Install | Purpose |
|---|---|---|
| [`spec-lane`](https://www.npmjs.com/package/spec-lane) | `npm install -g spec-lane` | Delivery workflow CLI for AI-assisted changes |
| [`acyclic-eval`](https://www.npmjs.com/package/acyclic-eval) | `npm install acyclic-eval` | Mutation-based evaluation library and CLI |

`agent-cost` and `evigate` are public repositories that are not currently published to npm.

## Experience

- Frontend: TypeScript, React
- Developer tooling: Node.js, Python, CLI, SQLite
- AI-assisted development: Claude Code, Codex CLI
- Previous backend experience: Ruby, Ruby on Rails

## Links

- [npm](https://www.npmjs.com/~shiki-yusuke)
- [Facebook](https://www.facebook.com/yusuke.shiki.3)

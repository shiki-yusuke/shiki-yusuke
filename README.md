# Yusuke Shiki

Evidence-bound delivery for coding agents — linking intent, execution evidence,
and measured cost per change, failing closed on unknowns.

Spec-driven tools define what to build; observability records what happened.
This stack is for the layer in between: deciding what you can actually claim
about a given change, and what stays unknown.

AIコーディングエージェントを、単にコードを生成する道具ではなく、
実行証拠・評価・仕様・コスト・人間の判断ゲートで検証可能な開発フローに組み込み、
そこで見つかったギャップを次の変更につなげる仕組みを作っています。

現在はTypeScript / Reactを中心としたフロントエンド開発に取り組んでおり、
過去にはRuby / Ruby on Railsを使用したWebアプリケーション開発も経験しています。

## Start here

| If you want to... | Start with |
|---|---|
| Stop an AI-assisted change before an unverified assumption becomes implementation | [`spec-lane`](https://github.com/shiki-yusuke/spec-lane) |
| Measure Claude Code / Codex token usage and estimated cost | [`agent-cost`](https://github.com/shiki-yusuke/agent-cost) |
| Bind a codebase claim to the source it came from, and catch drift | [`evidence-docs`](https://github.com/shiki-yusuke/evidence-docs) |
| Emit tool-neutral PR telemetry from a delivery workflow | `spec-lane` + `agent-metrics:v1` |
| Collect agent-metrics markers into a queryable store | [`agent-metrics-harvester`](https://github.com/shiki-yusuke/agent-metrics-harvester) |
| Report estimated AI-assisted coding cost per merged PR | `agent-metrics-report` (in the harvester repo) |
| Prove a deploy shipped exactly the artifact that was sealed — and record it either way | [`release-evidence`](https://github.com/shiki-yusuke/release-evidence) |
| Verify an agent's completion claims against execution evidence | [`evigate`](https://github.com/shiki-yusuke/evigate) |
| Evaluate a judge without letting it shape its own test cases | [`acyclic-eval`](https://github.com/shiki-yusuke/acyclic-eval) |

## The Evidence Loop

These repositories aren't independent tools — they're stages of one loop: control what
an agent is about to do, measure what it actually did, bind the resulting claims to
evidence, and feed whatever that surfaces back into the next intent.

```text
                              intent
                                │
                                ▼
                       spec-lane  (control / premise checks / acceptance gates)
                                │
                                ▼
                         implementation
                     ┌──────────┴──────────┐
                     ▼                     ▼
   measure / observe                 evidence / learn
   agent-cost                        evidence-docs
     → spec-lane (attribution)         → provenance-checked claims
     → agent-metrics:v1 (emit)         → gaps / drift surfaced
     → agent-metrics-harvester
     → agent-metrics-report
     → status page
                     └──────────┬──────────┘
                                ▼
                       release / deploy
                       release-evidence  (sealed evidence bundle → same-digest
                                │         promotion → live read-back verification)
                                ▼
                             learning
                                │
                                ▼
                           next intent

  separate axis, not wired into the loop above (post-hoc verification):
    evigate        verifies an agent's "done" claim against execution evidence
    acyclic-eval   evaluates the verifier/judge itself
```

`agent-metrics:v1` is a normative, tool-neutral protocol (spec'd in
[`ai-agent-skills-playbook`](https://github.com/shiki-yusuke/ai-agent-skills-playbook)), not a
spec-lane-specific format. `spec-lane` is a reference emitter; `agent-metrics-harvester` is the
reference harvester. The protocol has a frozen contract, `agent-metrics-v1.0.0`.

`acyclic-eval` is evaluation infrastructure; `evigate` is a real adapter that consumes it. They
share the same evidence-first thinking as the rest of the loop but check an agent's claims about
work already done, rather than controlling or measuring the work itself.

## Live evidence-pipeline status

The measurement side of the loop runs continuously against this profile's own public
repositories, not just as a design on paper:

- **[shiki-yusuke.github.io/agent-metrics-harvester](https://shiki-yusuke.github.io/agent-metrics-harvester/)**
  — a live status page with cost, forecast-calibration, attribution, freshness, and
  model-cohort panels, computed from harvested `agent-metrics:v1` markers. The cost
  figures are an **estimated, list-price conversion of measured token usage — not an
  invoiced amount** — and are not a productivity or output measure.
- Ingestion runs on a daily scheduled GitHub Action; the workflow has been green on every
  run for at least the last several days.
- Since 2026-08-22, **every deploy of that status page records its own release evidence**:
  the site ships a `release-manifest.json`, and after the real GitHub Pages deploy the
  workflow reads it back from the live URL, verifies the content digest against the sealed
  bundle, and appends `prepared → deployed → verified` (or `failed`, which is evidence too)
  to an append-only ledger in the repo's `metrics-data` branch. The status page is the first
  deployment the [`release-evidence`](https://github.com/shiki-yusuke/release-evidence)
  machine was exercised on — its contract was frozen only **after** that exercise, which
  caught two contract defects (a missing no-preview-tier topology, and a digest circularity)
  before freezing rather than after.
- The panels are built to say so when they don't have enough to report: cost never folds
  an unpriced/unknown record into the total or rounds it to `$0`, and the freshness panel
  reports explicitly when there is no recent valid event instead of showing stale numbers
  as current.

## Principles

- Verify premises before implementation.
- Bind acceptance criteria to evidence.
- Keep consequential gates explicit for a human reviewer.
- Measure actual agent usage rather than assuming it.
- Make missing or stale coverage visible instead of hiding it.
- Do not fold unpriced or unknown cost into a total, or round it down to `$0`.
- Withhold a headline number when the sample size or coverage is insufficient, rather
  than rendering a confident-looking figure.
- Reject a claim whose declared source has drifted from what's on disk (a commit-hash
  provenance check), rather than trusting the label on it.
- Do not let an evaluator select its own exam.

## Featured projects

| Project | Description |
|---|---|
| [spec-lane](https://github.com/shiki-yusuke/spec-lane) | Local-first delivery workflow for AI-assisted changes, with premise checks, acceptance gates, spec consensus, cost calibration, and optional agent-metrics emission. Actively used to drive its own changes. Published as [`spec-lane`](https://www.npmjs.com/package/spec-lane) on npm. |
| [agent-cost](https://github.com/shiki-yusuke/agent-cost) | Measures token usage and estimates costs from local Claude Code and Codex CLI logs. Now documented as an `evidence-docs` claim corpus (see below). |
| [evidence-docs](https://github.com/shiki-yusuke/evidence-docs) | Turns a change into small, individually-sourced claims instead of one freeform writeup, and validates each claim's provenance hash against real git history. Newest project here; applying it to `agent-cost` surfaced two real, previously-undetected gaps — missing regression tests for two code paths already in the repo (GAP-01, GAP-02 in that repo's [claim corpus](https://github.com/shiki-yusuke/agent-cost/blob/main/docs/claims/gaps.yaml)) — which were closed by two merged PRs adding those tests ([#2](https://github.com/shiki-yusuke/agent-cost/pull/2), [#3](https://github.com/shiki-yusuke/agent-cost/pull/3)). The value isn't the corpus itself; it's that writing it found a real coverage gap and closed it. |
| [agent-metrics-harvester](https://github.com/shiki-yusuke/agent-metrics-harvester) | Reference harvester and store for `agent-metrics:v1` markers, plus a cost-per-merged-PR reporter. Runs on a daily schedule against real repository data (see [status page](https://shiki-yusuke.github.io/agent-metrics-harvester/) above). Public repository, GitHub Action, and CLI source — not distributed as an npm package. |
| [release-evidence](https://github.com/shiki-yusuke/release-evidence) | Deployment state machine that seals a Release Evidence Bundle (source tree digest, review provenance, artifact digests, build pins) before any deploy, promotes only the same digest across environments, and verifies the live site against what was sealed. Implements the frozen [`release-evidence/v0`](https://github.com/shiki-yusuke/ai-agent-skills-playbook/tree/main/contracts/release-evidence/v0) contract; exercised on this profile's own status-page deploys. |
| [evigate](https://github.com/shiki-yusuke/evigate) | Verifies AI coding agents' completion claims against actual execution evidence. Stable, specialized adapter over `acyclic-eval`. |
| [acyclic-eval](https://github.com/shiki-yusuke/acyclic-eval) | Mutation-based evaluation framework designed to avoid circular dependencies between test generation and the judge under evaluation. Published as [`acyclic-eval`](https://www.npmjs.com/package/acyclic-eval) on npm. |
| [ai-agent-skills-playbook](https://github.com/shiki-yusuke/ai-agent-skills-playbook) | Reusable AI-agent skills, guardrails, procedures, and evaluation patterns, including the `agent-metrics:v1` protocol spec, the frozen `release-evidence/v0` deployment-evidence contract, and their conformance fixtures. |
| [spec-impact-analyzer](https://github.com/shiki-yusuke/spec-impact-analyzer) | Case study: designing, blind-replay evaluating (90% recall), and piloting an AI-driven spec impact analysis workflow — a completed write-up, not an ongoing tool. |

## Evidence so far

- `spec-lane` has driven four of its own public changes end to end through the full lane workflow
  (an agent-metrics emitter, a round of dogfood fixes, a measurement-path fix, and a
  message-catalog conformance closure).
- `agent-metrics:v1` has a frozen public contract (`agent-metrics-v1.0.0`) and conformance
  fixtures in `ai-agent-skills-playbook`.
- The emit → GitHub PR comment → harvest → store → idempotent re-fetch path has been exercised
  live on GitHub, and now runs on a daily schedule (see [Live evidence-pipeline status](#live-evidence-pipeline-status)).
- `agent-metrics-report`'s cost-per-merged-PR figure is deliberately withheld when the sample
  size or cost coverage is insufficient, rather than rendered as a confident number.
- The full reference pipeline (emitter → marker → harvester → store → report → status page) is
  public, live-canary verified, and CI-green end to end.
- The `release-evidence/v0` contract was drafted, architect-reviewed, implemented, and only
  **then** frozen — after a real production deploy exercised it end to end. The exercise
  itself caught two contract defects before the freeze, and the live site's manifest digest
  was independently recomputed outside the pipeline and matched the sealed bundle.
- As of `spec-lane` 0.7.0, `lane estimate` records an honest abstention
  (`INSUFFICIENT_POPULATION`, no fabricated number) when its population can't support a
  prediction — and refuses to adopt an abstention as a baseline.
- Writing an `evidence-docs` claim corpus for `agent-cost` surfaced two real gaps — missing
  regression tests for two code paths, not hypothetical ones — that were closed by two merged
  PRs adding those tests; the documentation process itself did useful work, not just the
  resulting docs.

## Published packages

| Package | Install | Purpose |
|---|---|---|
| [`spec-lane`](https://www.npmjs.com/package/spec-lane) | `npm install -g spec-lane` | Delivery workflow CLI for AI-assisted changes |
| [`acyclic-eval`](https://www.npmjs.com/package/acyclic-eval) | `npm install acyclic-eval` | Mutation-based evaluation library and CLI |
| [`evidence-docs`](https://pypi.org/project/evidence-docs/) | `pip install evidence-docs` | Provenance-checked claim corpora for codebases |
| [`coding-agent-cost`](https://pypi.org/project/coding-agent-cost/) | `pip install coding-agent-cost` | Token/cost measurement from local agent logs (CLI: `agent-cost`) |

`coding-agent-cost` is the PyPI distribution name for the `agent-cost` repository (the name
`agent-cost` itself is blocked by PyPI's similarity rule against an unrelated project); the
installed command is still `agent-cost`. `evigate` is a public repository not currently
published to a package registry; install from source per its README.

## Experience

- Frontend: TypeScript, React
- Developer tooling: Node.js, Python, CLI, SQLite
- AI-assisted development: Claude Code, Codex CLI
- Previous backend experience: Ruby, Ruby on Rails

## Links

- [npm](https://www.npmjs.com/~shiki-yusuke)
- [Facebook](https://www.facebook.com/yusuke.shiki.3)

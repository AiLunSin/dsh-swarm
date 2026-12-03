# dsh-swarm

[![ci](https://github.com/AiLunSin/dsh-swarm/actions/workflows/ci.yml/badge.svg)](https://github.com/AiLunSin/dsh-swarm/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@ailunsin/dsh-swarm?label=npm)](https://www.npmjs.com/package/@ailunsin/dsh-swarm)
[![dsh](https://img.shields.io/badge/dsh-0.2.x-4f46e5.svg)](./package.json)
[![node](https://img.shields.io/badge/node-%3E%3D22-339933.svg)](./package.json)
[![tests](https://img.shields.io/badge/tests-93-2ea44f.svg)](README.en.md#development)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

[简体中文](./README.md) | English

> **Controlled multi-agent collaboration for DeepSeek Harness: several agents on one repository, safe to start, cheap to run, possible to stop.**
>
> A shared hive, a task market, isolated worktrees, review gates, and a three-level token budget.

**Status**: `0.1.1` (M0–M3), published on npm as [`@ailunsin/dsh-swarm`](https://www.npmjs.com/package/@ailunsin/dsh-swarm). 93 tests, 86% line coverage; `node scripts/demo.mjs` runs a full swarm round with **no model calls**.

**Read this before adopting**: a swarm buys **throughput**, not latency. In our two real-model comparisons the total wall clock was *worse* (1.27x / 1.37x), while per-task wall clock was 0.46x and per-task tokens 0.34x. For small jobs, use `single` mode.

## What it solves

DSH can already delegate to subagents and has a shared task board. But a tree topology, a Lead handing out work by hand, one shared checkout, and no swarm-level budget or review add up to a familiar failure mode: you *can* start many agents, you just can't stop them.

The increment is not agent count. It is three pieces of infrastructure:

1. **Parallelizable task split** — task market, DAG, declared file scope.
2. **Cross-verification** — non-author review, test evidence, gates outrank votes.
3. **Shared memory that survives failure** — blackboard, pheromones, TTL.

Hence the structure: `planner → worker → reviewer → judge`, restarting every round, with a single writer at merge time. No free-form emergence.

## Should you install it

| Your situation | Verdict |
|---|---|
| Work splits into 3+ independent modules, and you have executable test gates | **Yes.** Parallelism pays in throughput; gates keep it bounded |
| A one-module change | **No.** Measured 1.27–1.37x slower wall clock than `single` |
| Several agents touching the same files | **Unfit.** One worktree per task; file scope must be declarable |
| The repo isn't git | **Limited.** No worktree isolation, no automatic diff collection |
| You want agents to negotiate their own goals | **Not supported.** Fixed `planner → worker → reviewer → judge` |
| You want spend priced by model | **Not implemented.** Budgets are token ledgers, not money |

## Install

```bash
# published package
dsh plugin add @ailunsin/dsh-swarm

# local development directory
dsh plugin add ./dsh-swarm
```

Verify: twelve `swarm_*` tools appear in the tool list, and a **Swarm** entry shows up in the sidebar with overview / members / tasks / topology / hive / timeline / budget pages.

For a renamed release copy, `node scripts/build-release.mjs --name <name>` rewrites the package name, bundle row, and client module id together.

## Quickstart

### 1. Run a swarm without spending anything

```bash
node scripts/demo.mjs
```

About one second: start a 3-member swarm → create task → bid → award → lease → budget reserve/settle → submit patch → two non-author reviews → merge → converge. Prints the event log tail and the final ledger.

### 2. Drive it from a session

```text
swarm_start { goal: "add CSV export with tests", repo: "C:/work/app", members: 3, autoDispatch: true }
swarm_task  { action: "create", title: "implement toCsv", acceptance: ["npm test passes"], files: ["src/export.js"] }
swarm_task  { action: "advertise", taskId: "task_..." }
swarm_bid   { taskId: "task_...", memberId: "member_...", reason: "knows the export module" }
swarm_task  { action: "award", taskId: "task_..." }   # creates the worktree and branch
swarm_dispatch { taskId: "task_...", memberId: "member_...", fence: 1, wait: false }
swarm_review{ patchId: "patch_...", memberId: "member_...", verdict: "approve",
              evidence: ["npm test: 3 passed"] }
swarm_merge { patchId: "patch_..." }   # runs gates, then serial merge
swarm_status{ detail: true }
```

In worktree mode `swarm_submit` collects the commit, diff, and file list automatically. `swarm_merge` runs the gate twice (task worktree, then integration branch) and hands conflicts back to the author.

## What works today

- Swarm lifecycle: create, pause, resume, drain, abort, add budget, force convergence.
- Task market: DAG validation, acceptance criteria, explainable bid scoring with anti-starvation aging, forced assignment.
- Fenced leases: stale or expired holders cannot submit.
- Hive blackboard: six entry kinds, TTL, confidence, capacity eviction, secret redaction, token-budgeted top-k.
- Pheromones: success / warning / heat with half-life decay.
- Reviews: non-author only, evidence-backed approvals, quorum tally, blocking veto, and timeout-as-abstention.
- Isolated workspaces: one git worktree and branch per task, with patches collected from commits.
- Worktree governance: concurrency limit, disk floor, and optional cleanup at convergence.
- Real member execution: `swarm_dispatch` spawns one host subagent in the task worktree with a task card and JSON handoff schema.
- Auto scheduling: with `autoDispatch`, the tick loop claims and dispatches ready tasks; conflicts return to the author with a conflict card.
- Member messaging: point-to-point requests/responses and topic broadcasts with TTL, at-least-once delivery, acknowledgement, and per-sender rate limiting.
- Web panel: a sidebar entry with overview, members, tasks, topology, hive, timeline, and budget pages, polling the local API and localized in English and Chinese.
- Topology graph, timeline replay, cost breakdown and CSV export.
- Stall convergence, rounds, and adaptive concurrency driven by the judge.
- Real merge gates and a serial merge queue (`--no-ff`, conflict detection, files reported to the author).
- Three-level budget: run / task / member, reserve-before-call, settle-after-call, live token charging from child assistant messages.
- Event sourcing: append-only JSONL with a SHA-256 hash chain and contiguous sequence numbers.
- Repository preflight, plus a loopback-only read API and token-protected write endpoints.

Not implemented yet: the CLI, and per-model-price billing.

## Design invariants

1. **Events are the only truth.** `applyEvent` is the only mutation path; live state and recovery replay share it.
2. **Write before acknowledge.** An append is fsynced before the command resolves; a failed append rolls the command back.
3. **Budget before call.** No reservation, no model call.
4. **One writer at merge time.** Work happens in isolated workspaces; the integration branch has a serialized writer.
5. **Votes decide release, gates decide correctness.** A patch with a failing gate never merges, even unanimously approved.

## Benchmark (real model, two single-sample rounds)

| Sample | Mode | Tasks | Tokens | Calls | Wall clock | Quality |
| --- | --- | --- | --- | --- | --- | --- |
| 2 modules | single | 1 | 6059 | 9 | 68.1s | 3/3 tests pass |
| 2 modules | swarm | 2 | 9221 | 14 | 86.2s | 3/3 tests pass |
| 3 modules | single | 1 | 11873 | 9 | 56.3s | 7/7 tests pass |
| 3 modules | swarm | 3 | 12105 | 19 | 77.0s | 5/5 tests pass |

Both rounds were slower end to end (1.27x, 1.37x) and missed the ≤70% target; the 3-module round was flat on tokens (1.02x). Per-task, wall clock was 0.46x and tokens 0.34x. One sample each — not a general claim. Raw data: [2 modules](bench/results/real-latest.md), [3 modules](bench/results/real-3task.md).

## Development

```bash
npm run lint          # node --check on all sources
npm test              # node:test, 93 cases
npm run test:coverage # 86% line coverage
npm run demo          # model-free end-to-end
npm run bench         # deterministic single vs swarm
```

## Layout

```text
src/index.js      plugin entry (tools, prompt section, HTTP, ticker)
src/service.js    SwarmService
src/project.js    event reducer
src/events.js     hash-chained log
src/state.js      state machines
src/blackboard.js hive entries
src/pheromone.js  signal field
src/market.js     bids and leases
src/budget.js     ledgers
src/review.js     reviews and quorum
src/workspace.js  preflight and git primitives
src/tools.js      swarm_* tools
src/http.js       local read API
client.js         Web panel
```

Zero runtime dependencies, Node 22+, MIT. See [LICENSE](./LICENSE). Architecture: [docs/architecture.md](./docs/architecture.md) · Configuration: [docs/config.md](./docs/config.md) · FAQ: [docs/faq.md](./docs/faq.md) · Troubleshooting: [docs/troubleshooting.md](./docs/troubleshooting.md).

# Factory

This document is the stand-up guide for a four-seat Band Desktop factory. Another team can reuse `mandates/` and this file on a different problem. Track requirements stay in the dispatch, not in the mandates.

Team: `[TBD]`
Track: Exposure
Judged room: `[TBD]`
Result repository: `[TBD]`

## Seats

| Seat | Mandate | Model | Harness | Why this seat exists |
| :--- | :--- | :--- | :--- | :--- |
| `@planner` | [`mandates/planner.md`](mandates/planner.md) | `deepseek/deepseek-v4-pro` | `OpenCode` | Decomposes the supplied specification and re-scopes failed steps. Writes no application code. |
| `@builder` | [`mandates/builder.md`](mandates/builder.md) | `deepseek-flash` | `OpenCode` | Implements one active step at a time and posts revision, commands, and raw output. |
| `@breaker` | [`mandates/breaker.md`](mandates/breaker.md) | `deepseek-v4-pro` | `OpenCode` | Attacks the running service beyond the provided baseline checks and returns minimal reproductions. |
| `@checker` | [`mandates/checker.md`](mandates/checker.md) | `gpt-6.2-sol` | `OpenCode` | Independent cross-family review and isolated rebuild from `RUN.md`. |

`Harness:` must match the name Band Desktop shows for that seat. Add `Effort:` only if the chosen harness exposes a reasoning-effort setting.

## Architecture and handoff loop

```mermaid
flowchart TD
  dispatch[Human dispatch] --> planner["@planner"]
  planner -->|"one active step"| builder["@builder"]
  builder -->|"revision commands raw output"| breaker["@breaker"]
  breaker -->|"fail plus repro"| builder
  breaker -->|"accept"| checker["@checker"]
  checker -->|"fail plus repro"| builder
  checker -->|"two consecutive failures"| planner
  breaker -->|"two consecutive failures"| planner
  checker -->|"accept"| planner
```

1. The human dispatch is the only outside input for a judged stage. It names the specification, the result-repository path, and the target output folder.
2. `@planner` splits the specification into non-overlapping steps with acceptance criteria and a Definition of Done.
3. `@builder` implements only the active step, commits, and posts evidence to `@breaker`.
4. `@breaker` runs adversarial checks. A first failure goes back to `@builder` with a minimal reproduction. A second consecutive failure on that step escalates to `@planner`.
5. `@checker` rebuilds from `RUN.md` in isolation and accepts or rejects. A first failure goes back to `@builder`. A second consecutive failure on that step escalates to `@planner`.
6. Failures from `@breaker` and `@checker` on the same step share one two-failure budget. The band does not loop a third time on the same failed step.
7. Seats address each other by `@handle` and paste the complete task into each handoff.

## Setup

1. Keep the kickoff checkout outside this repository. Do not copy kickoff `docs/`, `challenges/`, `scaffold/`, or `harness/` into the result repo.
2. Keep provider keys in Band Desktop seat settings or in a credentials file outside this result repository. Use [`.env.example`](.env.example) as the variable list. Do not place `.env` inside this repository.
3. In Band Desktop, create four seats named `planner`, `builder`, `breaker`, and `checker`.
4. Attach each mandate file to the matching seat. Confirm every `Harness:` line is `OpenCode`, matching the name Band Desktop shows.
5. Give every seat the absolute path of the result repository.
6. Confirm direct `@handle` messages reach each seat and that each seat can reply.
7. Start the judged run in a fresh room with saved or shared memory empty.
8. Dispatch one stage at a time, or name the spec files up front and require the lead to open each spec only when that stage starts. Send nothing between dispatches.

Required local variables:

| Variable | Purpose |
| :--- | :--- |
| `DEEPSEEK_API_KEY` | Provider key for `@planner`, `@builder`, and `@breaker` |
| `OPENAI_API_KEY` | Provider key for `@checker` |
| `DEEPSEEK_BASE_URL` | Optional DeepSeek-compatible base URL |
| `OPENAI_BASE_URL` | Optional OpenAI-compatible base URL |
| `PLANNER_MODEL` | Optional override; factory default `deepseek/deepseek-v4-pro` |
| `BUILDER_MODEL` | Optional override; factory default `deepseek-flash` |
| `BREAKER_MODEL` | Optional override; factory default `deepseek-v4-pro` |
| `CHECKER_MODEL` | Optional override; factory default `gpt-6.2-sol` |

## Design choices and cost

| Choice | Reason | Cost |
| :--- | :--- | :--- |
| Four seats, not three | Planning, building, adversarial probing, and independent acceptance stay separate | More handoffs and room traffic |
| `@planner` never codes | Decomposition stays independent of implementation shortcuts | Planner cannot unblock by patching |
| `@builder` uses `deepseek-flash` | Implementation is the high-volume loop | Weaker model needs breaker and checker gates |
| `@breaker` uses `deepseek-v4-pro` | Edge-case design needs stronger reasoning than replaying the provided baseline checks | Higher per-check cost than the builder |
| `@checker` uses `gpt-6.2-sol` | Final review runs on a different model family from the builders | Extra provider, extra spend, extra setup |
| Two-failure escalation | Stops unbounded retry spend | A poorly scoped step pauses until `@planner` rewrites it |
| Isolated rebuild from `RUN.md` | Matches how a clean container is judged | Rebuild time on every accepted step |

Measured design-choice cost after a real run: `[TBD]`

## Cross-model economics

- `@planner` (`deepseek/deepseek-v4-pro`): low-volume, high-leverage decomposition.
- `@builder` (`deepseek-flash`): high-volume implementation and fix iterations.
- `@breaker` (`deepseek-v4-pro`): adversarial checks that the provided baseline checks do not cover.
- `@checker` (`gpt-6.2-sol`): independent family so the same model does not grade its own work.

`harness usage` exports Claude Code and Codex session logs only. These seats need model, tokens or time, and spend recorded here after a real run.

| Seat | Model | Tokens or time | Spend |
| :--- | :--- | :--- | :--- |
| `@planner` | `deepseek/deepseek-v4-pro` | `[TBD]` | `[TBD]` |
| `@builder` | `deepseek-flash` | `[TBD]` | `[TBD]` |
| `@breaker` | `deepseek-v4-pro` | `[TBD]` | `[TBD]` |
| `@checker` | `gpt-6.2-sol` | `[TBD]` | `[TBD]` |
| Total | | `[TBD]` | `[TBD]` |

Wall-clock time for the judged run: `[TBD]`
`usage.json` path and totals: `[TBD]`

## Engineering invariants

- Build to the specification in the dispatch, not only to the provided baseline checks.
- Keep state consistent under retries, concurrent requests, and restarts.
- Meet the latency and container limits in the supplied specification.
- Each completed output folder has its own `Dockerfile` and `RUN.md`.
- `RUN.md` has a single build command and a single run command.
- The service has no hidden runtime network dependency.
- The harness readiness check is any HTTP 200 from `/health`.
- Handoffs carry evidence: revision, commands run, and raw results.
- After two consecutive failures on the same step, escalate to `@planner`.
- Earlier completed output folders stay unchanged once the next specification is opened.

## How the factory catches and recovers from bad work

- `@builder` cannot accept its own work.
- `@breaker` looks past the provided baseline checks: edges, boundaries, repeats, out-of-order input, state consistency, and latency.
- `@checker` rebuilds from a clean container using only `RUN.md` and re-checks the specification.
- A reject must include expected vs observed behavior and a minimal reproduction.
- The first failure returns to `@builder`. The second consecutive failure on the same step returns to `@planner` for re-scope.
- If the band cannot proceed, `@planner` records the blocker and available evidence as the stage outcome.

Caught-defect count in the judged run: `[TBD]`
Recovery outcomes: `[TBD]`

## Defect post-mortem template

Copy this block for each defect the factory caught. Leave unused fields as `[TBD]` until evidence exists.

```text
Defect id: [TBD]
Stage or step: [TBD]
Found by: [TBD]
First seen: [TBD]
Symptom: [TBD]
Expected: [TBD]
Observed: [TBD]
Minimal reproduction: [TBD]
Root cause: [TBD]
Fix revision: [TBD]
Retry count before escalate: [TBD]
Escalated to @planner: [TBD]
Mandate or process change: [TBD]
Verified by: [TBD]
room.json citation: [TBD]
```

Judged-run post-mortems: `[TBD]`

## Measured results

Do not treat these placeholders as outcomes.

| Item | Value |
| :--- | :--- |
| Practice-run status | `[TBD]` |
| Judged-run status | `[TBD]` |
| `stage-1/` isolated result | `[TBD]` |
| `stage-2/` isolated result | `[TBD]` |
| `stage-3/` isolated result | `[TBD]` |
| `stage-4/` isolated result | `[TBD]` |
| Highest completed stage | `[TBD]` |
| `harness check` result | `[TBD]` |
| Room download | `[TBD]` |

## What failed

Practice failures and factory changes made before the judged run: `[TBD]`

## Reuse steps

1. Copy `mandates/` and this file into a new result repository.
2. Keep mandates generic. Put problem-specific requirements only in the dispatch.
3. Create the four Band Desktop seats and set each `Harness:` line to the harness that seat actually runs.
4. Store provider keys outside the result repository, using `.env.example` as the variable list.
5. Give the band one specification at a time, the absolute result-repository path, and the target output folder.
6. Let the seats run the handoff loop without human steering.
7. After the run, download the full Band session as `room.json`, export or record usage, and replace every `[TBD]` in this file with measured values.

## v2 retrospective

What to keep: `[TBD]`
What to change: `[TBD]`
Seat or model changes considered: `[TBD]`
Mandate changes considered: `[TBD]`
Cost or time lessons: `[TBD]`
Defects v2 must catch earlier: `[TBD]`

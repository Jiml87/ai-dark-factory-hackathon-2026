# Dark Factory

Team: `[TBD]`
Track: Exposure

This repository is the submission for Starfield x BAND: Dark Factory. It holds the factory definition, the room log, usage evidence, and the stage services the Band Desktop band produces.

## How to read this repository

| Path | What it is |
| :--- | :--- |
| [`FACTORY.md`](FACTORY.md) | Seats, setup, design choices, costs, failure handling, and reuse steps |
| [`mandates/`](mandates/) | One generic mandate per seat: `planner`, `builder`, `breaker`, `checker` |
| `room.json` | Full Band session download after the judged run |
| `usage.json` | Token usage export when the harness can read the seat logs |
| `stage-1/` … | Completed stage services produced only by the band. Absent until a stage is finished |

Cursor stood up the factory files. The Band Desktop band builds every `stage-*/` service.

## Engineering Discipline (Not Vibe-Coding)

This repository is built as a **deterministic, bounded multi-agent factory**, not an ad-hoc prompt session.

* **Strict isolation boundary:** Factory setup (`mandates/`, docs) is developed under `.cursor/rules/dark-factory-hackathon.mdc`, which keeps Exposure specs and sample tests closed so mandates stay generic. Application code in `stage-*/` is produced by the Band Desktop band in a fresh room. The full session download is saved as `room.json` after that run.
* **Cross-family verification:** `@builder` never grades its own work. `@breaker` probes edge cases and the latency limits in the supplied specification. `@checker` rebuilds the service from `RUN.md` on an independent model family.
* **Bounded recovery loop:** Two consecutive failures on the same step escalate back to `@planner` for re-scoping.

### Cross-Model Unit Economics

| Seat | Model | Role & Rationale |
| :--- | :--- | :--- |
| `@planner` | `deepseek/deepseek-v4-pro` | Low-volume, high-leverage decomposition and acceptance criteria |
| `@builder` | `deepseek-flash` | High-volume, cost-efficient implementation and iteration |
| `@breaker` | `deepseek-v4-pro` | Adversarial edge-case, state-consistency, and latency testing |
| `@checker` | `gpt-6.2-sol` | Independent model family for final spec compliance and isolated build review |

Token counts, model spend, and `usage.json` totals are recorded in [`FACTORY.md`](./FACTORY.md) after a real run. Missing values stay `[TBD]`.

### Stage Status

| Stage | Status | Isolated Verification |
| :--- | :--- | :--- |
| `stage-1/` | `[TBD]` | `[TBD]` |
| `stage-2/` | `[TBD]` | `[TBD]` |
| `stage-3/` | `[TBD]` | `[TBD]` |
| `stage-4/` | `[TBD]` | `[TBD]` |

Completed stage folders are added only after the band finishes them. Placeholder folders are omitted.

## Engineering Discipline (Not Vibe-Coding)

This repository is built as a **deterministic, bounded multi-agent factory**, not an ad-hoc prompt session.

* **Strict isolation boundary:** Factory setup (`mandates/`, docs) was developed under `.cursor/rules/dark-factory-hackathon.mdc`, blocking access to Exposure specs and sample tests to guarantee zero domain leakage. All application code in `stage-*/` was produced autonomously inside a fresh **BAND Desktop** room (`room.json`) with zero manual edits.
* **Cross-family verification:** `@builder` never grades its own work. `@breaker` actively probes edge cases and latency budgets (under the 1s limit), while `@checker` runs an isolated container rebuild on an **independent model family**.
* **Bounded recovery loop:** Two consecutive failures on the same step escalate back to `@planner` for re-scoping instead of burning tokens in blind retries.

### Cross-Model Unit Economics

| Seat | Model | Role & Rationale |
| :--- | :--- | :--- |
| `@planner` | `deepseek-v4-pro` | Low-volume, high-leverage decomposition and acceptance criteria |
| `@builder` | `deepseek-flash` | High-volume, cost-efficient implementation and iteration |
| `@breaker` | `deepseek-v4-pro` | Adversarial edge-case, state-consistency, and latency testing |
| `@checker` | `gpt-6.2-sol` | Independent model family for final spec compliance and isolated build review |

Full token counts, cache-hit rates, off-peak pricing, and manual DeepSeek API spend (alongside `usage.json`) are reported in [`FACTORY.md`](./FACTORY.md).

### Stage Status (Verified Snapshot)

| Stage | Status | Isolated Verification |
| :--- | :--- | :--- |
| `stage-1/` | `[Complete / In progress]` | `python -m harness run --track exposure --repo <repo> --stage 1 --mode isolated --out <new-dir>` → `[PASS / pending]` |
| `stage-2/` | `[Complete / Not attempted]` | `[PASS / —]` |
| `stage-3/` | `[Complete / Not attempted]` | `[PASS / —]` |
| `stage-4/` | `[Complete / Not attempted]` | `[PASS / —]` |

*Only verified, self-contained stages are shipped. No placeholder folders or hand-patched code.*

# JEV Decision System — Overview & Usage

**JEV** (`typesafe/jev-1.13` via OpenRouter `POST https://openrouter.ai/api/alpha/decisions`) is DSRV's structured advisory and check-ordering harness. It **never** replaces Saito QA or Ted's merge authority.

## Architecture & Graduation Ladder
- **Repository:** `/home/tedan/repos/jev-decision-harness` (`JEV.md`, `jev_harness/batch.py`, `117/117` pytest passing)
- **Shadow Runner:** `/home/tedan/.openclaw/workspace/scripts/heartbeat_jev_shadow.py` (`63/63` pytest passing)
- **Ladder (`noah/plans/jev-graduation-plan-20261118.md`):**
  - **Rung 0:** Frozen synthetic cases
  - **Rung 1:** PR metadata shadow (`dsrv-platform-eci` PR #996 merged)
  - **Rung 2:** Assist (Noah sees suggestion, free to override)
  - **Rung 3:** Check ordering (cheapest-first, never skips gates)

## High-Volume $50 Throughput Pilot (`TM-112826-001`)
- **Disposition (2026-11-28):** Keep the `$50.00` lifetime OpenRouter `jev-pilot` ceiling; `heartbeat_jev_shadow.py` `MAX_USD_PER_DAY` raised from `$0.50` to `$50.00` so live runs are not throttled below the pilot key's cap.
- **Batch Execution:**
  ```bash
  /home/tedan/repos/jev-decision-harness/.venv/bin/python -m jev_harness.batch <manifest.json> --root <dir> [--live]
  ```
- **Heartbeat Shadow Logs:** `/home/tedan/.openclaw/workspace/workflow-ledger/jev-pilot/heartbeat-shadow/decisions.jsonl` & `key-metadata.jsonl`.

# DSRV System Verticals & Control Plane Overview

High-level, maintainable map of DSRV's operational verticals, schedules, owners, and source-of-truth paths.

```mermaid
flowchart TB
    OC["OpenClaw Heartbeat (:27/:57)<br/>& 62/65 Scheduled Crons"] --> T["Ticket & Ledger Spine<br/>workflow-ledger + local-hq.sqlite"]
    OC --> JEV["JEV Advisory & Batch Harness<br/>jev-decision-harness ($50 pilot)"]
    OC --> INV["Inverse / D1 Composability<br/>cron_effect_log + content-queue"]
    H["Helix Research + Pharma RAG"] --> SH["Shakespeare Content Pipeline"]
    R["Reviews & QA Gates<br/>Saito QA, Tachikoma, Hublo, Paladin"] --> LHQ["Local HQ (:3002)<br/>& Product Repos"]
    G["Graphify (.agents/graph/)"] --> LHQ
    LF["Langfuse v4/v5 OTel Telemetry"] --> R
```

## Core Verticals

| # | Vertical | Owner / Lane | Canonical Paths & Cadence | Current State |
|---|---|---|---|---|
| 1 | **Graph System (Graphify)** | Noah / Auto-refresh | `graphifyy` v0.8.13; `.agents/graph/` in `DSRV-Pharma-landing`, `dsrv-platform`, `dsrv-platform-eci`, `dsrv-org-profile/graphify-pilot/` | Active code-navigation aid (non-authoritative); daily staleness gate on `dsrv-platform`. |
| 2 | **JEV Decision System** | Noah / Ted | `/home/tedan/repos/jev-decision-harness` (`JEV.md`, `jev_harness/batch.py`), `scripts/heartbeat_jev_shadow.py` | See [JEV-README.md](./JEV-README.md). PRs #1, #2, #3, #993 merged; `$50` lifetime pilot cap active (`TM-112826-001`). |
| 3 | **OpenClaw Heartbeat & Ticket Movement** | TheMajor (`main`) | `scripts/heartbeat_orchestration_preflight.py` (`27,57 * * * *` ET), `HEARTBEAT-PROTOCOL.md`, `scripts/heartbeat_work_moved.py` | Deterministic selector owns dispatch; movement logged to `workflow-ledger/heartbeat-work-moved/runs.jsonl`. |
| 4 | **Reviews & QA Gates** | Saito QA, Tachikoma, Hublo, Paladin | `workflow-ledger/qa-receipts/`, `tachikoma/JOB-PROFILE.md`, `~/.hermes/profiles/hublo/`, `~/.hermes/profiles/paladin/` | Exact-head Saito `PASS` required for `dsrv-platform` / `DSRV-Pharma-landing`; Noah/Saito + CI for `dsrv-platform-eci`. |
| 5 | **Inverse System (D1 Composability)** | TheMajor / Saito | `COMPOSABILITY.md`, `scripts/cron_effect_log.py` (`*/30 * * * *` ET), `shared-context/content-queue.md` | Every cron/config mutation declares an explicit `--inverse` (never auto-applied); 731+ logged effects. |
| 6 | **Cron Jobs (OpenClaw + Hermes)** | TheMajor, Helix, Shakespeare, Noah, Saito, Paladin | OpenClaw `~/.openclaw/cron/registry.json` (62/65 enabled), Hermes `~/.hermes/cron/jobs.json` (26/27), Paladin (12/12) | Covers `:27/:57` preflight, Helix 10:30 AM pharma scans, Shakespeare 4 AM writer, Paladin security/drift/Langfuse. |
| 7 | **Local HQ** | Noah / Operator | `dsrv-platform` `/local/mission-control` (`127.0.0.1:3002`, `local-hq.service`), `workflow-ledger/local-hq.sqlite` (ADR-002) | Canonical local work-order, receipt, and telemetry cockpit; `WorkOrderDetailPanel` enforces `"merged, QA unresolved"` guard. |

## Additional Recommended Verticals

| # | Vertical | Owner / Lane | Canonical Paths & Cadence | Why Included |
|---|---|---|---|---|
| 8 | **Stability ECI (`dsrv-platform-eci`)** | Noah / CC | `/home/tedan/repos/dsrv-platform-eci`, `stability-guardrail-watch` (`*/15 * * * *` ET) | Flagship pharma stability product surface (OOS/OOT, shelf-life, study health). |
| 9 | **Observability & Eval Telemetry (Langfuse)** | Saito / Paladin | `services/langfuse/SDD-LANGFUSE-V4-OTEL.md`, `dsrv-platform` `@langfuse/otel` `5.13.0`, Paladin `Langfuse Health` | Migrated off retired v3 `/api/public/ingestion` to OTLP `/api/public/otel/v1/traces`, `/api/public/scores`, and `/api/public/v2/observations`. |
| 10 | **Pharma RAG & Helix Research** | Helix / Gemma | `/home/tedan/.openclaw/workspace/pharma-rag/`, `helix/research/`, Sunday `7:45`/`9:15 AM` ET crons | Loopback primary-source FDA/CFR/ICH RAG (zero agent-authored corpus text) feeding Helix & Shakespeare. |
| 11 | **Security, Drift & Repo Hygiene** | Paladin / Noah | Paladin `Morning Security`, `Repo Monitor`, `Drift Watch`; OpenClaw `noah-repo-hygiene-bookends` (`20:47` ET) | Guards worktree cleanliness, dependency advisories, Windows/WSL drift, and token/cost budgets. |

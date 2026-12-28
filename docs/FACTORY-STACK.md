# DSRV Governed AI Factory Stack

High-level public overview of how DSRV coordinates AI-assisted software engineering with policy inheritance, isolated execution, independent verification, and human-owned release gates.

## 2-Minute Overview Video

[![Watch the DSRV Factory Stack 2-Minute Overview](../assets/video/dsrv-factory-stack-poster.png)](https://github.com/DSRV-Management/.github/blob/main/assets/video/dsrv-factory-stack-overview-1080p.mp4)

- **Watch / Download (1080p MP4, 2m 02s, with narration and audio):** [dsrv-factory-stack-overview-1080p.mp4](../assets/video/dsrv-factory-stack-overview-1080p.mp4)

### Chapters

| Timestamp | Chapter | Summary |
|---|---|---|
| `0:00` | **Everyone has AI agents. Almost nobody has a factory.** | Why unmanaged autonomous bots suffer policy drift, shared-state collisions, and self-graded "done" claims. |
| `0:18` | **Pillar 1 - The Policy-to-SOP Cascade** | Four-tier inheritance (`L0 Core Policy -> L1 Master SOP -> L2 Department SOPs -> L3 Role Cards`) pinned with SHA-256 digests so downstream drift flags automatically. |
| `0:41` | **Pillar 2 - Documentation-First Delivery** | Every change moves from `PRD -> SDD -> ADR -> Work Order` into isolated branches using RED-first tests before touching source code. |
| `1:03` | **Pillar 3 - Independent Adversarial QA & Risk Audit** | Builders never grade their own homework: exact-commit QA plus high-blast-radius security review, backed by an automatic two-failure rework cap. |
| `1:24` | **Pillar 4 - Local HQ Operator Cockpit** | Separates ticket intent, worker output, QA verdict, and live deployment truth in one view, with explicit human approval guarding every merge and release. |
| `1:45` | **Governed by Humans** | Documented before code, verified at exact commits, and human-governed from intake to production. |

## Core Guarantees

- **No silent policy drift:** Downstream department procedures carry cryptographic parent digests and surface staleness automatically when governance updates.
- **No live-checkout edits:** Builds run in isolated worktrees with reproducible failing-first tests.
- **No self-certified merges:** Independent QA and risk review evaluate immutable commits; human owners retain final merge, migration, and deployment authority.

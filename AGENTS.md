# AGENTS.md — dsrv-org-profile

DSRV organization profile repository. Holds the enterprise-wide README and org-level context documents visible on the DSRV GitHub organization page.

## Repo purpose

This is a doc-only repo. Its primary artifact is the organization profile README displayed on the DSRV GitHub org page. It also holds graphify graph data generated from org-level analysis.

## Contents

| Path | Purpose |
|---|---|
| `profile/README.md` | Organization profile README — shown on the DSRV GitHub org page |
| `graphify-out/` | Graphify knowledge graph output (generated, not hand-edited) |
| `graphify-pilot/` | Graphify pilot run artifacts |

## Run / test

No build step. Doc-only repo.

Validate markdown if `markdownlint` is available:

```bash
markdownlint *.md profile/*.md
```

No CI required for doc-only changes.

## Conventions

- Keep org-level context high-level. This is a public-facing artifact.
- Repo-specific agent guides belong in their own repos (`AGENTS.md` per repo), not here.
- Graphify output directories are generated artifacts — do not hand-edit them.
- Do not add build tooling or package files to this repo.

## Commit format

```
Noah: [task] [sha]
```

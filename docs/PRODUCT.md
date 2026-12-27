Last checked: 2026-12-27.

# Product: the DSRV organization profile

`AGENTS.md` governs work in this repo. This page explains what the repo is for and does not replace it.

## What this is

A public, documentation-only repo. Its main file is `profile/README.md`, which GitHub shows on the DSRV-Management organization page (`AGENTS.md`, "Repo purpose"). There is no application, build step or package file here.

## Who reads it

- Visitors to the organization page, who see `profile/README.md`.
- People and coding agents who open this repo and follow `AGENTS.md`.

## The job it does

Tell a visitor what DSRV builds and how its work is reviewed. `profile/README.md` covers the mission, core platforms, engineering workflow, repository governance, security principles and the enterprise owner. The root `README.md` repeats the platform list.

## Principles

1. **Write for a stranger.** `AGENTS.md` calls this "a public-facing artifact" and asks for high-level context. This rules out internal operating detail and running status. The high-level rule in `AGENTS.md` governs all text here.
2. **Keep repo guidance in its own repo.** `AGENTS.md` says repo-specific agent guides do not belong here. This rules out setup steps and rules for one product.
3. **Keep people accountable.** `profile/README.md` says production-impacting decisions remain human-owned. This rules out text that says an agent approves or releases work.
4. **Describe the aim, not a credential.** `profile/README.md` speaks of a "quality and compliance mindset". It claims no certification or approval. This rules out adding such a claim.
5. **Stay documentation only.** `AGENTS.md` bars build tooling and package files. This rules out a site generator or scripts.

## What it is not

- Not a product, a status page or a runbook.
- Not the rulebook for every DSRV repo. `profile/README.md` states shared principles, but nothing in this repo enforces them elsewhere.
- Not a home for generated graph output. `.gitignore` excludes `graphify-out/` and `graphify-pilot/`.

## Status

Public. The profile text dates from 2026-06-10 (git history).

## Where the files disagree

- `AGENTS.md` lists `graphify-out/` and `graphify-pilot/` as contents. Neither is tracked, and `.gitignore` excludes both.
- `AGENTS.md` and `CHANGELOG.md` call the repo `dsrv-org-profile`. Its GitHub name is `.github`.
- `profile/README.md` says "DSRV Stability / ECI". The root `README.md` says "DSRV Stability".
- `CHANGELOG.md` says it records all notable changes, but lists only the first commit.

## Open questions

- Who is the profile mainly for: customers, partners, or people joining the work?
- Should the platform list live in one file? It is now kept by hand in both READMEs.
- Who reviews the profile for accuracy, and how often?

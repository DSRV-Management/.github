Last checked: 2026-12-27.

# Security policy

This file lives in the public `DSRV-Management/.github` repo. GitHub may also show it for other DSRV-Management repos that have no security policy of their own. If a repo has its own policy, follow that one.

## Reporting a problem

- Do not post the details in a public issue, pull request, discussion or comment.
- Do not include passwords, keys, personal data or customer records in any report.
- **Email [tdesravi@gmail.com](mailto:tdesravi@gmail.com?subject=SECURITY%20REPORT%3A%20) with the subject line `SECURITY REPORT: <repo name>`.** Example: `SECURITY REPORT: .github`. The subject line is how reports are found, so please use it exactly.

A useful report gives:

- the repo, and the file, page or version affected;
- the steps to reproduce it, using test data only;
- what someone could do with it;
- whether you think it is already being used or is public.

Do not open data that is not yours, change or delete anything, or disrupt a service to prove a point.

This policy promises no response time, reward or list of supported versions. None has been set.

# Threat model for the public profile repo

This part covers only `DSRV-Management/.github`. It does not describe the security of any other repo. The repo holds Markdown and a `.gitignore`. It has no application code, workflow files or package files.

## What is worth protecting

- **The organization's voice.** Visitors take `profile/README.md` as DSRV speaking.
- **This policy.** A false contact here could send vulnerability reports to an attacker.
- **What stays private.** Anything pushed here is public.

## Trust boundaries

- **Private work to public text.** Crossed each time someone writes here about DSRV's work.
- **Proposed change to `main`.** Accepted text becomes the public profile or policy.
- **This repo to other repos.** GitHub can show this policy outside this repo.
- **Text to coding agents.** Agents may read `AGENTS.md` as instructions.

## Threats and controls

| Threat | Control today | Kind |
|---|---|---|
| Someone publishes internal detail | `AGENTS.md`: keep context high-level because it is public-facing | Written rule |
| Someone commits a secret | `profile/README.md`: no secrets in code, tickets, comments or agent-visible logs | Written rule |
| Generated graph output is committed | `.gitignore` excludes both output directories | Enforced in code for ordinary adds; a forced add bypasses it |
| Someone changes the profile or contact to mislead readers | `profile/README.md`: pull request review and human approval | Written rule |
| A change plants instructions for agents | `profile/README.md`: agent work stays inspectable and human-approved | Written rule |
| A link leads to a harmful or taken-over site | No control in these files | Not found |

This table covers only what the files in this repo say or do. Repository settings are outside its scope.

Deleting a line does not make it private again. Git history, forks and copies can keep it. Replace an exposed secret first, then clean up the text.

## What a change must never do

- Add a secret, personal data, a customer name or a person's private contact detail. The reporting address above is the one approved exception.
- Add internal operating detail, such as paths, hosts or schedules.
- Describe an unfixed weakness in any DSRV system.
- Add or change a reporting contact without the organization owner's confirmation.
- Claim a certification, approval or compliance status.
- Tell reporters to send details through a public channel.

## What to check before merging

- Read the full diff as a stranger would. Ask what it reveals.
- Search the diff for keys, email addresses, IP addresses and home-directory paths.
- Open each new link while signed out and confirm who owns the destination.
- If the reporting section changed, send a test message and confirm the right person received it.
- If `AGENTS.md` changed, read it as an instruction an agent will follow.

## Open questions

- Which repos will show this policy?
- How soon should a reporter expect a reply?

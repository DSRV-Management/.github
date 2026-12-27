Last checked: 2026-12-27.

# Design: a file interface, read on GitHub

This repo has no screen of its own. It holds Markdown, and GitHub controls the layout, color and type. The design is which file appears where, and how the text reads. `AGENTS.md` governs conventions.

## File contract

| Path | Role |
|---|---|
| `profile/README.md` | Shown on the organization page. Moving or renaming it removes it from that page. |
| `README.md` | Shown when someone opens this repo. |
| `AGENTS.md` | Rules for people and agents changing this repo. |
| `CHANGELOG.md` | Change history. |
| `docs/SECURITY.md` | Security policy here. GitHub can also show it for organization repos that have no policy of their own. |

`docs/SECURITY.md` therefore has readers who have never seen this repo. It must make sense without the other files.

## Writing and layout principles

1. **Headings carry the page.** `profile/README.md` uses one `#` title, `##` sections and `###` for each platform. Do not skip levels. Screen readers use them to move around.
2. **Short lists over long paragraphs.** The profile gives each platform a short description, and two of the three also have a short list. Keep new platforms in that shape.
3. **Plain Markdown on the profile.** `profile/README.md` has no images, badges, HTML or scripts. This keeps it simple to read and avoids loading outside content.
4. **Say what a thing does.** Platform entries name functions such as "Import review and signoff". Avoid claims a reader cannot check.
5. **Expand short forms for outsiders.** Visitors may not know the industry or product terms. New text should spell out a term at first use.
6. **Use links that work from the profile.** The organization page is not this repo's file view. Use full URLs in `profile/README.md`, and link only to pages the public can open.

Principles 1 to 3 describe the current profile. Principles 4 to 6 are guidance for new text. The profile has no links today.

## Rules for public text

- Everything here is public. Write only what you would tell any stranger.
- Leave out secrets, personal data, customer names and internal operating detail.
- Do not claim a certification, approval or compliance status.
- Change the reporting contact in `docs/SECURITY.md` only when the organization owner confirms it.
- Keep `docs/SECURITY.md` about reporting only, because readers of other repos may see it.

## Checking a change

`AGENTS.md` gives one optional check, if `markdownlint` is installed:

```bash
markdownlint *.md profile/*.md
```

That pattern does not cover `docs/`. For these files, add `docs/*.md`.

Then check by eye:

- Preview the changed file on GitHub at the branch, including on a narrow screen.
- Open every link while signed out.
- If a platform description changed, compare `README.md` with `profile/README.md`.
- Read the full diff against the rules above.

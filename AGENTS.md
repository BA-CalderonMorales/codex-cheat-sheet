# AGENTS.md - Codex Cheat Sheet

## Current Shape

- The product is the README single page: progressive levels (Level 1 ->
  Level 5), quick-reference tables, and `<details>` sections for scannable
  command lookups.
- `skills/<name>/` holds on-disk reusable capabilities as `SKILL.md` files
  (form-filling, log-review, pdf-processing, project-management).
- `assets/` holds the sheet imagery; `.github/workflows/security-scan.yml`
  is the CI gate (shared org-level scan, Trivy by default).
- Community surface: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`.
- Pre-rewrite leftovers are pruned; use Git history for legacy reference.

## Key Sections

| To understand... | Read |
|---|---|
| The sheet: levels, commands, examples | `README.md` |
| On-disk skills and how to invoke them | `skills/` |
| Contribution flow and standards | `CONTRIBUTING.md` |
| Official Codex truth | [developers.openai.com/codex](https://developers.openai.com/codex) |
| Security gate behavior | `.github/workflows/security-scan.yml` |

Lost in the woods? Start with `README.md` for *what the sheet covers*, then
`CONTRIBUTING.md` for *how changes land*.

## Branch Strategy

- `develop` is the default base for PRs and the integration branch.
- Every change traces: topic branch off `develop`, merge into `develop`,
  then merge `develop` into `main`.
- Never open a PR directly from a topic branch to `main`. This keeps
  `develop` as the integration branch and makes contribution easy to follow.

## CI

- Security scan runs on pushes and PRs against `main` and `develop`
  (org-level reusable workflow); gate failures block merges.

## Rules

- Accuracy first: verify commands against the official Codex docs
  (`developers.openai.com/codex`) and the CLI (`codex --help`); test that
  examples work and cite sources.
- Keep it a reference, not a tutorial: tables, `<details>` sections, and
  code blocks over prose; no speculative features without documentation.
- Minimal emojis - structure, not decoration; clear descriptive headers over
  clever titles.
- One change per commit; stop and explain before major restructuring; do not
  bundle unrelated work into the same commit.

## Design Principles

- **POLA** - behavior must not astonish: accurate flags, cited sources, no
  invented commands.
- **DRY** - the README is the single source of truth; for depth, link to
  official docs instead of restating them.
- **KISS** - a scannable reference beats exhaustive prose; when in doubt,
  delete a section before adding one.
- **DIP** - depend on the official documentation contract, never on
  hearsay; this sheet is a guide to sources, not a replacement for them.

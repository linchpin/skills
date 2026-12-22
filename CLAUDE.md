# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`@linchpinagency/skills` — Linchpin's shared library of **AI agent skills** (Agent Skills
format: one directory per skill, each with a `SKILL.md`), plus a zero-dependency Node
installer that copies them into a coding agent's skills directory.

**The skills are the product; the installer is plumbing.** Most work here is
writing/editing Markdown that another agent will later follow as instructions. There is no
build step and no runtime dependencies — the automated checks are the skill validator and
the version gate.

## Commands

```bash
npm run new-skill -- <name> [--tier a|b|c]  # scaffold from the house template + a draft README row
npm run validate                          # node scripts/validate-skills.mjs — CI runs this on every PR
node scripts/validate-skills.mjs <name>   # just one skill
node scripts/validate-skills.mjs --strict # warnings fail too
npm run version-gate                      # every skill changed vs origin/main has a version bump
node bin/install.mjs --list               # or: npm run list
node bin/install.mjs --help
```

**Bump a skill's frontmatter `version` whenever you change its package.** It is the only
signal a consuming project gets — `bin/install.mjs` diffs versions to decide what to offer
as an update, so an edit on an unbumped version shows as "unchanged" and nobody re-reads the
skill. `version-gate` fails CI on it. This is separate from `package.json`'s version, which
release-please owns and you never touch.

Verify the installer end-to-end without touching your real skills dirs — it writes to
`$CWD/.claude/skills`, so run it from a throwaway directory:

```bash
mkdir -p /tmp/skills-test && cd /tmp/skills-test
node <repo>/bin/install.mjs --skip-upstream --dry-run     # plan only, writes nothing
node <repo>/bin/install.mjs --skip-upstream          # Linchpin skills only, offline-safe
node <repo>/bin/install.mjs --skip-upstream --agent all   # all four agents (five directories)
node <repo>/bin/install.mjs                          # also fetches the pinned upstream tarball
```

Never test with `--global` — that overwrites `~/.claude/skills`. Two things make a scratch
run more hermetic than it looks: the installer **refuses** to create a second copy of a skill
you already have at another scope (so a machine with a global install will abort a project-scope
test until you `export HOME=/tmp/whatever` or pass `--force`), and a full run **prunes**, so
seed the stamp deliberately when testing that. `--dry-run` is the safe way to exercise any of
it, `--global` included.

**Publishing is automated — never `npm version` or `npm publish` by hand.** release-please
maintains a rolling release PR from the conventional commits on `main`; merging it bumps
`package.json`, writes `CHANGELOG.md`, tags, and cuts a GitHub Release, which triggers the
publish job. npm auth is **Trusted Publishing (OIDC)** — this repo and
`.github/workflows/release-please.yml` are registered as a trusted publisher, so there is no
token to rotate and no credential to supply.

The package ships only what `files` in `package.json` lists: `bin/`, `skills/`,
`upstream.json`, `retired.json`, `CHANGELOG.md` and `README.md`. A new top-level file will
NOT be published unless added there.
`README.md` is also a release-please `extra-files` version target, so leave its
`x-release-please-*` markers alone.

## Architecture

### Three tiers — the boundary that governs every content decision

| Tier | Lives in | Owns |
| --- | --- | --- |
| Base layer | `WordPress/agent-skills` and our `linchpin/docspress` fork, pinned in `upstream.json`, fetched at install time (never committed here) | Generic "how WordPress works", plus `generate-docs-from-source` |
| **Linchpin tooling — this repo** | `skills/` | Portable, cross-project agency practice |
| Project layer | each project's own `AGENTS.md`/`CLAUDE.md` | One site's blocks, palette, paths, quirks |

The gating test for any content added here: **would it be true on a different client's
project?** If not, it belongs in that project's repo. Generic WordPress knowledge belongs
upstream, not here — this overlay exists to say what the *agency* does. House rules win
where they conflict with the base layer.

### How the pieces connect

- `bin/install.mjs` — **auto-discovers** skills: any `skills/<name>/SKILL.md` is installable.
  No registry to update. Copies whole skill directories (`rmSync` then `cpSync`), so
  re-running is the update path and supporting files (`references/`, etc.) come along.
  Install targets live in the `AGENTS` map, where every entry is a **list** of directories
  (Copilot reads both `.agents/skills` and `.github/skills`); `--agent all` fans out to
  every agent. Skills are loaded by the **harness**, not the model — each agent needs its
  own copy, which is why the fan-out exists rather than a per-project mirror script.
- `scripts/validate-skills.mjs` — enforces the authoring standard (frontmatter, required
  sections, portability, referenced files, README catalog row). Repo tooling, deliberately
  **not** in `package.json` `files` — it doesn't ship to consumers.
- `upstream.json` — one entry per source repo (`WordPress/agent-skills` and
  `linchpin/docspress`), each with a pinned commit SHA and its curated skill names.
  Bumping a `ref` changes agent behavior silently, so bump
  deliberately and re-test. Upstream fetch is **best-effort**: any failure (offline, no
  `tar`, renamed skill) warns and still installs the Linchpin skills.
- `README.md` — the human-facing index. Its **Available skills** table is maintained by
  hand; adding a skill directory without adding its row is the usual miss.

## Authoring skills

**`skills/write-a-linchpin-skill/SKILL.md` is the authority** — load it before adding or
reviewing a skill. It owns the placement test, tier model, frontmatter, section skeleton,
naming, and the four house rules. Don't restate its content here or in the README; one
owner per concern is itself one of the rules.

What the validator enforces mechanically: `name` matches the directory, `description`
carries a "Use when …" trigger (80–1000 chars), semver `version`, the three required
sections (`## When to use`, `## Guardrails`, `## Done`), no machine-specific absolute
paths, referenced files exist, a README catalog row — **and no stale row** pointing at a
skill that no longer exists. On frontmatter it enforces a **key allowlist** (`name`,
`description`, `when_to_use`, `version`, `allowed-tools`, `license`, `compatibility`,
`metadata`), rejects unfilled `<placeholders>`, caps `description` + `when_to_use` at the
1,536 chars Claude Code actually reads, and treats a bare `Bash` grant as an error. It warns
on a missing `## Owns`, and when a `SKILL.md` body passes 200 lines with **no `references/`
directory at all** — undisclosed sprawl, not length, is the fault. Promote the templates and
command matrices; never compress prose to clear it.

Two frontmatter decisions worth not re-litigating: `allowed-tools` is a **pre-approval, not
a restriction** (grant read-only commands, never the ones that write — under-granting costs
a prompt, over-granting silently pre-approves), and `when_to_use` is **Claude Code only**, so
it may only *add* phrasings — `description` has to keep standing alone for Copilot, Codex and
Cursor. `triggers:` is read by no runtime and is rejected outright.

The four house rules, in one line each, since they shape every skill in the library:
**detect don't assume** (our repos differ — read their config), **one owner per concern**
(link, never restate), **route work through ClickUp** (`task-tracking`), and **guardrails
are mandatory**.

Beyond the validator, a skill is only verifiable by reading it and running it against a
real project — the checks catch structure, not correctness.

## Conventions

- Conventional commits with the ClickUp task key as the scope: `feat(LINCHPIN-5164): …`,
  `docs(LINCHPIN-5163): …`, or `NO-TASK` when there's no ticket. This repo eats its own
  cooking: `task-tracking` owns the key, `commit-and-release` owns the message grammar.
- Branches: `issue/<custom_id>` (e.g. `issue/LINCHPIN-5164`) or `no-task/<slug>`; work lands
  on `main` via PR. `task-tracking` owns this — don't restate a different form here.
- **No commitlint and no husky here** — unlike the projects that consume it. The convention is
  enforced instead by the `pr-title` job in `.github/workflows/validate-skills.yml`, which
  regex-checks the **PR title**, because squash merges make that title the commit message
  release-please parses. Bots are exempted (Renovate and release-please follow their own
  conventions). A malformed title fails CI rather than quietly corrupting `CHANGELOG.md`.
- **release-please and Renovate are both active** (`release-please-config.json`,
  `.release-please-manifest.json`, `renovate.json`). Don't hand-edit `package.json` versions
  or `CHANGELOG.md` — release-please owns them, per `commit-and-release`.
- Skills describe the *consuming* projects' automation too, which is why they must be verified
  against those repos rather than only this one.

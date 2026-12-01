---
title: wp-acf-to-blocks
---

An ACF site converts in a fixed order for a reason: every shortcut Linchpin has tried — passthrough shortcodes, a post-type-only gate, `has_blocks()` as the render switch, a partially converted flexible field — blanked, doubled, or silently changed live pages. This skill is that order, the rules that came out of those failures, and the checks that prove a page is still the same page afterwards. It draws on two full conversions (LCB and NEIT) and one assessment (Wheaton College).

## When to reach for it

- You're evaluating or estimating a site whose page content lives in ACF flexible content, repeaters, ACF blocks, shortcodes or template partials.
- You're planning or running a conversion with Block Alchemy (`linchpin/block-alchemy`).
- You're writing, reviewing or debugging a converter, its fixtures, or a refusal in `scan`.
- A converted post renders nothing, renders its sections twice, opens in the classic editor, or shows "unexpected or invalid content" in the block editor.
- You're retiring field groups, template partials and meta once conversion is complete.

Things you might say: "get this site off ACF", "move the page builder sections to blocks", "convert the page components", "shortcodes to blocks", "Classic Editor is on site-wide", "scan says refused", "rollback refuses the post", or anything naming Block Alchemy, `block_alchemy_converters` or `wp block-alchemy`.

## Where it stops

> **Not this skill:** authoring new page content as block markup — use [`wordpress-blocks`](wordpress-blocks.md). Building a missing custom block once the mapping says one is needed — use [`wp-block-conventions`](wp-block-conventions.md). Block Alchemy's own API (builders, filters, CLI flags) is owned by the plugin's docs, linked below, and is never restated here.

## How it works

<!-- wp:docspress/flow {"start":1,"steps":[{"title":"Assess","content":"<p>Inventory every field group, the template that renders it, every shortcode tag and iframe in content, and usage counts from a copy of production data. Each field group is classified convert, keep, check or delete; template-driven and shortcode content comes first.</p>"},{"title":"Lay block foundations","content":"<p>theme.json from the existing SCSS tokens, block styles for legacy visuals, a Full Width template, editor styles in the editor iframe, and the block plugins the mapping needs. A blank block post must already look like the theme.</p>"},{"title":"Make one post type convertible","content":"<p>The block editor is turned on for that post type only, its templates print converted content through one helper that checks whether Block Alchemy converted the post, and a template allowlist stops posts on other templates converting.</p>"},{"title":"Inventory shortcodes and pasted HTML","content":"<p>Every tag and iframe is counted and registered, because an unlisted tag is silently left as text. Each gets a decision: a block, an embed, or a refusal.</p>"},{"title":"Write converters","content":"<p>One file per layout, highest volume first, all through one wrapper that applies the allowlist and refuses anything that isn't a real core, Linchpin or plugin block. Every converter and every refusal gets a fixture.</p>"},{"title":"Prove parity, then roll out","content":"<p>One post per layout is converted, verified, opened in the block editor with zero invalid blocks, and measured against the legacy render at 1440px and 390px. Only then does the bulk run go, on a copy first, with the log kept as the record.</p>"},{"title":"Retire","content":"<p>Once production is converted and no post holds kept meta, the template partials and field group come out and orphaned meta is cleaned up.</p>"}]} /-->

Steps two through seven repeat per post type: one finishes end to end before the allowlist widens.

## What it checks first

It runs [`project-context`](project-context.md), then reads the site rather than assuming: the theme's `acf-json` field groups (or the database copy), every template and partial that calls `get_field()` or `have_rows()`, every `add_shortcode()`, the plugin list and versions (Classic Editor, ACF Pro, Block Alchemy 0.7.2 or later, linchpin-blocks, Advanced Query Loop), the Classic Editor options, whether `theme.json` and editor styles exist, and where commands run and how a copy of real data gets there. With no local site holding real data, it stops — converting against an empty install proves nothing.

## What it owns

The agency process for converting ACF-era content to blocks: the assessment and how to classify what converts, the seven-step sequence and why it runs in that order, the house rules (real blocks only, refuse rather than approximate, the template allowlist, rendering on `was_converted()`, Classic Editor narrowed per post type, legacy classes with a zero block gap, JavaScript behavior mirrored into block attributes, a capability guard, shared compose functions, a pinned UUID salt), the proven section-to-block mapping, and the verification bar a page clears before a bulk write.

## Guardrails

<!-- wp:docspress/callout {"tone":"warning","title":"Never make production the first place a write runs","content":"<p>Every list runs on a copy first — local with real data, then dev or test/staging — and safety-hooks is on whenever a production shell is open.</p>","collapsible":false} /-->

<!-- wp:docspress/callout {"tone":"warning","title":"Never force a rollback without checking what it destroys","content":"<p>A forced rollback discards every edit made since conversion, with nothing to recover them from. Run the log with --edited and get confirmation first.</p>","collapsible":false} /-->

<!-- wp:docspress/callout {"tone":"warning","title":"Never delete a field group, partial or meta too early","content":"<p>Not while any post still renders from it, still holds kept meta, or production is unconverted. Set the group inactive first.</p>","collapsible":false} /-->

- Never write without a dry run and a diff of one post, and never bulk-write before that post opened in the editor with zero invalid blocks.
- Never emit passthroughs (`core/shortcode`, `core/html`, a legacy-row shortcode), and never use `keep_meta` to defer a layout.
- Never build block markup as strings; return block arrays.
- Never commit a fixtures update without reading the diff.
- Never add a template to the allowlist before it prints converted content.
- Never trust a bulk run's exit code; read every `Warning:` line.
- When a phase is blocked, record it as an open question rather than converting around it.

## Done when

- [ ] Every field group, layout and shortcode tag has a disposition and a count from real data.
- [ ] Foundations are merged and the block editor shows the theme's look.
- [ ] The render gate and template allowlist cover every converted post type and template.
- [ ] Classic Editor is narrowed, not removed, and converted posts open in the block editor.
- [ ] Every converter emits real blocks only, refuses with actionable reasons, and has fixtures for conversions and refusals.
- [ ] One post per layout is verified, valid in the editor, and measured for parity at 1440px and 390px.
- [ ] The bulk run is done on a copy and then production, with the CSV log attached to the task and every warning accounted for.
- [ ] PHPCS is clean on the converter directory.
- [ ] Retirement is done or scheduled.
- [ ] The task is updated.

## Files

- [`SKILL.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/SKILL.md) is the skill's main instructions.
- [`references/assessment.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/references/assessment.md) — getting real data, inventorying field groups, counting layout and shortcode usage, classifying each group, and writing the assessment.
- [`references/rendering-and-editor.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/references/rendering-and-editor.md) — block foundations, narrowing Classic Editor per post type, the render helper, the template allowlist, and section position.
- [`references/converter-patterns.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/references/converter-patterns.md) — project layout, the capability guard, the one wrapper every row goes through, the real-blocks check, shared helpers, HTML filters, refusals and fixtures.
- [`references/block-mapping.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/references/block-mapping.md) — legacy section types mapped to proven core and Linchpin block targets, with what to watch for in each.
- [`references/verification-and-rollout.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/references/verification-and-rollout.md) — the four checks and what each can't see, editor validity, visual parity, the rollout order, re-converting after a change, and retiring the fields.
- [`references/pitfalls.md`](https://github.com/linchpin/skills/blob/main/skills/wp-acf-to-blocks/references/pitfalls.md) — data, WordPress and local-environment traps that cost real debugging on past conversions.

Pre-approved, so the agent can run them without a prompt: reading and searching files, the read-only `wp block-alchemy` commands (`scan`, `converters`, `sources`, `log`, `verify`, and `fixtures` without `--update`), `wp plugin list`, `wp option get`, and `git log`. Converting, rolling back and updating fixtures still ask.

## Related skills

- [`wordpress-blocks`](wordpress-blocks.md) — authors new page content as block markup.
- [`wp-block-conventions`](wp-block-conventions.md) — builds a missing custom block once the mapping calls for one.
- [`project-context`](project-context.md) — orients on the repo, host and environment first.
- [`wp-local-setup`](wp-local-setup.md) and [`wp-studio-cli`](wp-studio-cli.md) — the local site conversion runs against.
- [`wp-hosting-environments`](https://github.com/linchpin/skills/blob/main/skills/wp-hosting-environments/SKILL.md) and [`wp-pressable`](wp-pressable.md) — pulling a copy of real data from the host.
- [`wp-design-tokens`](wp-design-tokens.md) — `theme.json` tokens for the foundations phase.
- [`wp-theme-baseline`](wp-theme-baseline.md) — the theme itself.
- [`wp-implementation-choice`](wp-implementation-choice.md) — whether a section needs a new block at all.
- [`quality-gates`](quality-gates.md) — PHPCS and Plugin Check on the converter code.
- [`browser-automation`](browser-automation.md) — driving a browser for editor validity and parity checks.
- [`safety-hooks`](safety-hooks.md) — guardrails whenever a production shell is open.
- [`task-tracking`](task-tracking.md) and [`commit-and-release`](commit-and-release.md) — the task, branch, commit and PR.

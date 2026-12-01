---
name: wp-acf-to-blocks
description: Move a classic or hybrid WordPress site's ACF content onto real blocks with Block Alchemy — assess the field groups, templates and shortcodes, lay block foundations, gate rendering per post type and template, write converters that emit core and Linchpin blocks or refuse, prove parity, roll out in bulk, and retire the fields. Use when asked to convert ACF flexible content or ACF blocks to Gutenberg, to evaluate or estimate a site for block conversion, to write or debug a Block Alchemy converter, or when a converted page renders blank, twice, or invalid in the editor. Not for authoring new page content — use `wordpress-blocks`.
when_to_use: Also when someone says "get this site off ACF", "move the page builder sections to blocks", "convert the page components", "shortcodes to blocks", "Classic Editor is on site-wide", "scan says refused", "rollback refuses the post", or names Block Alchemy, `block_alchemy_converters`, or `wp block-alchemy`.
version: 1.0.0
allowed-tools: Read Grep Glob Bash(wp block-alchemy scan*) Bash(wp block-alchemy converters*) Bash(wp block-alchemy sources*) Bash(wp block-alchemy log*) Bash(wp block-alchemy verify*) Bash(wp block-alchemy fixtures) Bash(wp block-alchemy fixtures --converter=*) Bash(wp plugin list*) Bash(wp option get*) Bash(git log*)
---

# ACF to blocks

An ACF site converts in a fixed order for a reason: every shortcut Linchpin has tried —
passthrough shortcodes, a post-type-only gate, `has_blocks()` as the render switch, a
partially converted flexible field — blanked, doubled, or silently changed live pages. This
skill is that order, the rules that came out of those failures, and the checks that prove a
page is still the same page afterwards. It is drawn from two full conversions (LCB and NEIT)
and one assessment (Wheaton College).

## When to use

- Evaluating or estimating a site whose page content lives in ACF flexible content,
  repeaters, ACF blocks, shortcodes or template partials.
- Planning or running a conversion with Block Alchemy (`linchpin/block-alchemy`).
- Writing, reviewing or debugging a converter, its fixtures, or a refusal in `scan`.
- A converted post renders nothing, renders its sections twice, opens in the classic editor,
  or shows "unexpected or invalid content" in the block editor.
- Retiring field groups, template partials and meta once conversion is complete.

**Not this skill:** authoring new page content as block markup — use
[`wordpress-blocks`](../wordpress-blocks/SKILL.md). Building a missing custom block once the
mapping says one is needed — use [`wp-block-conventions`](../wp-block-conventions/SKILL.md).
Block Alchemy's own API (builders, filters, CLI flags) is owned by the plugin's docs, linked
below, and is never restated here.

## Owns

Canonical for: **the agency process for converting ACF-era content to blocks** — the
assessment and how to classify what converts, the seven-step sequence and why it runs in that
order, the house conversion rules below, the proven section-to-block mapping, and the
verification bar a page must clear before a bulk write.

Defers:

- Block Alchemy's API and CLI → the plugin's docs in `linchpin/block-alchemy`:
  `docs/block-alchemy/writing-a-converter.md`, `filters.md`, `cli.md` and
  `porting-theme-converters.md`. Read them before writing a converter; link them in PRs.
- Orienting on the repo, host and environment → [`project-context`](../project-context/SKILL.md).
- The local site → [`wp-local-setup`](../wp-local-setup/SKILL.md) and
  [`wp-studio-cli`](../wp-studio-cli/SKILL.md); pulling a copy of real data → the host's skill,
  [`wp-hosting-environments`](../wp-hosting-environments/SKILL.md) or
  [`wp-pressable`](../wp-pressable/SKILL.md).
- `theme.json` tokens for the foundations phase → [`wp-design-tokens`](../wp-design-tokens/SKILL.md);
  the theme itself → [`wp-theme-baseline`](../wp-theme-baseline/SKILL.md).
- Whether a section needs a new block at all →
  [`wp-implementation-choice`](../wp-implementation-choice/SKILL.md).
- Lint, PHPCS and Plugin Check → [`quality-gates`](../quality-gates/SKILL.md); driving a
  browser for parity → [`browser-automation`](../browser-automation/SKILL.md).
- Task, branch and time → [`task-tracking`](../task-tracking/SKILL.md); commit and PR grammar →
  [`commit-and-release`](../commit-and-release/SKILL.md).

## Preflight

Run [`project-context`](../project-context/SKILL.md) first. Then read the site, not your
memory of similar sites — every row below has differed between projects.

| Look for | Tells you | If missing |
| --- | --- | --- |
| `acf-json/*.json` in the theme, or field groups in the database | Every field group, its location rules, layouts and sub-fields | Groups live only in the database: export them (ACF Tools) before planning, and say so in the assessment. |
| `get_field`, `the_field`, `have_rows`, `get_sub_field` in theme and plugins | Which templates and partials render which fields, and on which hook | A field nobody renders displays nothing today — a delete candidate, not a converter. |
| `add_shortcode(` in theme and plugins | The shortcode tags to count in content | Count tags in content anyway; they may come from an inactive plugin. |
| `wp plugin list` | Classic Editor, ACF Pro, Block Alchemy, linchpin-blocks, Advanced Query Loop, form and embed plugins, and their versions | Block Alchemy absent → `composer require linchpin/block-alchemy` from `packagist.linchpin.com`, **0.7.2 or later**. |
| `wp option get classic-editor-replace`, `wp option get classic-editor-allow-users` | Whether the block editor is off site-wide, and whether per-post overrides exist | No Classic Editor → look for `use_block_editor_for_post_type` filters in code instead. |
| `theme.json`, `add_theme_support( 'editor-styles' )` | Whether the foundations phase is already done | No `theme.json` → foundations are Phase 1 work, not optional. |
| `.wp-env.json`, a Studio site, LocalWP; the host's CLI | Where commands run, and how to get a copy of real data | No local site with real data → stop. Converting against an empty install proves nothing. |
| Classic, hybrid or block theme; parent and child | Where the render gate and allowlist live | — |

## Procedure

Each phase is its own PR, merged and deployed to a non-production environment before the next
starts. Detail for each phase lives in `references/`.

1. **Assess.** Inventory every field group, the template that renders it, every shortcode tag
   and iframe in content, and usage counts from a copy of production data. Classify each field
   group *convert / keep / check / delete*, map each layout to target blocks with an effort,
   and list the client questions. Convert **template-driven and shortcode content first** —
   it is what keeps the block editor off; configuration fields with no visible output usually
   stay ACF. → A written assessment that names every field group and layout with a
   disposition and counts taken from data. See [`references/assessment.md`](references/assessment.md).
2. **Lay block foundations.** `theme.json` from the existing SCSS tokens, block styles for
   legacy visuals, a Full Width template without legacy wrappers, editor styles and fonts in
   the editor iframe, and the block plugins the mapping needs required in Composer. → A blank
   block-editor post looks like the theme in the editor and on the front end.
   See [`references/rendering-and-editor.md`](references/rendering-and-editor.md).
3. **Make one post type convertible.** Block editor on for that post type only, its templates
   printing converted content through one render helper that checks
   `Backup::was_converted()`, and the template allowlist. → An unconverted post renders
   exactly as before; a converted one renders `the_content()` once.
   See [`references/rendering-and-editor.md`](references/rendering-and-editor.md).
4. **Inventory shortcodes and pasted HTML.** Count every tag and iframe in WYSIWYG fields and
   `post_content`, register every tag on `block_alchemy_known_shortcodes` — **an unlisted,
   unregistered tag is left as prose with no warning** — and decide each: a block, an embed,
   or a refusal. → Every tag in content has a count and a decision.
   See [`references/assessment.md`](references/assessment.md).
5. **Write converters.** One file per layout, highest volume first, all through one wrapper
   that applies the allowlist and the real-blocks check. Fixtures for every converter **and
   every refusal**. → `wp block-alchemy fixtures` passes, and `scan` shows the layout converting
   with only intended refusals. See [`references/converter-patterns.md`](references/converter-patterns.md)
   and [`references/block-mapping.md`](references/block-mapping.md).
6. **Prove parity, then roll out.** One post per layout: `--diff`, `--write`, `verify`, open
   it in the block editor, and measure it against the legacy render at 1440px and 390px. Fix
   in the converter or CSS, roll back and re-convert what was already converted, then bulk
   `--skip-converted --write` and keep the log. → Zero invalid blocks, nothing dirty on load,
   parity measured for every layout, `log --format=csv` attached to the task.
   See [`references/verification-and-rollout.md`](references/verification-and-rollout.md).
7. **Retire.** Once production is converted and `wp block-alchemy log` shows no post holding
   kept meta, remove the partials and the field group (inactive first), then clean up orphaned
   meta. → No template reads the retired field, and the group no longer loads.
   See [`references/verification-and-rollout.md`](references/verification-and-rollout.md).

Steps 2–7 repeat per post type: finish one end to end before widening the allowlist.

## The house rules

The reasoning and code shapes are in [`references/converter-patterns.md`](references/converter-patterns.md).

1. **Real blocks only.** Core first, then Linchpin, then the plugin's own block. No
   `core/shortcode`, no `core/html`, no known shortcode left inline. A layout that can't meet
   that has no converter, and its posts stay on ACF untouched.
2. **Refuse rather than convert approximately.** A refusal costs nothing; an approximate
   conversion is a silent change to a live page.
3. **Template allowlist.** A post converts only when its post type *and* page template are
   known to print converted content.
4. **Render on `was_converted()`**, never `has_blocks()` or `have_rows()`: a post can hold
   blocks and flexible rows at once.
5. **Narrow Classic Editor per post type; don't remove it.**
6. **Guard on plugin capability, not a version string.**
7. **Keep legacy classes, and zero `blockGap` on section groups**, so existing CSS keeps
   laying the section out.
8. **Mirror JavaScript behavior into block attributes** — slider timing, loop, lightbox,
   autoplay — and write down what the block can't do.
9. **Handle data quirks per page, never silently.** A notice or a refusal, every time.
10. **Share compose functions between patterns and converters** so they can't drift.
11. **Pin the project's UUID salt** so re-runs stay idempotent and fixtures byte-stable.

Data and WordPress traps that cost real debugging time are collected in
[`references/pitfalls.md`](references/pitfalls.md). Read it before the first converter.

## Guardrails

- **Never make production the first place a write runs.** Every list runs on a copy first —
  local with real data, then dev or test/staging. Turn on
  [`safety-hooks`](../safety-hooks/SKILL.md) whenever a production shell is open.
- **Never `--write` without a dry run and a `--diff` of one post first**, and never bulk-write
  before that post was opened in the block editor with zero invalid blocks.
- **Never `rollback --force`** without running `wp block-alchemy log --edited` and getting the
  person's confirmation that the listed edits may be discarded. A forced rollback destroys
  every edit made since conversion, with nothing to recover them from.
- **Never emit passthroughs** (`core/shortcode`, `core/html`, a legacy-row shortcode) to make a
  layout "convert", and never use `keep_meta` to defer one.
- **Never build block markup as strings.** Return block arrays; `serialize_blocks()` is the only
  thing that writes a delimiter.
- **Never commit `fixtures --update` without reading the diff** — that is how a regression
  becomes the expectation.
- **Never add a template to the allowlist before it prints converted content.**
- **Never delete a field group, partial or meta** while any post still renders from it, still
  holds kept meta, or production is unconverted. Set the group inactive first.
- **Never trust a bulk run's exit code.** Block Alchemy exits 0 with warnings; capture `2>&1`
  and read every `Warning:` line.
- If a phase is blocked — no real data, a missing block, an undecided client question — stop
  and record it in the assessment's open questions rather than converting around it.

## Done

- [ ] Assessment written: every field group, layout and shortcode tag has a disposition and a
      count from real data.
- [ ] Foundations merged: the block editor shows the theme's look in the editor and on the
      front end.
- [ ] Render gate and template allowlist in place for every converted post type and template.
- [ ] Classic Editor narrowed, not removed; converted posts open in the block editor.
- [ ] Every converter emits real blocks only, refuses with actionable reasons, and has fixtures
      for conversions and refusals; `wp block-alchemy fixtures` passes.
- [ ] One post per layout converted, verified, opened in the editor with zero invalid blocks
      and nothing unsaved, and measured for parity at 1440px and 390px.
- [ ] Bulk run done on a non-production copy, then production; `log --format=csv` attached to
      the task; every `Warning:` line accounted for.
- [ ] PHPCS clean on the converter directory, per [`quality-gates`](../quality-gates/SKILL.md).
- [ ] Retirement done or scheduled: no kept meta, partials and field group removed, orphaned
      meta cleaned.
- [ ] Task updated per [`task-tracking`](../task-tracking/SKILL.md).

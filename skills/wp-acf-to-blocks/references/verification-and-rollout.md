# Verification, rollout and retirement

Phases 5 and 6. The command reference is Block Alchemy's `docs/block-alchemy/cli.md`; this is
the bar Linchpin holds a conversion to and the order it runs in.

## The four checks, and what each can't see

| Check | Catches | Blind to |
| --- | --- | --- |
| `wp block-alchemy fixtures` | A converter's output changing from what was recorded | Whether the recorded output was ever right; invalid block markup |
| `wp block-alchemy verify --post=<id>` | Text, links and images lost between the legacy and converted render | Layout, spacing, styling, JS behavior. Reports ACF's auto-generated `*-block_<hash>` ids as lost anchors even when untouched — known noise. |
| **Editor validity** — open the post in the block editor | "This block contains unexpected or invalid content", `core/missing` from an unregistered block, a post marked unsaved on load (the editor re-serialized something) | Front-end differences |
| **Visual parity** — legacy vs converted in a browser | Geometry and style shifts: margins, gaps, wrapping, breakpoints | Content that isn't on screen |

All four, every layout. None substitutes for another.

## Editor validity

For each post checked: zero invalid blocks, no `core/missing`, and the post isn't dirty on load.
Check in the browser, or script it through the editor's data store (via
[`browser-automation`](../../browser-automation/SKILL.md)):

```js
// In the block editor, after load:
const blocks = wp.data.select( 'core/block-editor' ).getClientIdsWithDescendants()
  .map( ( id ) => wp.data.select( 'core/block-editor' ).getBlock( id ) );
({
  invalid: blocks.filter( ( b ) => b && b.isValid === false ).map( ( b ) => b.name ),
  missing: blocks.filter( ( b ) => b && b.name === 'core/missing' ).length,
  dirty: wp.data.select( 'core/editor' ).isEditedPostDirty(),
});
```

## Visual parity

Legacy and converted renders of the same post, side by side. Get the legacy render from a copy
that hasn't been converted (or roll one back), never from memory or screenshots of production.

- **Widths:** 1440px and 390px at minimum; add 1024px when the theme has a tablet layout (NEIT
  did).
- **What to compare:** the section's bounding box and each child's position and size, plus
  computed `margin`, `padding`, `gap`, `font-size`, `line-height`, `color` and `background` — or
  a pixel diff of the section region. LCB compared element geometry and computed style; NEIT
  pixel-diffed the slot and accepted antialiasing (up to 10px) and resampled images.
- **Sample:** every layout, at least one real post each, plus the posts with the most layouts
  and the oddest data the assessment found.
- **Interactive sections:** open the modal, advance the slider, expand the accordion. NEIT
  measured its opened video modal within 1px of the legacy reveal.

Fix differences in the converter (wrong structure) or in CSS (`_converted-blocks.scss`-style
partials that restore legacy spacing on converted groups). Never in the content by hand.

## Rollout order

On a local copy with real data, then the host's dev or test/staging, then production. Same
commands each time.

```bash
wp block-alchemy converters                                       # what is registered
wp block-alchemy scan                                             # coverage and every refusal reason
wp block-alchemy convert --post=<id> --diff                       # one post, read the markup
wp block-alchemy convert --post=<id> --write
wp block-alchemy verify --post=<id>
#  → open <id> in the block editor; measure parity
wp block-alchemy convert --skip-converted --write 2>&1 | tee convert.log
grep Warning convert.log
wp block-alchemy log --format=csv > conversion-log.csv
```

- `--post_status` defaults to `publish`; `scan` reports what it excluded. Decide on drafts and
  private posts explicitly, and record the decision.
- `--post` with a list drops nonexistent IDs **without warning** — compare the selected count to
  the list length.
- Exit status is 0 for warnings, failed validations and refused rollbacks. Read the log.
- On multisite, every command is per site: pass `--url=`.
- Attach `conversion-log.csv` to the task; it is the record for the client.

**Sign-off before the bulk write:** list every notice that changes markup or behavior (a new
wrapper element, a tag change, a lost provider option, a JS behavior the block can't match,
tables in `core/html`) and get the team's or client's yes on the list.

## After a converter change

Fixtures go green with the change, then every post converted under the old converter is
re-converted:

```bash
wp block-alchemy log --post_type=<type> --edited               # anything edited since conversion?
wp block-alchemy rollback --post=<ids>                         # dry run: read every warning
wp block-alchemy rollback --post=<ids> --write
wp block-alchemy convert  --post=<ids> --write
```

Rollback refuses a post edited since conversion unless forced. **Don't force it** without the
person confirming those edits can be discarded; on production, prefer leaving an edited post
converted and fixing it forward.

## Retire

Only when production is converted and nothing still depends on the field:

1. `wp block-alchemy log` — no post holds kept meta, and every post of the type is converted
   (compare against the assessment's count; refused posts are still on ACF).
2. Remove the legacy render path: the partials, the loop, the helper's legacy branch, the row
   counting and conditionals the assessment found.
3. Set the field group inactive (or remove its `acf-json` file) and run a release on a
   non-production environment; confirm nothing renders differently.
4. Remove the field group.
5. Clean up orphaned meta — the field's sub-keys and their `_`-prefixed ACF reference keys. Run
   it on a copy first, count before deleting, and keep a database backup. Leave Block Alchemy's
   `_block_alchemy_*` keys until the client agrees rollback is no longer needed.
6. Once every post type is converted, remove Classic Editor and the per-post-type narrowing.

Block Alchemy converts content, not code: templates still calling `get_field()`, data stored
outside post content, and registered field groups are all yours to retire. Converted content no
longer needs ACF; whether ACF can come off the site is a separate check.

# Pitfalls

Each of these cost real debugging on LCB or NEIT and is not specific to either site. Read this
before writing the first converter; check the symptom column when something looks wrong.

## Data

| Trap | Symptom | What to do |
| --- | --- | --- |
| ACF flattens repeaters into the key namespace (`links_0_link`), indices reach two digits, and flexible content nested in a repeater shares the parent's prefix | A child row hoisted out of its parent, or rows 10+ mis-sorted | Let `Fields::unflatten()` expand outermost-first; don't hand-roll the parse. |
| Image fields are stored three ways — attachment ID, full array, empty string — sometimes in one field across post types | An image silently missing on some posts | `Fields::resolve_attachment()`; a populated but unresolvable image **refuses**. |
| ACF blocks carry more than `data`: `blockVisibility`, `className`, `align`, `metadata` | Hidden content published (NEIT had 21 hidden instances) | Block Alchemy preserves the replaced block's attributes; carry consumed children's through `block_alchemy_preserved_attributes`. |
| Editors paste rendered theme markup, Gutenberg markup and orphaned `<!-- wp:image -->` delimiters into WYSIWYG fields | Corrupted block structure; nested groups that don't exist on the live page | `block_alchemy_pre_html_element` for known wrappers; anything else refuses. |
| Fields no template reads still hold values | `report_unmapped()` noise drowning real findings | Confirm by grepping the templates, then list them as ignored. |
| Text moving into a block attribute isn't texturized the way body content is | `’` becomes `'` | Texturize at conversion where the legacy render did. NEIT found the opposite case too: legacy rows that were *never* texturized, so the converted slot skips `wptexturize`. Match what the legacy render did, per field. |
| Unclosed wrappers in a legacy partial | Converted sections are siblings where the legacy ones nested, and spacing moves | Measure; restore spacing in CSS for converted groups, and note it. |
| Empty headings printed for untitled rows | A 40px gap disappears | An empty group with the heading's class keeps the margin; an empty heading block is worse. |
| Relationship fields referencing draft or private posts | Cards that rendered under ACF vanish under a query loop | Drop with a notice; refuse only when every reference is unpublished. |
| Layouts removed from the field group but still in data | Rows that print nothing | `removed`, not a refusal. |

## WordPress

| Trap | Symptom | What to do |
| --- | --- | --- |
| `wp_update_post()` and `update_post_meta()` unslash their input | Backslashes stripped from every *remaining* block's JSON — `<h2>` shows as `u003ch2u003e` — including the backup | Block Alchemy slashes and reads back; any project code that writes content must `wp_slash()` and compare too. |
| WordPress re-serializes block markup on save, compacting pretty-printed attribute JSON | Byte comparisons fail on identical content | Compare normalized markup, not bytes. |
| Pre-existing round-trip instability: content that doesn't survive `serialize_blocks( parse_blocks() )` unchanged | Block Alchemy refuses to write a page even though the run only appends | Re-serialize those pages first (what the editor does on save; check they parse to identical blocks), then convert with `--converter` limited to the layouts in scope. |
| `parse_blocks()` names classic content `null`, not `core/freeform` | A check for freeform blocks never fires | Use Block Alchemy's `Block_Name` resolution; never match the string. |
| `core/table` renders from attributes, not inner HTML | Every table flagged invalid in the editor | Tables go to `core/html`, which the real-blocks rule refuses. Decide per site: convert tables by hand, build a table builder, or accept the refusal. |
| ACF's own `acf/field` binding source fatals on taxonomy fields returning term objects | Fatal on render | Register a small project binding source. |
| An ACF block converted to a native block loses its editor registration | `core/missing` in the editor, front end fine | Only the editor check catches it; register the replacement block properly. |
| A converter emits a block name that isn't registered | Fixtures pass; the editor shows `core/missing` | Check names against the registry before the first write. |
| `core/query` has no `include` | No way to express a curated, ordered set | Advanced Query Loop's `post__in` and `post__in` ordering. |
| Selecting posts by registered post type | A CPT from an inactive plugin silently excluded (NEIT: 123 posts selected instead of 218) | Query the database; Block Alchemy does. Do the same in assessment queries. |
| A theme filter that regexes raw `post_content` before `do_blocks` | Block delimiters destroyed, live copy hidden (NEIT: ~17,300 characters on four pages) | Find content filters at priorities below 9 during the assessment; fix them first. |
| A shortcode that only worked through such a raw-content filter | It never rendered inside ACF fields; it won't convert either | Register it properly, or decide it's dead. |
| `allowed_block_types` (deprecated) or no inserter restriction at all | Several competing column and layout systems in content | Note it in the assessment; restrict the inserter with `allowed_block_types_all` once converted. |

## Environment

| Trap | Symptom | What to do |
| --- | --- | --- |
| A large database import into WordPress Studio's SQLite dies partway | Some tables present, no `wp_posts` / `wp_postmeta` / `wp_options`; nothing to convert | Check table and row counts after every import. If Studio can't take it, use wp-env or another MySQL-backed environment — see [`wp-local-setup`](../../wp-local-setup/SKILL.md). |
| `composer install` puts tens of thousands of files under `plugins/` | Studio's file watcher fails (`EMFILE: too many open files`), reported as "PHP error during startup" | Trim the plugin set for local conversion work, or use a Docker environment. |
| A SQL dump that creates and switches to its own database | Tables land in the wrong database | Strip the `CREATE DATABASE` / `USE` lines before importing. |
| The full plugin set exhausts PHP's 128MB in WP-CLI | Fatal during bootstrap | Run WP-CLI with `php -d memory_limit=1024M`; map only the plugins conversion needs. |
| Permalink plugins missing locally | Some CPT URLs 404 on the local copy | Check by `?p=<id>`; don't "fix" permalinks for the conversion. |
| Host-specific commands | Commands fail or hit the wrong environment | Pantheon: `terminus wp <site>.<env> -- block-alchemy …`; Pressable and WP Engine: SSH + WP-CLI. The host's skill owns the details. |

## Block Alchemy versions

Pin **0.7.2 or later** and guard by capability (see `converter-patterns.md`). 0.6.0 wrote
serialized meta into button labels, couldn't roll back posts whose original content was empty,
appended every section again on a re-run, and collapsed embeds. Re-read the plugin's changelog
when bumping; a new helper there may replace one your project wrote.

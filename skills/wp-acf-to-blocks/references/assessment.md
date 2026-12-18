# Assessment and inventory

Phase 0 and Phase 3 of the conversion. The assessment is the deliverable a client or PM signs
off before converter work is estimated, so every number in it comes from a copy of production
data, never from reading templates alone.

## 1. Get real data first

Converters, counts and parity checks all need production-shaped content. Pull a recent
database (and uploads, or a proxy for them) from the host's non-production environment onto a
local site. The host's skill owns how — [`wp-hosting-environments`](../../wp-hosting-environments/SKILL.md),
[`wp-pressable`](../../wp-pressable/SKILL.md), or the host's own backup download (WP Engine
User Portal backups, Pantheon `terminus backup:get <site>.<env> --element=db`, and so on).

Check the copy before trusting it:

```bash
wp db query "SELECT post_type, post_status, COUNT(*) FROM $(wp db prefix)posts GROUP BY post_type, post_status"
wp db query "SELECT COUNT(*) FROM $(wp db prefix)postmeta"
```

A copy with no `wp_posts` rows, or far fewer than production, is a failed import, not a quiet
site. See `pitfalls.md` for the Studio-specific ways this happens.

## 2. Inventory field groups

Source of truth, in order: `acf-json/*.json` in the theme (Local JSON), then the database
(`acf-field-group` posts), then ACF Tools → Export. Record for every group:

| Column | Where it comes from |
| --- | --- |
| Group key and title | `key`, `title` in the JSON |
| Location rules | `location` — post types, page templates, options pages, taxonomies, blocks |
| Field types | `fields[].type`; for flexible content, `layouts[].name` and each layout's `sub_fields` |
| Renderer | the template, partial, shortcode or hook that reads it (grep `get_field`, `have_rows`, `get_sub_field`, `the_field`, and the field name) |
| Storage | `post_meta`, options (`options_*`), term meta, or ACF block attributes in `post_content` |
| Usage | posts holding a non-empty value, from the data (below) |

Then classify:

| Disposition | When |
| --- | --- |
| **Convert** | Visible page content rendered by a hardcoded template, partial or shortcode: flexible content, content repeaters, ACF blocks, hero/banner fields. |
| **Keep** | Configuration with no visible content of its own: options pages, SEO, per-post toggles, data fed to integrations. Converting these buys nothing. |
| **Check** | Content-adjacent and ambiguous: a field read by both a template and an integration, a relationship field feeding a listing, a field also used in a feed or search index. Needs a decision from the team or client. |
| **Delete** | No renderer reads it, or no published post holds a value. Dropping it changes nothing visible. |

Fields mapped to hardcoded templates and to frontend shortcodes come first. They are what keeps
the block editor off the site; options and settings fields can stay ACF indefinitely.

## 3. Count layout usage

A flexible content field stores an ordered, serialized array of layout names in the field's
own meta key. Count rows and posts per layout from the data, scoped by post status — drafts and
private posts are what later surfaces as "the migration missed things":

```bash
wp eval '
global $wpdb;
$field = "page_components"; // the flexible field name
$rows  = $wpdb->get_results( $wpdb->prepare(
  "SELECT pm.post_id, pm.meta_value, p.post_type, p.post_status
     FROM {$wpdb->postmeta} pm JOIN {$wpdb->posts} p ON p.ID = pm.post_id
    WHERE pm.meta_key = %s AND p.post_type <> %s", $field, "revision" ) );
$out = [];
foreach ( $rows as $r ) {
  foreach ( (array) maybe_unserialize( $r->meta_value ) as $layout ) {
    $k = $layout . "|" . $r->post_status;
    $out[ $k ]["rows"]  = ( $out[ $k ]["rows"] ?? 0 ) + 1;
    $out[ $k ]["posts"][ $r->post_id ] = true;
  }
}
ksort( $out );
foreach ( $out as $k => $v ) { echo $k, "\t", $v["rows"], " rows\t", count( $v["posts"] ), " posts\n"; }
'
```

Query the database directly rather than through `WP_Query`: a post type registered by an
inactive plugin is invisible to `WP_Query`, and its posts are usually the ones worth converting.
Once Block Alchemy is installed and converters are registered, `wp block-alchemy scan` gives the
same coverage plus every refusal reason; the query above is for the assessment, before any
converter exists.

For ACF blocks in `post_content`, count delimiters instead:

```bash
wp db query "SELECT post_status, COUNT(*) FROM $(wp db prefix)posts WHERE post_content LIKE '%<!-- wp:acf/hero %' AND post_type <> 'revision' GROUP BY post_status"
```

## 4. Inventory shortcodes and pasted HTML

Every shortcode tag and iframe in WYSIWYG fields *and* `post_content`. Inline shortcodes in ACF
WYSIWYG sub-fields live in `postmeta`, so search both tables.

```bash
wp eval '
global $wpdb;
$tags = [];
$scan = function ( $text ) use ( &$tags ) {
  if ( preg_match_all( "/\\[([a-zA-Z][\\w-]*)[\\s\\]\\/]/", (string) $text, $m ) ) {
    foreach ( $m[1] as $t ) { $tags[ $t ] = ( $tags[ $t ] ?? 0 ) + 1; }
  }
  if ( preg_match_all( "/<iframe[^>]+src=\"https?:\\/\\/([^\\/\"]+)/i", (string) $text, $m ) ) {
    foreach ( $m[1] as $h ) { $tags[ "iframe:" . $h ] = ( $tags[ "iframe:" . $h ] ?? 0 ) + 1; }
  }
};
foreach ( $wpdb->get_col( "SELECT post_content FROM {$wpdb->posts} WHERE post_type <> \"revision\" AND ( post_content LIKE \"%[%\" OR post_content LIKE \"%<iframe%\" )" ) as $c ) { $scan( $c ); }
foreach ( $wpdb->get_col( "SELECT meta_value FROM {$wpdb->postmeta} WHERE meta_key NOT LIKE \"\\_%\" AND ( meta_value LIKE \"%[%\" OR meta_value LIKE \"%<iframe%\" )" ) as $c ) { $scan( $c ); }
arsort( $tags );
foreach ( $tags as $t => $n ) { echo $n, "\t", $t, "\n"; }
'
```

The regex over-matches bracketed prose (`[sic]`, `[1]`). Cross-check against `add_shortcode(`
in the code and `global $shortcode_tags` on the running site; a tag in neither is prose.

For each real tag, record count, where it appears (content or which field), whether it is on a
line of its own or mid-sentence, and a decision:

| Decision | Mechanism |
| --- | --- |
| Becomes a plugin's own block (forms, flipbooks) | `block_alchemy_shortcode_block` |
| Becomes a core or Linchpin block (columns, buttons, accordions) | a `shortcode` source converter |
| Becomes an embed (an iframe or widget with a block) | `block_alchemy_html_verbatim` |
| Theme wrapper pasted from a rendered page | `block_alchemy_pre_html_element` → a group with the same classes |
| Inline, mid-sentence, renders fine | Leave it. The `shortcode` source refuses mid-sentence tags on purpose. |
| No block exists and none is worth building | The post refuses until there is one. |

Every tag the conversion should recognize goes on `block_alchemy_known_shortcodes`. Block
Alchemy's default list is WordPress's own (`embed`, `caption`, `gallery`, `playlist`, `audio`,
`video`); a tag neither listed nor registered is treated as text and **converts silently into a
paragraph of brackets**.

## 5. Map layouts to blocks and estimate

For each convert-disposition layout, one row:

| Column | Notes |
| --- | --- |
| Layout | the ACF layout name |
| Rows / posts | from step 3, published and all statuses |
| Renders as | the partial and the CSS/JS it relies on |
| Target blocks | from [`block-mapping.md`](block-mapping.md) |
| Gaps | a missing block, a JS behavior the block can't match, a third-party embed |
| Effort | S / M / L. S: text and images into core. M: repeaters, buttons, JS behavior to mirror. L: a new block, relationship queries, a third-party widget. |

Order the converter work by volume: the layouts with the most rows convert the most posts
first, and because `post_meta` conversion is all-or-nothing per meta key, a post converts only
when **every** layout on it has a converter. Report which layouts hold back the most posts.

## 6. Write it up

The assessment names, at minimum: where the site stands against the seven steps; every field
group with its disposition; the shortcode table; the layout mapping with counts and effort; the
environment and how data is pulled; and **open questions** — every decision the client or team
owns (is a section still wanted, can an embed lose its provider options, which post types are in
scope). Unanswered questions block their layouts, not the whole project.

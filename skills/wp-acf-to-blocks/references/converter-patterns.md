# Converter patterns

Phase 4. The converter contract, builders and filters are Block Alchemy's — read
`docs/block-alchemy/writing-a-converter.md` and `filters.md` in `linchpin/block-alchemy` first.
This file is what Linchpin layers on top: the project structure and the helpers every
conversion so far has needed. Code uses `acme_` as the prefix. LCB
(`themes/lcb/includes/block-alchemy/`) and NEIT (`themes/neit/functions/acf-block-converters/`)
are the working references.

## Project layout

```
<theme or functionality plugin>/includes/block-alchemy/
  loader.php            registration, the wrapper, shared helpers, filters
  render.php            acme_is_block_converted(), acme_render_sections()
  sections/<layout>.php one converter per layout, plus its compose function
tests/fixtures/<layout>/NN.json + NN.html
```

Load it from `functions.php` only when Block Alchemy is active. Converters live next to the
content they were recorded from and next to their fixtures; the engine stays in the plugin.

## Registration with a capability guard

Register nothing unless the installed Block Alchemy has the fixes the project depends on, and
check by feature, not by a version string someone has to remember to bump. Block Alchemy 0.6.0
wrote serialized meta into button labels, couldn't roll back posts whose original content was
empty, appended every section again on a re-run, and collapsed embeds;
`Backup::kept_meta_keys()` shipped with all of those fixes.

```php
function acme_block_alchemy_is_safe() {
	return method_exists( '\\Block_Alchemy\\Persistence\\Backup', 'kept_meta_keys' );
}

function acme_register_block_alchemy_converters( $converters ) {
	if ( ! acme_block_alchemy_is_safe() ) {
		return $converters;
	}
	foreach ( acme_section_converters() as $layout => $section ) {
		$converters[ $layout ] = array(
			'source'   => 'post_meta',
			'meta_key' => 'flexible_content',
			'callback' => 'acme_convert_section_row', // every layout goes through the wrapper
			'label'    => $section['label'],
		);
	}
	return $converters;
}
add_filter( 'block_alchemy_converters', 'acme_register_block_alchemy_converters' );
```

`acme_section_converters()` returns `layout => [ 'label' => …, 'callback' => … ]` for every
layout that has a converter. A layout not listed has none, and Block Alchemy refuses every post
that uses it — which is correct.

Also register on day one: `block_alchemy_known_shortcodes`, `block_alchemy_fixture_paths`, and
`block_alchemy_uuid_salt` (below).

## One wrapper for every row

Every registration points at one function, so neither the template check nor the real-blocks
check can be skipped by a converter that forgets.

```php
function acme_convert_section_row( $data, $context ) {
	$post_id = (int) ( $context['post_id'] ?? 0 );

	if ( $post_id > 0 ) { // fixtures have no post, and no template to get wrong
		$type     = (string) get_post_type( $post_id );
		$template = (string) get_page_template_slug( $post_id );
		$allowed  = acme_block_alchemy_templates();
		if ( ! isset( $allowed[ $type ] ) || ! in_array( $template, $allowed[ $type ], true ) ) {
			return array( 'blocked' => sprintf(
				'the %s template (%s) does not print converted content yet, so converting would remove these sections from the page',
				$type, '' === $template ? 'default' : $template
			) );
		}
	}

	$layout     = (string) ( $context['layout'] ?? '' );
	$converters = acme_section_converters();
	if ( ! isset( $converters[ $layout ] ) ) {
		return array( 'blocked' => $layout . ' has no converter yet' );
	}

	return acme_require_real_blocks( call_user_func( $converters[ $layout ]['callback'], $data, $context ) );
}
```

## Real blocks only

`Html::to_blocks()` keeps what it can't express as `core/shortcode` or `core/html`. The filters
below give it the right block for everything the site has a block for; anything still left
refuses the row.

```php
function acme_require_real_blocks( $outcome ) {
	$blocks = $outcome['blocks'] ?? ( isset( $outcome['block'] ) ? array( $outcome['block'] ) : array() );
	$reason = acme_raw_block_refusal( (array) $blocks );
	return '' === $reason ? $outcome : array( 'blocked' => $reason );
}

function acme_raw_block_refusal( array $blocks ) {
	foreach ( $blocks as $block ) {
		$name = (string) ( $block['blockName'] ?? '' );
		if ( '' === $name ) {
			continue;
		}
		if ( 'core/shortcode' === $name ) {
			return 'the text holds ' . trim( (string) $block['innerHTML'] ) . ', a shortcode with no block to convert it to';
		}
		if ( 'core/html' === $name ) {
			return 'part of the text could only be kept as raw HTML, not as blocks';
		}
		// A plugin's block may save its own shortcode; only core text blocks would leave one as prose.
		if ( 0 === strpos( $name, 'core/' ) && acme_has_inline_shortcode( (string) ( $block['innerHTML'] ?? '' ) ) ) {
			return 'a shortcode sits inline in a ' . $name . ', where it cannot become a block of its own';
		}
		$reason = acme_raw_block_refusal( (array) ( $block['innerBlocks'] ?? array() ) );
		if ( '' !== $reason ) {
			return $reason;
		}
	}
	return '';
}
```

`acme_has_inline_shortcode()` matches the project's own known-shortcode list, not every
bracket. Why so strict: LCB first shipped `[lcb_legacy_row]` passthroughs, and one page came
out as 20 shortcodes in 24 blocks. Editable in name only, so it was reverted.

## Helpers you will need

Each of these was written in project code on LCB or NEIT. Copy the shape; check first whether a
newer Block Alchemy ships it.

| Helper | What it does | Why |
| --- | --- | --- |
| `acme_section_group( $classes, $children, $extra )` | `Blocks::group()` with the partial's classes and `style.spacing.blockGap = '0'` | Core's flow layout gives every child after the first a top margin the legacy CSS never had (LCB measured 21px and 9px shifts). An attribute, not a CSS reset, so it binds only converted groups and the editor shows 0. |
| `acme_section_linked_image( $image, $href, $target )` | A `core/image` with `href`, `linkTarget` and `sizeSlug`, saved the way core saves it | `Blocks::image()` has no link; partials often wrap images in anchors. |
| `acme_section_repeater_links( $data, &$mapped )` / `acme_section_button_grid( $links )` | Reads a button repeater the way the theme's helper did, including separator labels, into `core/buttons` | Several layouts share one repeater shape; separators become labels before each set. |
| `acme_section_text_blocks( $html, &$notices )` | `Html::to_blocks()` returning nothing for a value that trims to empty | Matches the theme's "print nothing when empty" behavior. |
| `acme_section_heading_refusal( $text, $field )` | Refuses a heading field holding block markup or HTML a heading can't carry | An `<h2>` typed into a text field renders as nested markup; refuse instead of flattening it. |
| `acme_compose_<layout>( $data )` | Builds the block tree from normalized data | Shared with pattern files (below). |

## Teach the HTML converter about the site

| Filter | Use it for | LCB / NEIT example |
| --- | --- | --- |
| `block_alchemy_html_verbatim` | Markup that would become `core/html` but has a block: provider iframes, widget snippets | Issuu iframe → `core/embed` with the document URL (222 rows); SightMap iframe → `core/embed` via a custom embed handler; Reputation.com snippet → `lcb/reputation-widget` |
| `block_alchemy_pre_html_element` | The theme's own wrapper divs pasted back from rendered pages | `.description-text`, `.bullet-points`, `.content-row`, `.inner` → a zero-gap group with the same classes, **only** when the div has exactly those classes and nothing else |
| `block_alchemy_shortcode_block` | A plugin shortcode with a block of its own | Real3D Flipbook shortcode → `r3dfb/embed` (46 rows). A shortcode stored alone in its own field is simpler: LCB's contact form converter parses the `[gravityform id=…]` field straight into `gravityforms/form` attributes |
| `block_alchemy_known_shortcodes` | Every tag the conversion must recognize | Without it the tag becomes a paragraph of brackets, silently |

Match narrowly. An embed handler that matches "any iframe" converts things nobody checked; match
the exact provider URL shape and the exact sizes the template used, and let everything else
refuse.

For an iframe provider with no oEmbed, register a `wp_embed_register_handler()` that prints the
same iframe, and emit `Blocks::embed( $url, 'embed-handler', 'rich' )`. Provider options in the
iframe query string (Issuu's logo toggle, YouTube's `rel=0`) are lost — report them as notices
and list them in the sign-off.

## Shared compose functions (NEIT)

Pattern files call the same `acme_compose_<layout>()` as the converter, so a hand-inserted
pattern and a converted section can't drift apart:

```php
// sections/stats.php
function acme_compose_stats( array $data ) { /* builds the tree */ }
function acme_convert_stats( array $data, array $context ) {
	return array( 'block' => acme_compose_stats( $data ), 'notices' => Fields::report_unmapped( $data, array( 'title', 'items' ) ) );
}

// patterns/stats.php — serialize_blocks( array( acme_compose_stats( $example ) ) )
```

## Pin the UUID salt (NEIT)

Blocks that need ids (slides, accordion panes, modals, tabs) take `Blocks::stable_uuid( $seed )`,
seeded by `block_alchemy_uuid_salt`. Pin the salt to a project string on day one and never change
it. If converters existed before Block Alchemy, pin it to the salt they already used — NEIT pins
`neit-acf-`. A changed salt makes a re-run rewrite every converted block (no longer idempotent);
fixtures that record ids catch it.

## Writing refusals, notices and removals

- **Refuse** (`blocked`) when converting would change what a visitor sees and you can't make it
  faithful: a populated image whose attachment is gone, an unrecognized option value, a gap the
  theme won't render, a field with markup a block can't hold. Write the reason for a person
  deciding what to do: `the hero image is set but its attachment no longer exists`, not
  `invalid data`. `scan` groups identical reasons, so ninety refusals read as one decision.
- **Notice** when it converted but not identically: a dropped provider option, an unrendered
  but populated field (`Fields::report_unmapped( $data, $consumed, $ignored )`), a `<span>` that
  became a `<p>`. Every notice that changes markup goes on the sign-off list.
- **Remove** (`removed`, `post_meta` rows only) when the row prints nothing today — a layout no
  longer in the field group, an empty band. It counts as converted and is reported.
- **Ignore** (`$ignored` in `report_unmapped`) only fields no template reads.

When some referenced posts are unpublished (relationship or post-object fields), NEIT drops
those cards with a notice — the query loop only returns published posts, matching what's on
offer — but still refuses when *every* referenced post is unpublished, since that leaves an empty
section.

## Carry what the page depends on

- **Anchors.** A section rendered as `<section id="row-3">` has in-page links and menus pointing
  at it. Set `tagName` and `anchor` on the group; `<h2 id>` in WYSIWYG becomes the heading's
  anchor.
- **Visibility and other block attributes** on ACF blocks (`blockVisibility`, `className`,
  `align`, `metadata`) — Block Alchemy carries the replaced block's own; for child blocks your
  converter consumes, carry theirs through `block_alchemy_preserved_attributes`, or a hidden pane
  is published by the conversion.
- **JavaScript behavior.** Read the theme's slider, modal, tabs and accordion JS, and set the
  block's attributes to match (see `block-mapping.md`). Write down what the block can't do —
  LCB's slider can't drop the first photo on phones — and put it on the sign-off list.

## Fixtures

One directory per converter, recorded from real instances, plus one `expect_blocked` case per
refusal reason. LCB carries 59. Record the description as what the case covers
("real instance from staging; covers: nested repeater, empty image"). `attachments`, `terms`
and `meta` in the JSON let fixtures run with no database. Fixtures can't stub posts, so a
converter that queries posts (Advanced Query Loop cards) may only be able to fixture its
refusal; cover its conversion with a local run and the editor check instead.

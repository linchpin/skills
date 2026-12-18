# Foundations, the render gate and the editor

Phases 1 and 2. Nothing here converts a post; it makes converting one safe. Code below uses
`acme_` as the project prefix — use the project's own.

## Phase 1 — Block foundations

Converted sections are only as faithful as the theme's block support. Land these before any
converter, as one PR (LCB-1835 is the reference):

| Piece | Why | Owner |
| --- | --- | --- |
| `theme.json` built from the existing SCSS tokens (palette, font sizes, spacing, content and wide widths) | Converters set preset slugs (`backgroundColor`, `var:preset|spacing|50`); without them the attributes resolve to nothing | [`wp-design-tokens`](../../wp-design-tokens/SKILL.md) |
| Block styles that reproduce legacy visuals — button variants, separators, list styles | Lets a converter say `is-style-outline` rather than carry a one-off class | the theme |
| A Full Width template (or template part) that drops the legacy content wrapper | Section partials usually render outside `.entry-content`; converted groups need the same room | the theme |
| Editor styles and fonts loading in the editor iframe | Parity in the editor, not only on the front end; editors judge the conversion there | the theme |
| Block plugins the mapping needs, required in Composer: linchpin-blocks, Advanced Query Loop, icon-block, form plugins | A converter that emits a block whose plugin is inactive produces `core/missing` | `composer.json` |
| Theme CSS mapping legacy button classes onto `.wp-block-button__link` | Core buttons carry core classes; the legacy look has to follow them | the theme |

Check `settings.spacing.blockGap` (or `appearanceTools: true`). Without block gap support a
`blockGap` attribute is saved and ignored; Block Alchemy's `Layout::gap_support()` reports it.
LCB turns block gap on and zeroes it per section group instead (see `converter-patterns.md`).

**Exit check:** a new block-editor post, using the Full Width template, with a heading,
paragraph, buttons and a group in each palette color, looks like the theme in the editor and on
the front end.

## Phase 2 — Make one post type convertible

### Turn the block editor on for that post type only

Classic Editor is a site-wide switch, and the rest of the site still wants it until each post
type is converted. Narrow it; don't deactivate it.

```php
/**
 * Allow the block editor for converted post types, whatever Classic Editor is set to.
 *
 * Both keys are set: with "allow users to switch editors" on, a stale per-post
 * classic-editor flag would otherwise reopen a converted post in the classic editor.
 */
function acme_block_editor_for_converted_types( $editors, $post_type ) {
	if ( in_array( $post_type, acme_converted_post_types(), true ) ) {
		return array(
			'block_editor'   => true,
			'classic_editor' => false,
		);
	}
	return $editors;
}
add_filter( 'classic_editor_enabled_editors_for_post_type', 'acme_block_editor_for_converted_types', 10, 2 );

/**
 * Classic Editor's own __return_false runs at priority 100; this must run after it.
 */
function acme_use_block_editor_for_converted_types( $enabled, $post_type ) {
	return in_array( $post_type, acme_converted_post_types(), true ) ? true : $enabled;
}
add_filter( 'use_block_editor_for_post_type', 'acme_use_block_editor_for_converted_types', 200, 2 );
```

A post type that doesn't declare `supports => editor` (common for CPTs whose content was all
ACF) needs it added, and `show_in_rest => true`, or the block editor won't open.

### Print converted content through one helper

The legacy template loops the flexible field and never calls `the_content()`. After conversion
the sections are blocks in `post_content`, so something must print them — and only for posts
that were actually converted.

```php
/**
 * Whether Block Alchemy converted this post.
 *
 * Not has_blocks(): a post can hold block content in the main editor and
 * flexible rows underneath, and has_blocks() would blank the rows on every one.
 */
function acme_is_block_converted( $post_id ) {
	return class_exists( '\Block_Alchemy\Persistence\Backup' )
		&& \Block_Alchemy\Persistence\Backup::was_converted( (int) $post_id );
}

/**
 * The one call a template makes: converted content, or the legacy field.
 */
function acme_render_sections( $field = 'flexible_content', $post_id = 0 ) {
	$post_id = $post_id ? (int) $post_id : get_the_ID();

	if ( acme_is_block_converted( $post_id ) ) {
		if ( get_the_ID() === $post_id ) {
			the_content();
		} else {
			echo apply_filters( 'the_content', get_post_field( 'post_content', $post_id ) ); // phpcs:ignore -- core filter.
		}
		return;
	}

	acme_display_flexible_content( $field, $post_id ); // the theme's existing loop
}
```

Then make the legacy renderer itself return early for converted posts, so any template that
still calls it directly can't print the sections a second time. This matters most when meta is
kept (`keep_meta`), but do it regardless.

Where the theme renders sections on an action hook rather than in the template (for example
`add_action( '<theme>/main-content/after', … )`), the early return goes in that callback.

If a template already prints `the_content()` *and* the flexible field (hybrid templates, the
posts page), don't fold `the_content()` into the shared loop — it would print twice. Call the
helper only where the template printed the field alone.

### Template allowlist

The post type alone is not enough. On LCB, 192 of 244 posts of the converted type used a second
page template; a post-type-only gate would have converted them and rendered nothing.

```php
/**
 * Templates that print converted content, by post type. '' is the default template.
 * A template is added here in the same change that moves it to acme_render_sections().
 */
function acme_block_alchemy_templates() {
	return array(
		'community' => array( '', 'template-community-landing.php' ),
	);
}
```

The converter wrapper (see `converter-patterns.md`) refuses any post whose type and template
aren't listed, with a reason naming both. Fixtures have no post (`post_id` 0) and skip the check.

### Section position

`post_meta` output is appended to `post_content` by default. If the theme rendered the field
*above* the content, filter `block_alchemy_post_meta_position` to prepend, or the page reorders
the moment the meta stops rendering.

If the sections rendered **outside** the content column entirely — full width below a sidebar
layout, say — appending them puts them inside the main column. NEIT's answer: wrap each
converted section in a small project block (`neit/full-width-section`), and on the templates
with that slot, take the top-level wrappers out of `the_content` and print them in the slot,
through `the_content`'s filters. Anywhere else the block renders in place. Plan this in Phase 2;
it is a template change, not a converter one.

### Other code that reads the field

Grep for every reader of the field, not only the renderer: row counts used for alternating
stripes or "is this the last section" logic, conditionals that add body classes when a layout is
present, feeds or search indexing that read sub-fields. Each one changes behavior when the meta
is deleted on write. Move each to the converted equivalent (block presence, a class on the
group) in the same PR as the gate.

**Exit check:** an unconverted post renders byte-identical to before; a post converted with one `convert --post=<id> --write`
on a local copy renders its sections exactly once, opens in the block editor, and a post of a
non-allowlisted template is refused by `scan` with the template named.

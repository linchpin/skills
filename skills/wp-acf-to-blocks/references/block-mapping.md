# Section-to-block mapping

Targets proven on LCB or NEIT. Before relying on one, check the block is registered on the
site and at the version the project pins — `wp eval 'echo implode( "\n", array_keys( WP_Block_Type_Registry::get_instance()->get_all_registered() ) );'`
on the local copy. A converter that emits an unregistered name (a typo in `linchpin/…`
included) passes fixtures and shows `core/missing` in the editor.

**Order of preference:** core block → a linchpin-blocks block → the owning plugin's block → a
small new project block. A new block only when nothing above fits; that decision goes through
[`wp-implementation-choice`](../../wp-implementation-choice/SKILL.md) and the build through
[`wp-block-conventions`](../../wp-block-conventions/SKILL.md).

| Legacy section | Target | Proven on | Watch for |
| --- | --- | --- | --- |
| WYSIWYG / text section | `Html::to_blocks()` into core blocks, inside a zero-gap group carrying the partial's classes | LCB `one_column_text`, `full_width_wysiwyg`; NEIT `intro-text` | Shortcodes, pasted theme wrappers, iframes, pasted block delimiters. Tables become `core/html`, which refuses under the real-blocks rule. |
| Two or three columns of text | `core/columns` + `core/column`, or zero-gap groups with the legacy grid classes | LCB `two_column_text`, `three_column_text_blocks` | Column gap needs block gap support; core stacks columns below 782px, which may not match the legacy breakpoint. |
| Text beside an image | groups with the partial's classes when the legacy CSS owns the layout (what LCB and NEIT both did), or `core/media-text` | LCB `text_with_image`, `text_with_image_alt_style`; NEIT `content-media` | Image side alternation driven by row index in the template — carry it as a class per row. |
| Text over a background image | `core/cover`, or a group with `Style::background()` | LCB `text_with_background_image`; NEIT `testimonial` | `core/cover` omits the dim class at `dimRatio` 50; a focal-point field maps onto `focalPoint`. |
| Photo grid / gallery | `core/gallery` with `core/image` children | LCB `photo_grid` | Missing attachments are refused, not dropped. |
| Carousel / slider | `linchpin/slider-controller` + `linchpin/slide` | LCB `photo_carousel`, `text_with_slider` | Copy the Swiper or Slick settings: LCB sets `autoRotateDelay` from the per-slide timer (theme default 5000) and `loopSlides`. |
| Gallery or video in a popup | `linchpin/modal` + `linchpin/modal-trigger`, `is-style-lightbox`, `autoplay` | LCB `video_modal`, `image_gallery_side_by_side`; NEIT `highlight_video` | LCB needed linchpin-blocks 2.10.0 for lightbox and autoplay. The modal loads its video on open where a legacy reveal loaded with the page; playback isn't testable in an automated browser, so check it by hand. |
| Tabs | `linchpin/tabs` + `tabs-menu` / `tabs-menu-item` + `tabs-panes` / `tabs-pane` | — | Children are consumed by the parent converter — declare them in `consumed`. Stable UUIDs per pane. |
| Accordion / FAQ | `linchpin/accordion` + `linchpin/accordion-pane`, `core/details` for a no-JS disclosure, or `core/accordion` where the site's WordPress registers it | NEIT `acf/accordion` | Single- vs multi-open, heading level, per-item colors. NEIT routes its attribute set through a filter so the team changes it once and re-runs. |
| Headline + copy + buttons | group + `core/heading` + `core/paragraph` + `core/buttons` | LCB button grid; NEIT `featured-ctas` | Button repeaters with separator labels. Link lists becoming `core/button` add a `.wp-block-button` wrapper — selectors still match the anchor, but flex and spacing now apply to the wrapper (sign-off item). |
| Card grid | zero-gap core groups with legacy classes, or `linchpin/cards` + `linchpin/card` | LCB `cta_grid_with_text`, `three_column_text_blocks`; NEIT `link-blocks` | Linked images need a helper; `Blocks::image()` has no link. |
| Hand-picked posts (relationship / post object) | `core/query` with Advanced Query Loop `post__in` (and `post__in` ordering) + `core/post-template`, cards via a binding source or a small dynamic block | LCB `featured_articles_with_text`; NEIT `program-cards`, `featured-articles` | `core/query` has no `include`; Advanced Query Loop must be active or the converter refuses. Unpublished references drop with a notice. The post template's `ul > li` may need `display: contents` to keep the legacy flex items. |
| Stats / numbers | core group + paragraphs (proven); `linchpin/counter-group` + `linchpin/counter` when the numbers animate (not yet used in a conversion) | NEIT `acf/stats` | Icon fonts don't carry over; use icon-block. A `<span>` highlight becomes a `<p>` (sign-off item). |
| Jump / in-page navigation | core groups and links to the section anchors (proven); `linchpin/section-nav` is a candidate, not yet used in a conversion | NEIT `jump-section` | The anchors it targets must survive conversion. |
| Plugin form | The plugin's own block (`gravityforms/form`) | LCB `contact_form` | Raw script embeds (HubSpot) have no block: refuse. |
| Embed iframe (Issuu, Vimeo, YouTube) | `core/embed`; a custom embed handler where there's no oEmbed | LCB Issuu (222 rows), SightMap | Provider query options are lost (Issuu's logo, YouTube `rel=0`). |
| Map | `core/embed` via a handler, or a small project block | LCB `map_with_bullet_points`, `lcb/google-map-embed` | API keys must not end up in saved markup. |
| Third-party widget with no block | A small project block | LCB `lcb/reputation-widget` | Build it only when nothing in core, linchpin-blocks or the plugin fits. |
| Alert / notice banner | zero-gap group + paragraph with the legacy classes | LCB `slim_alert_banner` | Often site-wide rather than per post — check whether it belongs in a template part instead. |
| Hero / banner fields on every post | Usually **not** a converter: a template part or block template reading the fields, or a pattern for new posts | Wheaton (assessed) | Per-post hero fields feeding a template are configuration until the theme becomes a block theme. |

## Block Alchemy builders worth knowing

`Blocks::group`, `empty_group`, `columns`/`column`/`empty_column`, `cover`, `media_text`,
`gallery`, `image`, `embed`, `list_block`/`list_item`, `details`, `heading`, `paragraph`,
`buttons`/`button`, `separator`, `spacer`/`spacer_block`, `query`, `dynamic`, `bound`,
`void_block`, `leaf`, `container`, `stable_uuid`. `html()` and `shortcode()` exist but violate the
real-blocks rule. For a block with no builder, read its `save()` in
`wp-includes/js/dist/block-library.min.js` before emitting markup, and prefer adding a builder
to Block Alchemy over hand-writing markup in a converter.

## Mirroring JavaScript behavior

For every interactive section, open the theme's JS (often `site.js` or a per-component file)
and list each option it passes to the library, with the default it relies on. Map each to the
block's attribute. Anything without an attribute goes on the sign-off list as a behavior change,
e.g. "the first photo is no longer hidden on phones", "the video loads on open, not with the
page". Behavior can't be fixture-tested; check each in a browser on the first converted post.

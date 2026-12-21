---
name: wp-html-rendering
description: Choose and review the PHP rendering approach for HTML in Linchpin WordPress plugins, themes and dynamic blocks. Use when writing a render.php template, reviewing output escaping, replacing HTML concatenation, adding attributes to existing markup, or deciding whether to use the WordPress HTML API.
version: 1.0.0
allowed-tools: Read Grep Glob
---

# WordPress HTML rendering

Make each dynamic value easy to trace from its source to its output context. Review
the rendered result with WordPress running, including the markup that filters change.

## When to use

- Writing a plugin view, theme template or dynamic block renderer.
- Changing the links, classes or accessible names in HTML that another component owns.

**Not this skill:** [Block structure and registration](../wp-block-conventions/SKILL.md)
and [WordPress test setup](../wp-plugin-testing/SKILL.md) have their own workflows.

## Owns

Linchpin's choice of rendering approach and the evidence required when changing HTML.
Use Core's [escaping guidance](https://developer.wordpress.org/apis/security/escaping/)
for the individual functions.

## Preflight

1. Read the project instructions, plugin or theme headers and supported WordPress
   versions in CI. Verify each Core method against the lowest version supported.
2. Find the source of the markup and its consumers. Record the wrapper, classes,
   hooks, link behavior and accessible names that callers depend on.
3. Identify the available integration and browser tests. Report any missing runner
   and which behavior you could not verify.

## Procedure

1. **When Core owns the element, start with its renderer.** For a media attachment,
   prefer [wp_get_attachment_image()](https://developer.wordpress.org/reference/functions/wp_get_attachment_image/)
   so responsive sources, image dimensions and filters survive. Preserve a URL-only
   path if the project supports external images. Check the result when metadata is missing.
2. **When the project owns the structure, use a readable template.** Prepare the data
   first. Keep tags visible and escape dynamic values at the output site. Avoid
   assembling nested tags and conditional attributes through string concatenation.
   Build the complete URL, including any placeholder substitutions, before escaping it.
   Use `esc_url()` for a printed URL, `esc_attr()` for ordinary attribute values and
   `esc_html()` for plain text. Define what to show if a URL is rejected.
3. **When changing existing HTML, use the HTML API.** Use
   [WP_HTML_Tag_Processor](https://developer.wordpress.org/reference/classes/wp_html_tag_processor/)
   for tag and attribute edits. Use [WP_HTML_Processor](https://developer.wordpress.org/reference/classes/wp_html_processor/)
   when the match depends on nesting. Match the intended element, validate names
   and values for their purpose, pass unescaped values to `set_attribute()` and return
   `get_updated_html()`. Preserve the original on a missing match or unsupported parse
   when the change is optional. For required filtering, enforce the allowlist separately.
4. **Verify the contract.** Use real WordPress integration tests to inspect the rendered
   tags. Cover quotes, ampersands, literal markup in labels, rejected URL schemes,
   query strings and missing data. Verify preserved attributes, link names and any
   relevant filters. For visible changes, compare the affected editor and frontend
   views before and after, including a narrow viewport. Explain intentional differences.

## Guardrails

- Never parse or rewrite HTML tags with regex or string replacement. Replacing a
  token in a URL before rendering is a data transformation.
- Use `wp_kses()` with the intended allowlist for untrusted rich HTML. Use
  `wp_kses_post()` only when post HTML is the intended policy. An attribute fragment
  is a different context. Avoid filtering an entire trusted template to compensate
  for unescaped fields.
- The HTML API does not establish permissions or sanitize an entire document. Keep
  attribute names under application control. Check access to protected data before
  rendering it.
- If a needed method is unavailable at the supported minimum, choose a compatible
  Core API or a tested fallback. Preserve the project's minimum version.

## Done

- [ ] Each output value has a clear context and each helper's escaping contract is respected.
- [ ] Existing classes, responsive behavior, and accessible names were checked.
- [ ] The PR records tests, visual differences and any gaps in verification.

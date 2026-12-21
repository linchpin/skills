# Test shapes

The three kinds of test a coverage suite holds, as YAML for `validate_test` and `save_test`.
Target names are examples; use the project's own, and add any that are missing first.

## Naming and layout

- Every test sits directly in `suites/<suite>/` (for example `suites/nightly/`), because a
  suite is its directory.
- Page tests: path `suites/<suite>/page-<slug>.test.yaml`, name `Page: <path>`. Use
  `page-home` for `/`, and join nested slugs with `-` (`/about/team/` → `page-about-team`).
  The name carries the path, so comparing the site with the suite is a string match.
- Menu tests: one per menu panel, `menu-links-<panel>.test.yaml`, plus one that opens the
  menu and checks every panel shows.
- Form guards: `<form>-guard.test.yaml`.
- A menu that differs by size gets a set of menu tests per layout, with the layout in the
  file and test names: `menu-mobile-links-<panel>.test.yaml`, "Menu (mobile): …".

## Viewports

A run opens every test at each viewport the project runs at by default. Page tests and form
guards name no viewports: they hold at every size, and each viewport keeps its own baselines.
Menu tests name the viewports their menu exists at, when it doesn't exist at all of them.
Check with `inspect_page` and `viewport` which menu each size shows.

```yaml
name: "Menu (mobile): opens and shows every category"
suite: nightly
viewports: [mobile, tablet]        # the toggle exists only on narrow screens
visualCompare: false
ariaTarget: menu.flyout
steps:
  - goto: "{{baseUrl}}/"
  - click: header.menuToggle
  - expect: present
    target: header.menuOpen
```

A desktop hover or inline menu gets the same tests with `viewports: [desktop]`. A site that
shows one flyout menu at every size, like the examples below, leaves `viewports` out.

## Page test

One per live page. The ARIA baseline is scoped to `main`, so header churn doesn't fail
every page. Visual comparison stays on.

```yaml
name: "Page: /about/"
description: Nightly check that /about/ loads, with ARIA and visual baselines of its main content.
suite: nightly
ariaTarget: page.main
steps:
  - goto: "{{baseUrl}}/about/"
  - expect: visible
    target: page.main
```

The `goto` fails the test if the page answers 4xx or 5xx, so no status step is needed.

## Menu open test

Opens the menu and shows each panel. Its ARIA baseline covers the open menu, the only
place a menu link's name or presence is compared.

```yaml
name: "Menu: opens and shows every category"
suite: nightly
visualCompare: false
ariaTarget: menu.flyout
steps:
  - goto: "{{baseUrl}}/"
  - click: header.menuToggle
  - expect: present
    target: header.menuOpen        # e.g. the toggle with [aria-expanded="true"]
  - expect: count
    target: menu.tabs
    count:
      equals: 7
  - click: menu.tab.build
  - expect: visible
    target: menu.panel.build
  # …one click and one expect per panel
```

## Menu links test (one per panel)

Clicks each live link in one panel. After every click: the address, then `main` visible
(which proves the new document has parsed), then the not-found marker absent. Checking the
marker before `main` can read the old page and pass on a 404.

```yaml
name: "Menu: Support links reach their pages"
description: Opens the flyout menu and clicks each link in the Support panel whose page exists. Request support is left out until its page exists.
suite: nightly
visualCompare: false
ariaCompare: false
steps:
  - goto: "{{baseUrl}}/"
  - click: header.menuToggle
  - expect: present
    target: header.menuOpen
  - click: menu.tab.support
  - click: menu.link.concierge
  - expect: url
    value: /support/
  - expect: visible
    target: page.main
  - expect: absent
    target: page.notFound          # WordPress: { css: "body.error404" }
  # …repeat from goto for the panel's next link, at most about three per test
```

Name in the description each link left out and why, so the next coverage pass knows to add
it once the page ships.

## Form guard test

Proves the form is protected and refuses an empty submission. Validation fails, so nothing
is sent. Comparisons are off: an error state isn't a baseline. It runs on every environment,
production included. A test that really submits the form needs the site's test keys, so it
goes in its own suite (for example `suites/form-submits/`) mapped only to the environments
that have them, and starts by checking the test key is present so it stops anywhere else.

```yaml
name: "Contact form: refuses an empty submission"
suite: nightly
visualCompare: false
ariaCompare: false
steps:
  - goto: "{{baseUrl}}/contact/"
  - expect: visible
    target: contact.form
  - expect: present
    target: contact.captcha        # the Turnstile/hCaptcha container inside the form
  - click: contact.submit
  - expect: visible
    target: contact.errors         # Gravity Forms: "#gform_wrapper_<id> .gform_validation_errors"
  - expect: absent
    target: contact.confirmation
```

## Targets that recur

| Target | Definition | Note |
| --- | --- | --- |
| `page.main` | `{ role: main }` | |
| `page.notFound` | `{ css: "body.error404" }` | WordPress adds the class on its 404 template |
| `header.menuOpen` | toggle selector + `[aria-expanded="true"]` | Proves the menu opened. Avoid the button's name: it often flips between "Open" and "Close" |
| Menu tabs and panels | `{ role: tab, name: …, within: <tablist> }`, `{ role: tabpanel, name: … }` | Names match as substrings, so scope with `within` |
| Links in a panel | `{ role: link, name: …, within: <panel> }` | |

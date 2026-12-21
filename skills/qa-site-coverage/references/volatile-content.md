# Volatile content

Anything the site changes on its own fails the ARIA comparison and flags the visual one on
every run, until people learn to ignore the suite. Flag each such element once, on its
target, with `ignoreInComparisons: true`. The runner masks it in the screenshot and hides it
from the ARIA snapshot for every test, and steps that use the target are unaffected.

## How to find it

1. `inspect_page` the same path twice, a few seconds apart, and diff the two ARIA
   snapshots. Anything that differs is volatile.
2. Grep the page's HTML for `autoplay`, `autoRotate`, `interval`, `rotation`, `random` and
   `data-swap`. Timers are often declared in data attributes or an Interactivity API
   context.
3. After the first two runs on an environment, read any ARIA change that nobody made.

## What to flag

| Kind | Examples | Target |
| --- | --- | --- |
| Random per page load | Footer slogans and CTA headings, testimonial picks, a client logo set | The block's wrapper, e.g. `[data-block="<ns>/<block>"]` |
| On a timer | Logo grids that swap a logo every few seconds, autoplay hero carousels | The carousel or grid wrapper. Hiding the whole carousel is better than a flaky baseline |
| Live data | Platform status badges, visitor counters, "open now" | The badge block, which often appears in both menu and footer, so let it match many |
| Dates | Footer copyright year, which fails every page on January 1 | XPath is allowed for this: `//p[contains(., '©')]` |

## What not to flag

- **Content an editor changes on purpose** (a new heading, a reworded paragraph). That is
  what the baseline is for: a person approves the change.
- **A list of latest posts.** Expect a structure change when a post is published, and
  approve it. Flagging the query block would hide every listing on the site.
- **Hostnames that differ by environment.** Baselines are per environment, seeded on
  production and copied to the others, so a host in a link is approved once per
  environment, not flagged.

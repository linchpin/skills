---
name: qa-site-coverage
description: Keep a site's Linchpin QA suite (qa.linchpin.com, over the QA MCP) in step with the site — list its published pages and menu links, compare them with the suite's page and menu tests, draft and validate tests for live pages that have none, report tested pages and menu links that now 404, then run the suite to seed baselines and prove it stable. Use when pages ship, move or go away, when asked to "add QA tests for the new pages" or "set up a nightly QA suite for this site", or when a nightly run fails because a page is gone. Not for exploring a site for bugs by hand — use `web-qa`.
when_to_use: Also when someone says "does the suite cover the whole site", "the menu changed, update the tests", "which pages have no tests", "a page test started 404ing", or "seed the baselines for the new suite".
version: 0.1.0
allowed-tools: Read Grep Glob
---

# QA site coverage

A site's QA suite drifts the day after it is written: pages ship, slugs change, menu links
point at pages nobody built. This skill keeps the suite a faithful record of what the site
*actually* serves. Every live page has a test, every live menu link is clicked through, and
everything else is reported to the people who own the site rather than hidden or failed.

The suite is the record. Each page test names its path, so the next run of this skill
compares the site with the suite directly and needs no separate inventory.

## When to use

- Building a site's first nightly suite on the QA platform.
- After a release that added, moved or removed pages or menu links.
- When a nightly run fails because a tested page or menu link now 404s.
- On a schedule (weekly, or after each deploy) once a person trusts the report.

**Not this skill:** exploratory QA of a feature — [`web-qa`](../web-qa/SKILL.md). Driving a
browser by hand — [`browser-automation`](../browser-automation/SKILL.md). Mapping the suite
into the nightly maintenance run — [`maintenance-onboarding`](../maintenance-onboarding/SKILL.md).

## Owns

Canonical for: the crawl → compare → write → seed loop; how page, menu and form-guard tests
are shaped ([`references/test-shapes.md`](references/test-shapes.md)); which content to leave
out of comparisons ([`references/volatile-content.md`](references/volatile-content.md)); and
what is reported instead of deleted.
Defers: filing site findings and the task key → [`task-tracking`](../task-tracking/SKILL.md);
nightly mapping → [`maintenance-onboarding`](../maintenance-onboarding/SKILL.md).

## Preflight

| Look for | Tells you | If missing |
| --- | --- | --- |
| QA MCP `whoami` | Permissions. You need `tests:read`, `write`, `run` and `inspect` | Stop and say which is missing. A grant changed mid-session needs a new session |
| `get_project` | Environments and base URLs, existing targets, storage mode | Wrong slug: `list_projects` |
| `list_tests` (suite) and `list_runs` | What is tested today and how it has been doing | An empty suite is fine; this is a first build |
| Which environment the nightly run tests | Where "live" is decided (usually development) | Ask; don't assume production |
| `<base>/wp-json/wp/v2/pages?per_page=100&_fields=link,slug` on a public environment | The published pages. Page through `X-WP-TotalPages` | Not WordPress, or REST blocked: use `sitemap.xml`; failing that, ask for the page list |

An environment behind Cloudflare Access can't be fetched with `curl`. Use `inspect_page`,
which signs in with the environment's configured service token.

## Procedure

1. **Inventory before changing anything.** Report the project's targets (with
   `inspect_page` checks: matched, missing, ambiguous), tests and recent runs. Name what
   looks stale. Nothing gets retired without the person. → The person has seen what exists.
2. **Crawl what is live.** For each published page, request its permalink on the nightly
   environment and keep the 200s. A published page can still 404 at its own address (a
   rewrite conflict). That's a finding, not a test. For menu links, read the rendered HTML
   of the home page: an `inspect_page` ARIA snapshot shows only the open menu panel, so a
   flyout's other links never appear in it. → A list of live paths, and a list of menu
   links with each link's status.
3. **Compare with the suite.** A live page with no test gets a drafted page test. A tested
   page that now 404s, and a menu link to a page that doesn't exist, are **reported**, never
   deleted or quietly dropped. A link that misses a page published at another address
   (`/team/` when the page is `/about/team/`) is reported as a wrong link. Missing pages are
   site work, not QA failures. → Three lists: to add, to report, unchanged.
4. **Targets.** Prefer role and name, then label, then CSS. Check each new target's markup
   on **every** environment before saving: a saved target can't be edited or removed, and a
   wrong one can only be replaced under a new name. Flag volatile content with
   `ignoreInComparisons`
   ([`references/volatile-content.md`](references/volatile-content.md)). → `inspect_page`
   with `targetNames` shows each new target matched on every environment.
5. **Write the tests.** Shapes and naming are in
   [`references/test-shapes.md`](references/test-shapes.md). Run `validate_test` on each, show
   the person the targets and tests, and save only after they approve. Every test goes
   directly in `suites/<suite>/`. → `list_tests` with the suite lists every test.
6. **Seed and prove.** Run the suite once on each environment. The first run seeds each
   test's ARIA baseline there; visual baselines wait for a person to approve them on the
   run page, so list them. Then run twice more on the nightly environment. A test that fails
   once in three is flaky: fix it before it goes nightly. → Two consecutive runs where every
   failure is a known, reported site problem.
7. **Hand off.** File the findings through [`task-tracking`](../task-tracking/SKILL.md). Add
   to an existing task before opening a new one. Ask before mapping the suite into a nightly
   run, and before turning on the project's "Fail tests on visual differences" gate. → The
   person has the findings, the baselines to approve, and the open decisions.

## Guardrails

- **Never** delete, retire or rewrite a test to make a run green. A page that is gone is
  reported, and a person decides. The QA MCP has no delete tool, and that's deliberate.
- **Never** submit a form that would send anything. A form test submits empty and expects
  the validation errors. A real submission needs the site's test keys on a non-production
  environment, which is a site change to ask about first.
- **Never** approve baselines yourself. Approval is a person's judgment in the run page.
- **Never** enter credentials or weaken an environment's Access policy to reach it. If the
  configured sign-in fails, stop and report it.
- **Never** turn on the visual fail gate before two consecutive clean runs with approved
  visual baselines.
- If the runner misreports a page (a form's CAPTCHA read as a bot check, a 404 that the
  browser shows as fine), report the platform bug. Don't bend the test around it.

## Gotchas

- **A suite is a directory, matched exactly.** A test in `suites/nightly/pages/` belongs to
  the suite `nightly/pages`, not `nightly`.
- **A click navigation isn't status-checked.** A `goto` fails on a 4xx unless its `status`
  says otherwise, but a click that lands on a 404 doesn't. Assert the not-found marker is
  absent after every click-through. `expect: response` passes validation, but the runner
  doesn't support it.
- **Long tests stall.** In Browser Run, a test with many click-throughs can hang on a
  click's "visible, enabled and stable" wait, and a timeout is never retried. Keep each
  menu test to a few click-throughs (one per panel), and expect the open state after
  opening a menu.
- **Baselines are per environment.** Development and production differ by hostname, so each
  seeds its own.
- **`inspect_page` fails outright on a 404.** Check a suspect path's status another way.
- **Slugs can differ between environments** after a change that hasn't synced down yet.
  Report the divergence; don't pick a side in the test.
- **Probing a Pressable site from a local browser** needs the browser's real Chrome major
  version in the user agent, or Pressable answers 403 "Checking your browser...".

## Done

- [ ] The inventory was shown before any change.
- [ ] Every live page on the nightly environment has a page test, named by its path.
- [ ] Every live menu link is clicked through by a menu test; every broken one is reported.
- [ ] New targets match on every environment; volatile content is flagged.
- [ ] Every test passed `validate_test` and was saved with the person's approval.
- [ ] One run per environment, then two consecutive runs on the nightly environment with
      only known, reported failures.
- [ ] The person has the list of visual baselines to approve and the site findings, filed
      via `task-tracking`.

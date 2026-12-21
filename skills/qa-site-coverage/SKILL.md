---
name: qa-site-coverage
description: Keep a site's Linchpin QA suite (qa.linchpin.com, over the QA MCP) in step with the site — list its published pages and menu links, compare them with the suite's page and menu tests, draft and validate tests for live pages that have none, report tested pages and menu links that now 404, then run the suite to seed baselines and prove it stable. Use when pages ship, move or go away, when asked to "add QA tests for the new pages" or "set up a nightly QA suite for this site", or when a nightly run fails because a page is gone. Not for exploring a site for bugs by hand — use `web-qa`.
when_to_use: Also when someone says "does the suite cover the whole site", "the menu changed, update the tests", "which pages have no tests", "a page test started 404ing", "the mobile menu isn't tested", or "seed the baselines for the new suite".
version: 0.3.0
allowed-tools: Read Grep Glob
---

# QA site coverage

A site's QA suite drifts the day after it is written: pages ship, slugs change, menu links
point at pages nobody built. This skill keeps the suite a faithful record of what the site
*actually* serves. Every live page has a test, every live menu link is clicked through, and
everything else is reported to the people who own the site rather than hidden or failed.

The suite is the record. Each page test names its path, so the next run of this skill
compares the site with the suite directly and needs no separate inventory.

**One suite for every environment, written from production.** Production is where a site's
tests start. Development and staging run the same tests: only the base URL changes (from
the environment), plus per-environment variables, or which suites run there. A development
site is usually a nightly copy of production's database, so after each sync it shows
production's content. Build on production, then confirm the other environments match it.

**Every test runs at each of the project's viewports.** A run opens each test once per
viewport the project runs at by default (`get_project` lists them, with `defaultOn`),
typically Desktop, Tablet and Mobile. A page test holds at every size and names no viewports.
A test of something that exists only at some sizes, such as a toggle menu on narrow screens
or a hover menu on wide ones, names them with a top-level `viewports` list.

## When to use

- Building a site's first nightly suite on the QA platform.
- After a release that added, moved or removed pages or menu links.
- When a nightly run fails because a tested page or menu link now 404s.
- On a schedule (weekly, or after each deploy) once a person trusts the report.

**Not this skill:** exploratory QA of a feature — [`web-qa`](../web-qa/SKILL.md). Driving a
browser by hand — [`browser-automation`](../browser-automation/SKILL.md). Mapping the suite
into the nightly maintenance run — [`maintenance-onboarding`](../maintenance-onboarding/SKILL.md).

## Owns

Canonical for: the crawl → compare → write → seed loop; writing one suite for every
environment from production; which tests are narrowed to which viewports; how page, menu and form-guard tests
are shaped ([`references/test-shapes.md`](references/test-shapes.md)); which content to leave
out of comparisons ([`references/volatile-content.md`](references/volatile-content.md)); and
what is reported instead of deleted.
Defers: filing site findings and the task key → [`task-tracking`](../task-tracking/SKILL.md);
nightly mapping → [`maintenance-onboarding`](../maintenance-onboarding/SKILL.md).

## Preflight

| Look for | Tells you | If missing |
| --- | --- | --- |
| QA MCP `whoami` | Permissions. You need `tests:read`, `write`, `run` and `inspect` | Stop and say which is missing. A grant changed mid-session needs a new session |
| `get_project` | Environments and base URLs, viewports and which run by default, existing targets, storage mode | Wrong slug: `list_projects` |
| `list_tests` (suite) and `list_runs` | What is tested today and how it has been doing | An empty suite is fine; this is a first build |
| The production environment in `get_project` | Where the suite is written from: "live" means live on production | No production environment: ask which environment is the source |
| Which environment the nightly run tests | Where the suite runs each night, often development synced from production | Ask; it changes where you prove stability, not where you write |
| `<production>/wp-json/wp/v2/pages?per_page=100&_fields=link,slug` | The published pages. Page through `X-WP-TotalPages` | Not WordPress, or REST blocked: use `sitemap.xml`; failing that, ask for the page list |

An environment behind Cloudflare Access can't be fetched with `curl`. Use `inspect_page`,
which signs in with the environment's configured service token, or the host's WP-CLI for
the page list. A development copy is a fallback for listing pages only, and only right
after its sync: it can lag production by a day or hold pages production has dropped.

## Procedure

1. **Inventory before changing anything.** Report the project's targets (with
   `inspect_page` checks: matched, missing, ambiguous), tests and recent runs. Name what
   looks stale. Nothing gets retired without the person. → The person has seen what exists.
2. **Crawl what is live.** For each published page, request its permalink on production
   and keep the 200s. Then check the same paths on the other environments; a path that
   differs is a finding about that environment, not a reason to change the test. A published page can still 404 at its own address (a
   rewrite conflict). That's a finding, not a test. For menu links, read the rendered HTML
   of the home page: an `inspect_page` ARIA snapshot shows only the open menu panel, so a
   flyout's other links never appear in it. Then `inspect_page` the home page with
   `viewport` set to each default viewport, to see which menu each size shows: often a
   toggle on Mobile and Tablet and an inline or hover menu on Desktop. → A list of live
   paths, a list of menu links with each link's status, and which menu each viewport shows.
3. **Compare with the suite.** A live page with no test gets a drafted page test. A tested
   page that now 404s, and a menu link to a page that doesn't exist, are **reported**, never
   deleted or quietly dropped. A link that misses a page published at another address
   (`/team/` when the page is `/about/team/`) is reported as a wrong link. Missing pages are
   site work, not QA failures. → Three lists: to add, to report, unchanged.
4. **Targets.** Prefer role and name, then label, then CSS. Check each new target's markup
   on **every** environment, and at every viewport a test using it runs at (`inspect_page`
   with `viewport`), before saving: a saved target can't be edited or removed, and a
   wrong one can only be replaced under a new name. Flag volatile content with
   `ignoreInComparisons`
   ([`references/volatile-content.md`](references/volatile-content.md)). → `inspect_page`
   with `targetNames` shows each new target matched on every environment.
5. **Write the tests once, for every environment.** Shapes and naming are in
   [`references/test-shapes.md`](references/test-shapes.md). Every `goto` starts with
   `{{baseUrl}}` and every `expect: url` is a path, so the environment supplies the host. A
   value that differs by environment goes in a per-environment variable. A test that can
   run only on some environments (a real form submission that needs the site's test keys)
   goes in its own suite, mapped only to those environments. Never put it in the shared
   suite with a first check that fails everywhere else. A test of UI that exists only at
   some sizes names them: `viewports: [mobile, tablet]` for a toggle menu, `[desktop]` for
   a hover menu. Name only viewports that are on by default, or the nightly run leaves the
   test out (`notRun` says why). Run `validate_test` on each, show
   the person the targets and tests, and save only after they approve. Every test goes
   directly in `suites/<suite>/`. → `list_tests` with the suite lists every test, and the
   shared suite can pass on every environment.
6. **Seed and prove, production first.** Run the suite on production. The first run seeds
   each test's ARIA baseline there, one per viewport; visual baselines wait for a person to
   approve them on the run page, so list them by viewport. Baselines are kept per environment, so a person then copies
   production's to the other environments (the project's Environments tab, "Copy
   baselines"; structure is opt-in). Never let a synced development seed its own baselines
   from content that is about to be replaced. Then run twice more on the nightly
   environment. A test that fails once in three is flaky: fix it before it goes nightly.
   A test that fails at one viewport only is a layout finding at that size, reported with
   the viewport (`get_run` names each run's), unless the test shouldn't run there: then
   narrow it.
   → Two consecutive runs where every failure is a known, reported site problem.
7. **Hand off.** File the findings through [`task-tracking`](../task-tracking/SKILL.md). Add
   to an existing task before opening a new one. Ask before mapping the suite into a nightly
   run, and before turning on the project's "Fail tests on visual differences" gate. → The
   person has the findings, the baselines to approve, and the open decisions.

## Guardrails

- **Never** delete, retire or rewrite a test to make a run green. A page that is gone is
  reported, and a person decides. `trash_test` (restorable for 30 days) is for after that
  decision, never to clear a failure.
- **Never** submit a form that would send anything. A form test submits empty and expects
  the validation errors. A real submission needs the site's test keys on a non-production
  environment, which is a site change to ask about first, and its tests live in their own
  suite mapped only there.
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
- **Viewports multiply a run.** Three default viewports make three runs per test: three
  times the browser time, the baselines and the failures to read. A project made before
  viewports runs Desktop only by default; turning Tablet and Mobile on is the project
  owner's call, not this skill's.
- **`viewports` names only what the project has.** `validate_test` refuses an unknown name,
  and a test narrowed to viewports a run doesn't use is left out of it with the reason in
  `notRun`, not failed.
- **Baselines are per environment, and per viewport.** Each environment compares against its own, so seed
  production first and copy production's to the others. A structure copy carries absolute
  link addresses: a site whose internal links include the host shows those as differences
  on the other environments, and a person approves them there once.
- **`inspect_page` fails outright on a 404.** Check a suspect path's status another way.
- **Slugs can differ between environments** after a change that hasn't synced down yet.
  The test follows production; report the divergence.
- **Probing a Pressable site from a local browser** needs the browser's real Chrome major
  version in the user agent, or Pressable answers 403 "Checking your browser...".

## Done

- [ ] The inventory was shown before any change.
- [ ] Every live page on production has a page test, named by its path.
- [ ] The shared suite uses `{{baseUrl}}` and paths only; environment-only tests sit in their
      own suite.
- [ ] Every live menu link is clicked through by a menu test; every broken one is reported.
- [ ] Tests of UI that exists only at some sizes (toggle menus, hover menus) name their
      `viewports`; every other test runs at every viewport.
- [ ] New targets match on every environment; volatile content is flagged.
- [ ] Every test passed `validate_test` and was saved with the person's approval.
- [ ] Baselines seeded on production and copied to the other environments by a person, then
      two consecutive runs on the nightly environment with only known, reported failures.
- [ ] The person has the list of visual baselines to approve and the site findings, filed
      via `task-tracking`.

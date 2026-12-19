# Overrides and conflict floors — the recipe

The detail behind step 4 of `SKILL.md`: how a transitive fix is written, where it goes, how it
fails, and when it comes out. Most advisories on a Linchpin repo are **transitive**. The
vulnerable package sits three levels down and nothing in `package.json` names it, so the fix
has to name it for the first time.

## Why the manifest and never the lock file

A lockfile-only fix works on the day it lands and then stops being anyone's decision.

- **It is invisible in review.** The change is a few hundred lines of lock churn. Nobody can
  tell from the diff that a security floor exists.
- **The manifest still allows the vulnerable version.** The parent's range admits it. A lock
  taken from the wrong side of a merge conflict, or a dedupe that settles on a shared lower
  version, brings it back with no signal.
- **Both bots produce exactly this by default.** Dependabot's security PRs only ever edit the
  lock file. Measured on `mantle` in September 2026, eight of ten open ones were already moot
  by the time anyone looked. Renovate's `vulnerabilityAlerts` defaults to
  `rangeStrategy: "update-lockfile"`, so its `[SECURITY]` PRs are lockfile-only too whenever
  the range already admits the fix. [`repo-settings.md`](repo-settings.md) sets it to `bump`.

An override or a `conflict` entry is a line in the manifest that says *this version, because of
this advisory*. It is a floor, not a dependency to keep current, so nothing moves it but the
next advisory.

## npm — the range-keyed override

```json
"overrides": {
	"ws@>=7.0.0 <7.5.10": "^7.5.10",
	"ws@>=8.0.0 <8.17.1": "^8.17.1"
}
```

An override key may carry a version range, and npm applies the entry only to a dependency
whose **declared** range overlaps it (`getEdgeRule` in `@npmcli/arborist`'s
`override-set.js` checks `semver.intersects` against the parent's spec, not the resolved
version). That makes the key do the work the old *name the parent* rule did, better:

- **It touches only vulnerable copies.** A parent that asks for `ws ^8.18.0` never overlaps
  `>=8.0.0 <8.17.1`, so its copy is left alone. An unkeyed `"ws": "^8.17.1"` would rewrite it,
  and would drag a parent on `ws ^7` onto 8.x.
- **It covers every parent, including one added later.** linchpin.com carried `ws` under six
  parents, one nested entry each; two keyed entries cover all of them, and a seventh parent
  that arrives next month is covered without anyone noticing it arrived.
- **It retires itself.** Once no parent's declared range overlaps the key, npm stops applying
  it. Leaving it in a little too long costs nothing (see [Retiring an entry](#retiring-an-entry)).
- **It says which advisory it answers.** The key is the vulnerable range, the value the first
  patched version.
- **Renovate never touches it.** The key is not a valid package name, so Renovate's npm
  manager skips it (`skipReason: invalid-name`). No routine bumps, and none of the misread
  security bumps described below.

The rules that keep it surgical:

- **One key per affected major**, each valued at that major's own first patched version. A
  single `"ws@<8.17.1"` overlaps `ws ^7.3.1` too, and forces those copies onto 8.x.
- **A `^` range of the first patched version.** Never a pin: an exact version is a ceiling as
  well as a floor, and holds the tree below the next advisory's fix. Never latest either.
- **Nest under a parent only when that parent needs something different.** The usual case is
  a major with no patched release: CVE-2026-41907 affects `uuid` below 11.1.1, `sockjs` asks
  for `uuid ^8.3.2`, and 8.x has no fix, so moving it to 11.x is a compatibility claim about
  that one parent: `"sockjs": { "uuid@<11.1.1": "^11.1.1" }`. Keep the range in the nested key
  too, so the entry still retires itself.
- **An unkeyed entry under a parent** (`"sockjs": { "uuid": "^11.1.1" }`) is the form this
  standard used until December 2026. It still works, but Renovate reads it and it never
  retires itself. Key it when you next touch it: `"sockjs": { "uuid@<11.1.1": "^11.1.1" }`
  applies to exactly the same edges while the parent still admits a lower version, so the
  tree does not change.
- **Sometimes the parent itself is what's stuck.** `markdownlint-cli` pinned an old
  `minimatch` *and* an old `markdown-it`. Overriding `markdownlint-cli` to `^0.49.1` cleared
  three advisories in one entry, on a combination upstream actually ships. Reaching inside it
  (`"markdownlint-cli": { "minimatch": … }`) fixed the same advisory but emitted a lock file
  `npm ci` rejected. When a newer parent release fixes the chain, aim at the parent.
- **A package you also declare directly** has to be referenced as `"$<pkg>"` in the override,
  or npm refuses with `EOVERRIDE`. That rule belongs to
  [`wp-plugin-dependency-audit`](../../wp-plugin-dependency-audit/SKILL.md).

### Where the entry goes

npm reads `overrides` **only from the root `package.json`** of an install. If the repo uses
`workspaces`, every entry goes in the root, and one in a workspace's `package.json` does
nothing. If the repo has a second, separate npm project with its own lock file (a `blocks/`
build, for instance), that project is a root too and needs its own copy. In October 2026,
`linchpin-blocks` carried the `sockjs → uuid` override at the root only, and the `uuid` alert
stayed open against `blocks/package-lock.json`.

### Applying it — and the silent failure

```bash
npm install          # writes the override into the lock
npm ls <pkg>         # every copy under that parent at or above the patched version?
npm ci               # the lock is consistent with package.json (EUSAGE if not)
npm audit            # the advisory is gone
```

npm does **not** re-resolve a nested entry that is already locked, so a newly added override
can do nothing at all. On `mantle`'s `blocks/` project, four of five took and one silently
didn't. If `npm ls` still shows a vulnerable copy, regenerate the lock file for that root with
the tool. Never edit it by hand. Say so in the PR, because the lock diff will be broader than
one package.

### What Renovate does with an override

Renovate's npm manager extracts `overrides` **recursively** and tracks each unkeyed entry as a
dependency with `depType: "overrides"` (`lib/modules/manager/npm/extract/common/overrides.ts`
upstream). The shared preset disables every one of them, so Renovate raises no routine bump; a
disabled entry still gets a `[SECURITY]` fix, as its own PR, never automerged
([`repo-settings.md`](repo-settings.md)). A range-keyed entry is skipped outright. Lock-file
maintenance still refreshes overridden packages along with everything else, inside each
override's range. An override PR without `[SECURITY]` in its title comes from a repo whose
config predates this or undoes it: close it and fix the config.

Renovate reads an unkeyed override's locked version from the top-level `node_modules/<name>`
lock entry only. That goes wrong two ways:

- **It misses a fix.** When npm nests the overridden copy under its parent, Renovate assumes
  the newest version the override's range allows and raises nothing for a fix that range
  already admits. Raise the floor by hand.
- **It forces a major.** Where two majors are installed, it credits the top-level copy to an
  entry pinned on the other one. In a December 2026 dry run on ideainfanttoddler, a `ws`
  advisory fixed in 8.23.4 rewrote `"webpack-bundle-analyzer": { "ws": "^7.5.14" }` to
  `^8.23.4`, a major its parent does not accept.

A range-keyed entry has neither problem, because Renovate never reads it.

## Composer — the `conflict` floor

Composer has no `overrides`, and doesn't need one: the root `composer.json` already wins over
every transitive constraint. Ban the vulnerable range:

```json
"conflict": { "vendor/pkg": "<1.2.3" }
```

```bash
composer update vendor/pkg --with-all-dependencies
composer audit
```

Prefer this to adding the package to `require`. It claims no direct dependency, and it is a
floor rather than a pin, so the solver takes any newer version and Renovate has nothing to
bump. It is the mechanism `roave/security-advisories` is built from.

If the parent's constraint can't reach the patched version, the update fails to resolve. Then
the parent is what has to move: update it through
[`dependency-updates`](../../dependency-updates/SKILL.md), or stop per the skill's guardrails.

## Retiring an entry

An override comes out when **no parent's own declared range admits the vulnerable version any
more**, or when the parent has left the tree.

**A range-keyed entry applies that test itself.** npm stops applying it once no declared range
overlaps the key, so it is inert from that day, and removing it is cleanup rather than a
security decision. `npm explain <pkg>` lists every parent's declared range; the entry can come
out once none of them overlaps the key:

```bash
npm explain ws | grep -E '^ws@| from '                      # every declared range for ws
node -e 'console.log(require("semver").intersects("^8.18.0", ">=8.0.0 <8.17.1"))'   # false: inert
```

**An unkeyed entry needs the check by hand.** `linchpin/actions`' `check-overrides` reusable
workflow finds the candidates: it removes each
entry from a scratch manifest, re-resolves the lock, and reports *still needed*, *redundant*
(the tree already resolves a safe version without it) or *dangling* (the package has left the
tree). *Dangling* can come out. *Redundant* is only a candidate, because a lock file that
happens to resolve high today is exactly what this standard does not rely on. Apply the test
below before removing one.

```bash
npm ls <parent>                                        # still here, and at what version?
npm view <parent>@<installed version> dependencies.<pkg>   # its own range for the package
```

If that range's floor is at or above the patched version, delete the entry, run `npm install`,
then repeat the four checks above. A clean `npm audit` with the entry gone is the proof.

For a Composer floor, `composer why vendor/pkg` lists every constraint on the package. When
none of them admits the vulnerable range any more, the `conflict` entry is redundant and can
go.

## Failure modes

| Symptom | Cause | Fix |
| --- | --- | --- |
| `npm ci` fails with `EUSAGE`, lock out of sync | The override changed resolution and the lock was not regenerated cleanly | Regenerate the lock for that root with the tool |
| `npm audit` still lists the advisory | A locked nested entry wasn't re-resolved, or a second parent brings it in | `npm explain <pkg>`; add the missing parent, or regenerate the lock |
| Alert still open after merge | Another root's lock file (`blocks/`) still has the copy | Add the entry in that root |
| `EOVERRIDE` | The override clashes with a direct dependency's spec | Reference it as `"$<pkg>"` |
| The parent breaks at build or runtime | The override crossed the parent's major | Stop: replace the parent, wait for upstream, or document the risk on the alert |
| Copies on another major moved too | One key spans several majors (`"ws@<8.17.1"` overlaps `ws ^7`) | One key per affected major, each with its own patched version |
| A range-keyed entry does nothing | No parent's declared range overlaps the key: it is already inert, or the key's range is wrong | `npm explain <pkg>`; widen the key to the advisory's real range, or remove the entry |

# Onboarding a WP Engine site

WP Engine sites can be enrolled. The same 19 checks apply, with these differences.
Platform minimums: api.linchpin.com v1.7.0, linchpin/actions v4.30.0 (`v4`), Sisyphus
0.29.2.

## What differs from Pressable

| Step | On WP Engine |
| --- | --- |
| 1. Dev | An install WP Engine labels **Development** (User Portal, or the api's `GET /maintenance/hosts/wpengine/installs/<name>` → `development: true`). It has to be on the **same WP Engine account** as production, and it can't be staging or any install that takes `develop` or feature work, because the sync overwrites it every night. Most WP Engine clients have only staging: a dev install has to be created first. |
| 2. Environment type | Don't set it by hand. WP Engine regenerates `wp-config.php` on every files copy, so a hand-set `WP_ENVIRONMENT_TYPE` is lost. Deploy to Dev's **Environment type (WP Engine)** step writes `development` before Safety Net, and only when the api confirms the install is a development one. It needs the org secrets `DEPLOYMENTS_API_CLIENT_ID`/`_SECRET` through `secrets: inherit`. |
| 3. Mantle | No clone constant is needed: Mantle reconnects a copy whose hostname it already knows (MANTLE-686). |
| 4–5. Status route | Dev's `/wp-json/safety-net/v1/status` must answer without a login. Turn off WP Engine's password protection on dev, or, behind Cloudflare Access (`*.linchpin.dev`), bypass that exact path. Ghost Inspector then needs a way past any login on dev: HTTP auth in the suite for WP Engine's password, or the Cloudflare Access bypass for Ghost Inspector on `*.linchpin.dev`. |
| 10. Repository | `vars.HOST=wpengine`. Each GitHub environment has `INSTALL_NAME`, `SITE_URL`, `BRANCH` and `ENVIRONMENT`, and the repository has `SSH_KEY` (the private key). There's no `SITE_ID`, `SSH_USER` or `SSH_HOST`. Remove any `deploy-wpengine-develop.yml` that deploys to the dev install, so that only maintenance deploys there. `deploy.yml`'s `do_backup` is Pressable-only. |
| 11. Enroll | Enroll on platform.linchpin.com (Maintenance › enroll), as for every other site. A new enrollment takes the host its site has an id for, so production must be registered in api.linchpin.com with its `wpengine_install_name`. Dev and staging are **install names** (for example `<client>dev`), not Pressable ids. Enrolling creates the site's environment records in the api. Then draw the map and pick the dev record whose host reads "WP Engine <install>". |
| 12. Environments | Check that dev has exactly **one** development record under production in api.linchpin.com. A stray second record used to make Test fail with "name one by id". Sisyphus 0.29.2 asks for the map's nightly target by id, so it's harmless now, but pick the right one (with the WP Engine host) in the map. |
| 14. Suites | The map's suite picker suggests a suite only when its name contains the site's name and a role word: name them "<Site> - Production / - Staging / - Develop". |

## What a WP Engine night does

The api asks WP Engine for **two copies**, the files first and then the database.
1. The files copy replaces dev's whole filesystem, which wipes the environment type and Safety Net.
2. The sync waits (`awaiting_safety_net`), and Sisyphus starts Deploy to Dev
   (`…:<run>:sync_safety_net`) to put both back.
3. Only then does the database copy run, followed by Cleanup.

Expect three Deploy to Dev runs on the first night (Safety Net, sync, deploy) and two after
that.

## Gotchas

- WP Engine's SSH gateway mangles quoted commands. Use `ssh <install>@<install>.ssh.wpengine.net 'bash -s' <<'EOF' … EOF`
  or `wp eval-file -`. The WordPress root is `~/sites/<install>`.
- `getenv("WPENGINE_ACCOUNT")` in PHP gives the install name (it isn't set in the SSH shell).
  `_wpeprivate/config.json`'s `WPENGINE_SITES_ENVIRONMENT` reads `unspecified` everywhere,
  so don't rely on it.
- WP Engine's gateway can refuse SSH from an IP (`Connection refused`, for every install) after
  heavy use. Deploys run from GitHub's runners and aren't affected.
- Run now fails Preflight while Run nightly is off ("enrolled but not enabled"). Enable it first,
  then run.
- Sisyphus's release runs Plugin Check, which fails when "Tested up to" falls behind the
  newest WordPress.

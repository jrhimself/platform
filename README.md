# platform

Central shared repository for every repository on the personal account `jrhimself`. The repository is [`jrhimself/platform`](https://github.com/jrhimself/platform). Today it holds reusable GitHub Actions workflows and Dependabot defaults. It may hold more shared things later.

A caller invokes a workflow with a few lines. This repository holds no secrets, no hostnames, and no application details. Callers pass those at runtime, if they need them at all.

The account has no GitHub Pro and no GitHub Advanced Security. Private repositories cannot use CodeQL or GitHub secret scanning. Public repositories can.

## Pinning

Pin a caller to a release tag:

```yaml
uses: jrhimself/platform/.github/workflows/security.yml@v1
```

`v1` does not exist until the owner tags the merge commit of the first version. This repository does not create tags or releases.

A tag can move. After a release is trusted, a caller can pin that tag's commit SHA instead. Third-party actions inside these workflows are already pinned to a full commit SHA, with the release in a trailing comment. The Semgrep image and the ZAP image are pinned by digest.

Dependabot groups minor and patch updates for npm (`deps`) and GitHub Actions (`ci`). See [`templates/dependabot.yml`](templates/dependabot.yml). Hash pins stay valid only when the version comment matches the commit, which is the comment format Dependabot updates.

## Recommended pipeline

How an application repository puts these workflows together. GitHub bills every job of a private repository per started minute, so every check runs once: on the pull request, and not again after the merge. For the same reason the security checks of a private repository share one job.

| Workflow | Runs on | What | Example |
| --- | --- | --- | --- |
| CI | `pull_request` | The application's own `check` (lint, tests, build), then `e2e.yml` only when `check` is green | [`examples/ci.yml`](examples/ci.yml) |
| Security | `pull_request`, every Monday | `security.yml` | [`examples/private-caller.yml`](examples/private-caller.yml) |
| Deploy test | `push` to `main`, or by hand for a branch | Deploy, smoke check, then `zap-baseline.yml` after a deploy of `main` | [`examples/deploy-test.yml`](examples/deploy-test.yml) |
| Deploy prod | tag `v*`, or by hand on `main` | Tests and build once more, deploy, smoke check, then the tag and the release | [`examples/deploy-prod.yml`](examples/deploy-prod.yml) |
| Dependabot automerge | `workflow_run` of the check workflows | `dependabot-automerge.yml`: merges a Dependabot pull request with only patch and minor updates, or majors named in `allow-major`, once every check is green | [`examples/dependabot-automerge.yml`](examples/dependabot-automerge.yml) |
| Security release | after an automerge, a lockfile change on `main`, every Deploy prod, every Monday | `security-release.yml`: a fix in a package that ships goes to production as a patch release, with a rollback when the deploy fails | [`examples/security-release.yml`](examples/security-release.yml) |

- **A merge deploys, it does not check again.** The pull request already checked that code. Test always shows what the next release will be.
- **Only docs changed.** `check` compares the merge commit with its base (`fetch-depth: 2`) and reports green within seconds when only Markdown or `docs/` changed; `e2e` is then skipped. Decide this in the job, not with `paths-ignore`: a required check whose workflow never starts blocks the merge.
- **Smoke check after every deploy.** [`templates/smoke.sh`](templates/smoke.sh) sends a few requests and fails on an unexpected status or a missing text. In Deploy prod it runs before the tag and the release, so a version that does not answer is not recorded as released.
- **Releasing by hand.** Deploy prod started by hand reads the version from `package.json`, stops when that tag exists, and creates the tag with `gh release create --target` after the deploy. A tag made with `GITHUB_TOKEN` starts no new workflow run, so it does not deploy twice. This suits an agent session that may start workflows but cannot push tags.
- **Dependencies keep themselves current.** Dependabot opens the pull requests, `dependabot-automerge.yml` merges the safe ones, and `security-release.yml` releases a merged fix for a shipped package. A person only sees what needs a decision: an issue or a pull request with the label `handwerk`.
- **No hostnames in the repository.** The deploy examples read the site from repository variables (`TEST_URL`, `PROD_URL`). The deploy command is the application's own; the examples use Wrangler.

## security.yml

[`.github/workflows/security.yml`](.github/workflows/security.yml) runs on `workflow_call`.

| Input | Default | Role |
| --- | --- | --- |
| `visibility` | required | `public` or `private`. Checked against the event payload when GitHub sends one. |
| `node-version` | `22` | Node.js used by the CodeQL job. |
| `working-directory` | `.` | Lockfile and Semgrep root. `.` covers a whole monorepo. |
| `codeql` | `true` | CodeQL when `visibility` is `public`. Ignored for `private`. |
| `codeql-languages` | `javascript-typescript` | CodeQL language ids. |
| `scorecard` | `true` | OpenSSF Scorecard when `visibility` is `public`. Ignored for `private`. |
| `semgrep-config` | `p/javascript p/typescript` | Semgrep registry configs. |

Optional secrets, both safe to omit:

| Secret | When it matters |
| --- | --- |
| `gitleaks_license` | Organization accounts, where upstream gitleaks-action requires a license. Personal accounts leave it empty. |
| `scorecard_token` | A PAT with extra read scope. Without it, Scorecard uses the workflow token and the Branch-Protection check is inconclusive. |

Checks. In a public repository each one is a job of its own; in a private repository they are steps of the job `checks` ([Public and private](#public-and-private)).

| Check | Runs | Failure |
| --- | --- | --- |
| gitleaks | Always | A secret in the commits of a `pull_request` or `push`. `workflow_dispatch` and `schedule` scan the tree the action checks out. |
| dependencies | Always | OSV finds a high or critical vulnerability, or it does not write a results file. Medium, low, and unscored findings are printed and do not fail the job. |
| semgrep | Always | Any finding from the configured JavaScript and TypeScript packs. Metrics are off, and no Semgrep token is set. |
| actionlint | Always | Invalid workflow syntax. |
| zizmor | Always | A workflow audit finding. Annotations are on. Code scanning upload is off, so private repositories and Dependabot do not need Advanced Security. |
| codeql | `visibility: public` and `codeql: true` | The analysis itself errors. Findings are uploaded to code scanning and do not fail the job by themselves. |
| scorecard | `visibility: public` and `scorecard: true` | The Scorecard run errors. The numeric score does not fail the job. Results are published to the OpenSSF API only on a push to the default branch. |

`working-directory` does not apply to gitleaks, CodeQL, Scorecard, actionlint, or zizmor. Those read the whole repository.

Call this workflow from `pull_request`, `push`, `workflow_dispatch`, or `schedule`. gitleaks-action rejects other event names.

### Public and private

`visibility: public` adds CodeQL (`github/codeql-action`) and OpenSSF Scorecard (`ossf/scorecard-action`). `visibility: private` skips both. Passing `public` for a private repository fails the preflight job before CodeQL starts, because a free private repository cannot upload CodeQL results. Passing `private` for a public repository fails `checks` before any check starts.

| | `public` | `private` |
| --- | --- | --- |
| Jobs | `preflight`, then one job per check | `checks`: validate the inputs, then every check as a step |
| Name on a pull request | `security / gitleaks`, `security / semgrep`, … | `security / checks`; the other names show as skipped |
| Billed | Nothing | 1 or 2 minutes a run. Separate jobs cost 6: GitHub rounds every job up to a whole minute |

(The part before the slash is the caller's own job name.)

In `checks` a check also runs after an earlier one failed, so one run shows every finding. The job is red when any check failed or did not run, and its last step, `Result`, puts the result of each check in the run summary and names the failed ones in an annotation.

Two things follow from the shared job:

- **A branch rule of a private repository must require `security / checks`**, not `security / gitleaks` and the like. GitHub counts a skipped required check as passed, so a rule with an old name would let everything through. Branch rules on a private repository need GitHub Pro.
- The tools share one runner and one token, `contents: read` and `pull-requests: read`. The public jobs stay separated from each other.

The scripts exist once: the public jobs define them with a YAML anchor (`run: &name |`) and `checks` repeats them (`run: *name`). The version and the inputs of an action are written in both places, so change both.

For a public repository, turn on **Secret scanning** and **Push protection** under Settings → Code security. Those are repository settings, not workflows, and they are not available on a private repository without GitHub Advanced Security. gitleaks covers committed secrets on both kinds of repository.

### Dependabot

Dependabot pull requests do not receive repository secrets. Every secret in these workflows is optional and `required: false`. An empty license or an empty Scorecard token does not fail the run.

Dependabot's token is read-only. CodeQL still analyzes the code and skips the SARIF upload. Scorecard still runs and skips the SARIF upload. gitleaks does not try to comment on the pull request. ZAP does not open an issue.

### Permissions

A caller that sets `permissions` puts a ceiling on the called workflow. Grant every scope the jobs you run declare:

- Every caller: `contents: read`, and `pull-requests: read` for gitleaks on pull requests.
- Public CodeQL: also `actions: read` and `security-events: write`.
- Public Scorecard: also `id-token: write` (publish) and `security-events: write` (SARIF upload).

A private caller grants the public scopes too: GitHub checks the permissions of every job in the called workflow at startup, also of the jobs it then skips.

A caller that omits `permissions` uses the permissions declared on each job in the reusable workflow.

### Caller

A public Node monorepo, from [`examples/public-caller.yml`](examples/public-caller.yml):

```yaml
jobs:
  security:
    uses: jrhimself/platform/.github/workflows/security.yml@v1
    with:
      visibility: public
      node-version: "22"
      working-directory: .
    secrets:
      gitleaks_license: ${{ secrets.GITLEAKS_LICENSE }}
      scorecard_token: ${{ secrets.SCORECARD_TOKEN }}
```

A private repository uses the same job with `visibility: private` and can omit both secrets. The full private caller is [`examples/private-caller.yml`](examples/private-caller.yml): every pull request and every Monday, not again on a push to `main`. A public caller keeps `push` to `main`, because Scorecard publishes its results only on a push to the default branch.

## e2e.yml

[`.github/workflows/e2e.yml`](.github/workflows/e2e.yml) installs dependencies, installs Playwright browsers, runs a command, and uploads the HTML report even when the tests fail.

| Input | Default |
| --- | --- |
| `node-version` | `22` |
| `working-directory` | `.` |
| `install-command` | `npm ci` |
| `command` | `npx playwright test` |
| `playwright-install-args` | `--with-deps` |
| `report-path` | `playwright-report` |
| `artifact-name` | `playwright-report` |

`working-directory` is the directory of `package.json`. Use `e2e` when that folder is its own package. When the lockfile is at the repository root and the tests live in `e2e/`, keep `working-directory` as `.` and set `command` to `npx playwright test --config e2e/playwright.config.ts`.

The HTML report is uploaded only when Playwright writes it. In `playwright.config`, use an HTML reporter that does not open a browser, or CI will wait on that server:

```ts
reporter: [["html", { open: "never" }], ["list"]],
```

There is no npm cache. `npm ci` runs on every job, which keeps fork and Dependabot runs from depending on a cache write. The workflow reads no secrets. A test that needs a token of its own has to be started by a caller job that has that token; this workflow cannot see it.

## zap-baseline.yml

[`.github/workflows/zap-baseline.yml`](.github/workflows/zap-baseline.yml) runs `zaproxy/action-baseline` against `target-url`.

| Input | Default | Role |
| --- | --- | --- |
| `target-url` | required | Absolute `http` or `https` URL. |
| `fail-on-high` | `false` | Report-only unless this is `true`, in which case a High alert fails the job. |
| `artifact-name` | `zap-baseline` | Artifact holding the HTML, Markdown, and JSON reports. |

Medium, low, and informational alerts do not fail the job. The URL is an input so nothing about a deployed application is stored here. Dispatch it with a URL, or pass a preview URL from a deploy job. Do not commit the URL.

## dependabot-automerge.yml

[`.github/workflows/dependabot-automerge.yml`](.github/workflows/dependabot-automerge.yml) merges a Dependabot pull request by itself (squash) when all of these hold:

- the pull request is by Dependabot, open, not a draft, and aims at the default branch;
- every commit on it is by Dependabot;
- every update in it is a patch or a minor version, or a major version of a dependency named in `allow-major`, read from the `updated-dependencies` block Dependabot writes in its commit message (a security update of an indirect dependency has no update type there; then the versions in the title decide);
- each workflow named in `workflows` has a successful run on the head commit, and every other workflow run, check run and commit status on it is green, skipped or neutral.

Anything else waits for a person. Any other major update, a red check, a commit by someone else, an update whose kind cannot be read, or a merge GitHub refuses gives the pull request the label `handwerk`, one comment that says why, and assigns it to the owner. The assignment is what makes GitHub mail them: a comment or an issue by a bot notifies only people who watch the repository. A check that is still running, a cancelled run or a conflict ends the job quietly: the next finished run, or Dependabot's own rebase, starts it again.

| Input | Default | Role |
| --- | --- | --- |
| `workflows` | required | The caller's check workflows by `name:`, comma-separated, for example `CI,Security`. |
| `pull-request` | empty | A pull request number for a run by hand. Empty: the pull request of the `workflow_run`. |
| `dispatch-after-merge` | empty | A workflow file in the caller to start on the default branch after a merge. |
| `allow-major` | empty | Dependency names, comma-separated, whose major updates merge by themselves too once every check is green. `*` matches any characters. Empty: every major waits for a person. |
| `assignee` | owner | Login that a `handwerk` pull request is assigned to. Empty: the owner of the repository when that is a user account; an organisation gets none. |
| `dry-run` | `false` | Decide and report only. |

The caller runs on `workflow_run` of its check workflows, so the job runs on the default branch with a token that can merge, also for a Dependabot pull request. It never checks out, builds or runs the code of the pull request: it reads the pull request, its commits and its checks through the API. zizmor reports `workflow_run` as a dangerous trigger; the example caller suppresses that finding on its trigger line and says why. A merge with `GITHUB_TOKEN` starts no `push` workflow, which is why `dispatch-after-merge` exists: `workflow_dispatch` is the one event that token may start. A pull request that changes a workflow file may be refused for the missing `workflows` permission; it then gets `handwerk` like any other refusal.

The example caller sets `allow-major: actions/*`: a major of an action GitHub publishes (`actions/checkout`, `actions/setup-node`) runs in the pull request's own CI, so green checks show the pull request's workflows work with it. Deploy workflows do not run on a pull request and meet the new version after the merge. Keep other names out unless the checks prove them as well; a major of a library can pass every test and still change behaviour.

GitHub's own auto-merge does not fit a free private repository: without branch protection there are no required checks for it to wait for.

## security-release.yml

[`.github/workflows/security-release.yml`](.github/workflows/security-release.yml) puts a security fix in a package that ships with the application into production by itself, as a patch release:

1. It compares the runtime dependencies (`npm audit --omit=dev --package-lock-only`) of the last release tag (`tag-prefix` plus `x.y.z`) with the default branch. An advisory the tag has and the branch no longer has is a fix that is not live yet. Development dependencies never ship and never start a release, so keep everything the application bundles in `dependencies`.
2. It releases only when every commit since that tag is by Dependabot or by this workflow, or changes only Markdown, `docs/`, `.github/` or a pattern in `ignore-paths`. Other work on the branch needs the owner's go: the run opens the issue **Beveiligingsfix wacht op een release** instead, and the next normal release takes the fix along.
3. It reads the live Worker version (`wrangler deployments status`), raises the patch version in `package.json` and `package-lock.json`, adds a `### Security` section to `CHANGELOG.md`, pushes that commit to the default branch and starts the caller's deploy workflow by hand. That workflow tests, deploys, runs its smoke check and creates the tag and the release, as for any release.
4. When that run fails after production changed, it rolls the Worker back to the version from step 3 (`wrangler rollback`) and opens **Automatische beveiligingsrelease mislukt**. While that issue is open it does not try again. A release made of dependency updates has no database migration, so the code rollback is the whole rollback.

It also opens **Kwetsbaarheid in de app zonder oplossing** for a high or critical advisory in a shipped package without any fixed version, and **Beveiligingscheck liep vast** when it errors. Every issue carries the label `handwerk`, is assigned to the owner so that GitHub mails them, and closes by itself once its cause is gone, for example after the owner's own release.

| Input | Default | Role |
| --- | --- | --- |
| `cloudflare-account-id` | required | Account of the Worker. |
| `directory` | `.` | The `package.json` whose version is released, its `CHANGELOG.md` and the Worker config. |
| `lockfile-directory` | `directory` | Where `package-lock.json` is. When it differs, `directory` is an npm workspace in it. |
| `worker-config` | `wrangler.jsonc` | Production Wrangler config, relative to `directory`. |
| `tag-prefix` | `v` | `v` for `v1.2.3`, `portaal-v` for `portaal-v1.2.3`. |
| `deploy-workflow` | `deploy-prod.yml` | Needs `workflow_dispatch` and releases the version in `package.json`. |
| `ignore-paths` | empty | Extra fnmatch patterns that do not count as unreleased work. |
| `prod-url` | empty | Checked after a rollback. |
| `changelog-language` | `en` | `en` or `nl`. |
| `node-version` | `22` | |
| `assignee` | owner | Login that a `handwerk` issue is assigned to, as for `dependabot-automerge.yml`. |
| `dry-run` | `false` | Decide and report only: no commit, deploy, rollback or issue. |

The secret `cloudflare_api_token` is the caller's deploy token. Without it the workflow releases nothing, because it could not roll back. The commit is pushed with `GITHUB_TOKEN` straight to the default branch, which a free private repository allows; that push starts no workflow, and the deploy is started with `workflow_dispatch`.

## Dependabot template

Copy [`templates/dependabot.yml`](templates/dependabot.yml) to `.github/dependabot.yml`.

- npm and `github-actions`
- weekly, Monday, 06:00, `Europe/Amsterdam`
- minor and patch updates grouped into one pull request per ecosystem
- major updates left ungrouped, so `dependabot-automerge.yml` leaves them to a person, unless the caller names them in `allow-major`
- a cooldown of 7 days: a new version waits a week before Dependabot proposes it, so a broken or malicious release is usually found before `dependabot-automerge.yml` merges it; security updates do not wait
- majors of `@types/node` ignored: they describe a newer Node.js, not a fix, so they are raised by hand together with the Node.js version in CI and the runtime
- commit prefixes `deps` and `ci`

Duplicate the npm block with another `directory` when a repository has more than one lockfile root. This repository does not install that file: there is no package manifest here, and a live npm entry would fail.

## What stays in the application repository

These workflows do not replace an application acceptance suite. A Node test job that builds and runs the suite stays next to the code.

A denylist that must fail when its secret is absent stays in the application repository as well. This repository cannot hold that secret, and a reusable job that failed closed without it would be red on every fork and every Dependabot pull request.

## This repository

Shared files for `jrhimself` repositories live here. [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs actionlint and zizmor on the workflows in this repository. It does not call `security.yml`. There is no lockfile for OSV and no language for CodeQL to extract.

Every pull request adds its change to [`CHANGELOG.md`](CHANGELOG.md) under the date it is merged.

## First version

After this change is merged, tag that commit `v1` and publish the release from the GitHub UI or the `gh` CLI. Callers pinned to `@v1` stay dark until that tag exists. Do not tag from the pull request that adds the workflows.

## Limitations

- Private consumer repositories were not readable while these workflows were written. The end-to-end workflow matches a conventional npm Playwright layout, including a package in `e2e/`, and the command is overridable.
- `visibility` is an input. The first step (`preflight`, or `checks` for a private caller) rejects it when the event payload disagrees. A caller that lies, and whose event has no visibility field, can still request the public jobs.
- CodeQL findings do not fail the workflow. They show up in code scanning on public repositories, except on Dependabot pull requests, where the upload is skipped because the token cannot write security events.
- Scorecard does not fail on a low score. SARIF upload is best-effort so a repository with code scanning still turned off does not go red. Publishing to the OpenSSF API happens on a push to the default branch.
- OSV fails the job for high and critical CVSS scores (7.0 and above), and for a GitHub advisory severity of high or critical when the score is missing. Unscored advisories are listed and do not fail the job. The upstream action turns a missing lockfile into a warning and exit 0; this workflow still fails that case, because the results file is absent.
- Semgrep fails on any finding from the packs you configure, not only high severity. The registry has to be reachable. No application token is sent to Semgrep.
- gitleaks comments are disabled. A leak still fails the job and is in the log, with redaction. If the action cannot tell a personal account from an organization, upstream requires `gitleaks_license` and the job fails closed. That lookup uses the workflow token against the public user API.
- The ZAP action's own `fail_action` input fails on any alert, including warnings. This workflow leaves it false and fails only for High (`riskcode` 3) when `fail-on-high` is true. A scan that cannot reach the URL still fails.
- zizmor in `security.yml` allows `jrhimself/platform/*` to be pinned by tag. Every other action must be pinned by commit SHA. `ref-confusion` can still flag a tag that shares its name with a branch, so do not create a branch named `v1`.
- actionlint in a caller resolves `@v1` over the network. Until the tag exists, that job fails.
- Playwright's HTML report is not created by the default `list` reporter. The upload warns instead of failing when the directory is missing, so a green run with the wrong reporter does not leave a report artifact.

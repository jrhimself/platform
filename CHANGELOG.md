# Changelog

All notable changes to this repository are documented in this file. The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).

This repository has no version numbers: a merge to `main` is the release and callers pin a commit SHA, so every section is headed by its merge date and `[Unreleased]` stays empty, because each pull request writes its entry straight under the date it is merged.

## [Unreleased]

## [2026-12-22]

### Changed

- **The security checks of a private repository run in one job, `security / checks`, and cost 1 or 2 billed minutes a run instead of 6.** GitHub bills a private repository per job, rounded up to a whole minute, and `security.yml` ran six short jobs. A caller with `visibility: private` now gets the same input validation, gitleaks, OSV-Scanner, Semgrep, actionlint and zizmor as steps of one job. A check runs also after an earlier one failed, the job is red when any check failed or did not run, and the run summary lists the result of each. A public caller keeps its separate jobs under the same names. Inputs, secrets and the permissions a caller grants are unchanged: a private caller only raises its pin. A branch rule that names `security / gitleaks` or another separate job must name `security / checks` instead.

## [2026-12-14]

### Added

- **A major update of an action GitHub publishes merges by itself too, once every check is green.** `dependabot-automerge.yml` takes an optional `allow-major`: dependency names, `*` as a wildcard, whose major updates no longer wait for a person. The example caller sets `actions/*`, because such an action runs in the pull request's own CI. Without the input nothing changes.

### Changed

- **Dependabot no longer opens a pull request for a major of `@types/node`.** `templates/dependabot.yml` ignores it: those types describe a newer Node.js, not a fix, so they are raised by hand together with the Node.js version.
- **A new version waits 7 days before Dependabot proposes it.** `templates/dependabot.yml` sets `cooldown: default-days: 7` for npm and GitHub Actions, so a broken or malicious release is usually found before it merges by itself. Security updates do not wait.

## [2026-12-04]

### Changed

- **Every `handwerk` issue or pull request is assigned to the owner, so GitHub mails them.** A comment or an issue by a bot notifies only people who watch the repository, so without the assignment a failed release or a waiting major update reached nobody. Both workflows take an optional `assignee`; by default it is the owner of the repository when that is a user account.

### Added

- **Dependabot pull requests with only patch and minor updates merge by themselves once every check is green.** `dependabot-automerge.yml` reads the update types from Dependabot's commit message, waits for the caller's check workflows, and merges with a squash. A major update, a red check or a foreign commit gets the label `handwerk` and one comment instead. Caller: `examples/dependabot-automerge.yml`.
- **A security fix in a package that ships with the app goes live by itself.** `security-release.yml` compares the runtime advisories of the last release tag with the default branch; when a fix is waiting and nothing but Dependabot, docs or workflows changed since the tag, it raises the patch version, writes the `CHANGELOG.md` section, starts the caller's Deploy prod and rolls the Worker back if that deploy fails. What it cannot do becomes an issue with the label `handwerk`. Caller: `examples/security-release.yml`.

## [2026-10-31]

### Added

- **Example workflows for a pipeline that runs every check once.** `examples/ci.yml` runs the caller's own `check` and then `e2e.yml` only when `check` is green and code changed; `examples/deploy-test.yml` and `examples/deploy-prod.yml` deploy, run a smoke check, and for production create the tag and the release after it. The README describes the setup in the new section "Recommended pipeline". (#3)
- **`templates/smoke.sh` checks a deployed site with a few requests.** `expect <path> <status> [text]` retries on network errors and 5xx answers, and exits 1 when a status or a text does not match. (#3)

### Changed

- **`examples/private-caller.yml` is now the private Security caller only.** It runs on every pull request, every Monday at 03:15 UTC and by hand, and no longer again on a push to `main`. The reusable workflows did not change, so a pin to `b28b032feca5d88400eba1f2b8f8a427661dbcfe` stays current. (#3)

## [2026-10-26]

### Added

- **Reusable workflows `security.yml`, `e2e.yml` and `zap-baseline.yml`, first at commit `e370deec955af4b0bf2e74b930a8e6f365915ec0`.** `security.yml` runs gitleaks, OSV-Scanner, Semgrep, actionlint and zizmor, plus CodeQL and OpenSSF Scorecard for a public caller; `e2e.yml` runs Playwright and uploads the report; `zap-baseline.yml` scans a URL the caller passes. The repository also got `templates/dependabot.yml`, a public and a private caller example, and its own CI (actionlint and zizmor). (#1)

### Changed

- **The repository is `jrhimself/platform`, the shared repository for every `jrhimself` repository.** The README and caller examples use the new name, and from commit `b28b032feca5d88400eba1f2b8f8a427661dbcfe` the zizmor policy in `security.yml` lets `jrhimself/platform/*` be pinned by tag instead of the old name `jrhimself/ci-templates/*`. Workflow paths and inputs are unchanged. (#2)

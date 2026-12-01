# CI/CD and repository rules

<!-- profile:release:start -->
What runs on GitHub for this repository and which rules protect `main` and release tags. The rules apply once they are set up as described under [Repository settings](../../README.md#repository-settings) in the root README, which also covers the git hooks that run on your machine.
<!-- profile:release:end -->
<!-- profile:prototype:start -->
What runs on GitHub for this repository and which rules protect `main`. The rules apply once they are set up as described under [Repository settings](../../README.md#repository-settings) in the root README, which also covers the git hooks that run on your machine.
<!-- profile:prototype:end -->

## On a pull request

<!-- profile:release:start -->
These checks appear on a pull request into `main` and into `dev`.
<!-- profile:release:end -->
<!-- profile:prototype:start -->
These checks appear on a pull request into `main`.
<!-- profile:prototype:end -->

<!-- profile:release:start -->
| Check                    | Workflow                                                                                                   | Required to merge                                                                                                        |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `verify / verify`        | `verify.yml`, passes only when `verify / bun` and `verify / base / verify` passed                          | yes                                                                                                                      |
| `verify / bun`           | `verify.yml`, runs format check, lint, typecheck, tests and build                                          | through `verify / verify`                                                                                                |
| `verify / base / verify` | `verify.yml`, lints Dockerfiles, shell scripts and workflow files                                          | through `verify / verify`                                                                                                |
| `review / review`        | `scan-dependencies.yml`, fails on new dependencies with a known vulnerability of severity high or critical | yes                                                                                                                      |
| `analyze / analyze`      | `scan-codeql.yml`, CodeQL scan of the JavaScript and TypeScript code and the workflow files                | not as a check, but the ruleset on `main` blocks the merge on CodeQL errors or security alerts of severity high or above |
| `CodeQL`                 | no workflow file, GitHub code scanning posts it with the result of the CodeQL scan                         | not as a check, the same code scanning rule applies                                                                      |
<!-- profile:release:end -->
<!-- profile:prototype:start -->
| Check                    | Workflow                                                                                                   | Required to merge         |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------- |
| `verify / verify`        | `verify.yml`, passes only when `verify / bun` and `verify / base / verify` passed                          | yes                       |
| `verify / bun`           | `verify.yml`, runs format check, lint, typecheck, tests and build                                          | through `verify / verify` |
| `verify / base / verify` | `verify.yml`, lints Dockerfiles, shell scripts and workflow files                                          | through `verify / verify` |
| `review / review`        | `scan-dependencies.yml`, fails on new dependencies with a known vulnerability of severity high or critical | no                        |
| `analyze / analyze`      | `scan-codeql.yml`, CodeQL scan of the JavaScript and TypeScript code and the workflow files                | no                        |
| `CodeQL`                 | no workflow file, GitHub code scanning posts it with the result of the CodeQL scan                         | no                        |
<!-- profile:prototype:end -->

## Workflows

The workflow files only hold the triggers. Their jobs live as reusable workflows in [aktin-github-scripts](https://github.com/aktin/aktin-github-scripts/tree/main/.github/workflows) and are called at `@main`. The actions they use are pinned to commit SHAs there.

<!-- profile:release:start -->
What each workflow does and when it runs. A pull request means one into `main` or `dev`. Schedules are in UTC and run on `main`:
<!-- profile:release:end -->
<!-- profile:prototype:start -->
What each workflow does and when it runs. A pull request means one into `main`. Schedules are in UTC and run on `main`:
<!-- profile:prototype:end -->

<!-- profile:release:start -->
| Workflow                | Pull request | Push to `main` | Schedule      | Other    | What happens                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----------------------- | ------------ | -------------- | ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `verify.yml`            | yes          | yes            |               |          | Starts the shared `verify-web.yml`. It checks the Dockerfiles with hadolint, the shell scripts with shellcheck and the workflow files with actionlint, installs the dependencies from `bun.lock` and runs the scripts `format:check`, `lint`, `typecheck`, `test` and `build`. The run fails when hadolint reports an error, shellcheck a warning or worse, actionlint any finding, or one of the scripts fails                                                                                                                                                                                                                                                                                                                       |
| `scan-dependencies.yml` | yes          |                |               |          | Compares the dependencies before and after the pull request and fails when a newly added one has a known vulnerability of severity high or critical. On failure it writes the findings as a comment into the pull request                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `scan-codeql.yml`       | yes          | yes            | Mondays 03:00 |          | Scans the JavaScript and TypeScript code with CodeQL and reports the findings in the Security tab. It also scans the workflow files. Shell scripts are not scanned                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `scan-scorecard.yml`    |              | yes            | Mondays 04:00 |          | Rates the security practices of the repository, for example branch rules, pinned actions, token permissions and code review, publishes the score to OpenSSF and to the Security tab and feeds the badge in the root README. It changes nothing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `release.yml`           |              |                |               | tag `v*` | Runs three jobs one after the other. `verify` repeats the checks of `verify.yml`. `build` starts the shared `build-web.yml`, which builds the tagged commit with the version taken from the tag, so the tag `v1.2.3` gives version `1.2.3` and `package.json` stays at `0.0.0`, packs the bundle as `<repository>-web-<tag>.tgz`, for example `my-app-web-v1.2.3.tgz`, generates the SBOM `sbom-web.cdx.json` from `bun.lock` and attests build provenance and the SBOM at GitHub. `publish` starts the shared `publish-release.yml`, which writes the release notes from the commit history with git-cliff and creates the GitHub Release with the bundle and `sbom-web.cdx.json` attached. It fails when it finds no file to attach |
<!-- profile:release:end -->
<!-- profile:prototype:start -->
| Workflow                | Pull request | Push to `main` | Schedule      | Other | What happens                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ------------ | -------------- | ------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `verify.yml`            | yes          | yes            |               |       | Starts the shared `verify-web.yml`. It checks the Dockerfiles with hadolint, the shell scripts with shellcheck and the workflow files with actionlint, installs the dependencies from `bun.lock` and runs the scripts `format:check`, `lint`, `typecheck`, `test` and `build`. The run fails when hadolint reports an error, shellcheck a warning or worse, actionlint any finding, or one of the scripts fails |
| `scan-dependencies.yml` | yes          |                |               |       | Compares the dependencies before and after the pull request and fails when a newly added one has a known vulnerability of severity high or critical. On failure it writes the findings as a comment into the pull request                                                                                                                                                                                       |
| `scan-codeql.yml`       | yes          | yes            | Mondays 03:00 |       | Scans the JavaScript and TypeScript code with CodeQL and reports the findings in the Security tab. It also scans the workflow files. Shell scripts are not scanned                                                                                                                                                                                                                                              |
| `scan-scorecard.yml`    |              | yes            | Mondays 04:00 |       | Rates the security practices of the repository, for example branch rules, pinned actions, token permissions and code review, publishes the score to OpenSSF and to the Security tab and feeds the badge in the root README. It changes nothing                                                                                                                                                                  |
<!-- profile:prototype:end -->

In `verify.yml` and `scan-codeql.yml` a newer run for the same pull request or branch cancels the one that is still running.

<!-- profile:release:start -->
Dependabot is configured in `.github/dependabot.yml`. Once a week it opens one grouped pull request per ecosystem, one for the bun dependencies and one for the GitHub Actions referenced in the workflow files. These pull requests go to `dev`, set as `target-branch` in that file. Dependabot alerts and security updates are switched on in the repository settings and report known vulnerabilities in dependencies that are already in use. Security updates always open their pull requests against `main`, not against `dev`. GitHub does not support them for bun yet, so these pull requests fail `verify / verify`.
<!-- profile:release:end -->
<!-- profile:prototype:start -->
Dependabot is configured in `.github/dependabot.yml`. Once a week it opens one grouped pull request per ecosystem, one for the bun dependencies and one for the GitHub Actions referenced in the workflow files. These pull requests go to `main`. Dependabot alerts and security updates are switched on in the repository settings and report known vulnerabilities in dependencies that are already in use. Security updates always open their pull requests against `main`. GitHub does not support them for bun yet, so these pull requests fail `verify / verify`.
<!-- profile:prototype:end -->

<!-- profile:release:start -->
## Gates on `main`

Branch ruleset `default` on `main`:

| Rule                     | Meaning                                                                                                                                                          |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pull request required    | No direct pushes. Merge commit only. 1 approval, code owner review, approvals dismissed by a new push, approval after the last push, all review threads resolved |
| Required checks          | `verify / verify` and `review / review` must pass                                                                                                                |
| Code scanning            | CodeQL must have analysed the head commit without errors or security alerts of severity high or above                                                            |
| Signed commits           | Every commit on `main` is signed. Merge commits are signed by GitHub                                                                                             |
| No force push, no delete | History on `main` is append-only                                                                                                                                 |

Branch ruleset `dev` on `dev`: pull request required with squash merge only, 1 approval and resolved review threads, the same required checks, signed commits, no force push and no delete.

The bypass list of a ruleset names who can skip its rules. No app or bot is on it. Other branches have no rules.

## Gates on tags `v*`

Tag ruleset `release-tags`: everyone with write access can create release tags. Only organization and repository admins can move or delete them.
<!-- profile:release:end -->
<!-- profile:prototype:start -->
## Gates on `main`

Branch ruleset `default` on `main`:

| Rule                     | Meaning                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------ |
| Pull request required    | No direct pushes. Squash merge only. No approval needed, all review threads resolved |
| Required checks          | `verify / verify` must pass                                                          |
| Signed commits           | Every commit on `main` is signed. Squash merge commits are signed by GitHub          |
| No force push, no delete | History on `main` is append-only                                                     |

The bypass list of the ruleset names who can skip its rules. No app or bot is on it. Other branches and tags have no rules.
<!-- profile:prototype:end -->

## aktin-github-scripts

Reusable GitHub workflows, git hooks and repository settings profiles for the AKTIN repositories.

Setting up a new repository? Run `new-repo.sh` as described in the [new repository guide](starter/README.md).

### Folder Structure:

| Folder or file                                       | What it holds                                                                                   |
|------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| [`.github/workflows/`](.github/workflows/README.md)  | Reusable GitHub workflows that verify, build, release and scan a repository                     |
| [`hooks/`](hooks/README.md)                          | Shared git hooks for [lefthook](https://lefthook.dev) that check commits on your machine        |
| [`repo-settings/`](repo-settings/README.md)          | Repository settings profiles and a script that applies one to a repository                      |
| [`starter/`](starter/README.md)                      | Files for new repositories, one folder per stack plus `common/`, and the new repository guide   |
| `new-repo.sh`                                        | Creates a repository from a stack in `starter/` and applies a settings profile                  |

Each folder has its own README that explains every workflow, hook or setting and its options.

### How the parts fit together:

A change passes three gates. The git hooks check each commit on your machine. The `verify-` workflows check each pull request on GitHub. The rulesets of the settings profile block the merge until these checks pass and, with the profile `release`, a reviewer approved. A tag `v*` then starts the `build-` workflows, which publish the release. The `scan-` workflows and the security settings look for vulnerabilities in the background.

### License:

This repository is licensed under GNU Affero General Public License v3.0. See the LICENSE file for more details.

## Repository settings

Settings profiles for the AKTIN repositories and the script that applies them. A profile holds the complete settings of a repository: merge options, who may open pull requests, Actions permissions, code scanning default setup, Dependabot, vulnerability reporting, immutable releases, labels and the rulesets for branches and tags. Every repository with the same profile behaves the same way.

### 1. Terms

| Term               | What it is                                                                                                               |
|--------------------|--------------------------------------------------------------------------------------------------------------------------|
| Settings profile   | A JSON file in this folder, `prototype.json` or `release.json`                                                           |
| Ruleset            | A set of rules that GitHub enforces on branches or tags, for example "no push without a pull request"                    |
| Bypass             | Who may ignore a ruleset, for example to fix a broken `main` in an emergency                                             |
| Required check     | A workflow job that must pass before a pull request can be merged, named `<calling job> / <job>`                         |
| Code owner         | A user or team listed in `.github/CODEOWNERS`, asked to review every pull request into `main`                            |
| Signed commit      | A commit that carries a GPG or SSH signature                                                                             |
| Immutable release  | A published release whose tag and files can no longer be changed or replaced                                             |

### 2. Profiles

| Profile           | For                                                                                     | Protected refs           | Required checks                      |
|-------------------|-----------------------------------------------------------------------------------------|--------------------------|--------------------------------------|
| `prototype.json`  | Repositories without a release process, feature branches go to `main`                  | `main`                   | `verify / verify`                    |
| `release.json`    | Repositories with a release process, feature branches go to `dev`, `dev` goes to `main` | `main`, `dev`, tags `v*` | `verify / verify`, `review / review` |

The required checks are the job `verify` of the [`verify-` workflows](../.github/workflows/README.md#4-verify-workflows) and the job `review` of [`scan-dependencies`](../.github/workflows/README.md#scan-dependencies). The jobs in your calling workflow must be named `verify` and `review`, otherwise the check never reports and the pull request stays blocked.

### 3. Apply a profile

`new-repo.sh` applies the profile to every repository it creates. Run `apply.sh` to apply a profile again, for example after it changed here, or to apply it to an existing repository:

```bash
repo-settings/apply.sh aktin/my-repository repo-settings/release.json
```

It needs `jq` and `gh`, logged in with admin rights on the repository. It prints one `ok` line per part of the profile it applied.

What the script does:

1. Sends each section of the profile to the GitHub API. A section the profile does not contain is skipped, so that setting stays as it is in the repository.
2. Turns Dependabot alerts and security updates on or off. Security updates depend on alerts, so it switches them in the right order.
3. Turns private vulnerability reporting on or off.
4. Creates each ruleset of the profile. A ruleset with the same name that already exists is replaced. Rulesets with other names stay untouched.
5. Deletes the labels in `labels.delete` and creates or updates the labels in `labels.create`. Other labels stay.
6. Turns immutable releases on or off.

### 4. Structure of a profile

| Key                               | What it holds                                                                                     |
|-----------------------------------|---------------------------------------------------------------------------------------------------|
| `description`                     | Not a setting. `new-repo.sh` shows it when you pick a profile, so every profile needs one         |
| `repository`                      | General settings and secret scanning, see [Repository](#repository)                               |
| `actions_permissions`             | Whether Actions run and which actions they may use                                                |
| `workflow_permissions`            | Default rights of `GITHUB_TOKEN`                                                                  |
| `fork_pr_approval`                | Which fork pull requests need approval before their workflows run                                 |
| `artifact_retention`              | Days that artifacts and logs are kept                                                             |
| `code_scanning_default_setup`     | CodeQL default setup of GitHub                                                                    |
| `dependabot`                      | `true` or `false`, alerts and security updates together                                           |
| `private_vulnerability_reporting` | `true` or `false`                                                                                 |
| `immutable_releases`              | `true` or `false`. A profile without the key leaves the setting untouched                         |
| `labels`                          | `delete`: names of labels to delete. `create`: objects with `name`, `color` and `description`     |
| `rulesets`                        | The rulesets in the format of the GitHub rulesets API, see [Rulesets](#rulesets)                  |

To add a profile, copy the closest one, change it and give it a new `description`. `new-repo.sh` offers every JSON file in this folder.

### 5. Settings of the profiles

#### Repository

| Setting                                                          | What it does                                                                             | `prototype`       | `release`         |
|------------------------------------------------------------------|------------------------------------------------------------------------------------------|-------------------|-------------------|
| `is_template`                                                    | Marks the repository as a template for new repositories                                  | no                | no                |
| `has_issues`                                                     | Issues tab                                                                               | on                | on                |
| `has_projects`                                                   | Projects tab                                                                             | on                | on                |
| `has_wiki`                                                       | Wiki tab                                                                                 | off               | off               |
| `has_discussions`                                                | Discussions tab                                                                          | off               | off               |
| `pull_request_creation_policy`                                   | Who may open pull requests                                                               | collaborators     | collaborators     |
| `allow_squash_merge`, `allow_merge_commit`, `allow_rebase_merge` | Merge methods the repository offers. The rulesets narrow them for the protected branches | all on            | all on            |
| `allow_auto_merge`                                               | Merges a pull request on its own once all requirements are met                           | off               | off               |
| `allow_update_branch`                                            | Offers to update a pull request branch with the latest changes of its base branch        | on                | on                |
| `delete_branch_on_merge`                                         | Deletes the head branch after its pull request is merged                                 | on                | on                |
| `squash_merge_commit_title`, `squash_merge_commit_message`       | Message of a squash commit                                                               | PR title, no body | PR title, no body |
| `merge_commit_title`, `merge_commit_message`                     | Message of a merge commit. The classic title in `release` keeps it out of the changelog  | PR title, no body | classic, PR title |
| `web_commit_signoff_required`                                    | Commits made in the web interface need a sign off                                        | on                | on                |
| `secret_scanning`                                                | Scans the repository for secrets                                                         | on                | on                |
| `secret_scanning_push_protection`                                | Rejects pushes that contain secrets                                                      | on                | on                |
| `secret_scanning_non_provider_patterns`                          | Also scans for generic secrets such as private keys                                      | off               | off               |
| `secret_scanning_validity_checks`                                | Checks with the provider whether a found secret is still valid                           | off               | off               |

#### Actions and Security

| Setting                            | What it does                                                                     | `prototype`  | `release` |
|------------------------------------|----------------------------------------------------------------------------------|--------------|-----------|
| `enabled`                          | GitHub Actions                                                                   | on           | on        |
| `allowed_actions`                  | Actions that workflows may use                                                   | all          | all       |
| `sha_pinning_required`             | Workflows must reference actions by full commit SHA                              | on           | on        |
| `default_workflow_permissions`     | Default permissions of `GITHUB_TOKEN`                                            | read         | read      |
| `can_approve_pull_request_reviews` | Workflows may approve pull requests                                              | no           | no        |
| `fork_pr_approval`                 | Workflow runs of fork pull requests that need approval by a maintainer           | all external contributors | all external contributors |
| `artifact_retention`               | Days that artifacts and logs of workflow runs are kept                           | 30           | 30        |
| `code_scanning_default_setup`      | CodeQL default setup of GitHub. Code scanning runs only through workflows        | off          | off       |
| `dependabot`                       | Dependabot alerts and security updates                                           | on           | on        |
| `private_vulnerability_reporting`  | Others may report a vulnerability privately to the maintainers                   | off          | on        |
| `immutable_releases`               | Assets and tag of a published release can no longer be changed                   | off          | on        |
| `labels`                           | Deletes `duplicate` and `invalid`, creates `critical`, `fubar` and `minor`. Other labels stay | yes          | yes       |

#### Rulesets

| Rule                                         | `prototype`: `default`  | `release`: `default`                     | `release`: `dev`        | `release`: `release-tags`               |
|----------------------------------------------|-------------------------|------------------------------------------|-------------------------|-----------------------------------------|
| Applies to                                   | `main`                  | `main`                                   | `dev`                   | tags `v*`                               |
| May bypass                                   | org and repo admins     | org and repo admins                      | org and repo admins     | org and repo admins                     |
| Blocks deletion                              | yes                     | yes                                      | yes                     | yes                                     |
| Blocks force pushes                          | yes                     | yes                                      | yes                     |                                         |
| Requires signed commits                      | yes                     | yes                                      | yes                     |                                         |
| Requires a pull request                      | yes                     | yes                                      | yes                     |                                         |
| Allowed merge method                         | squash                  | merge commit                             | squash                  |                                         |
| Required approvals                           | 0                       | 1                                        | 1                       |                                         |
| Requires review by a code owner              | no                      | yes                                      | no                      |                                         |
| Dismisses approvals on new pushes            | yes                     | yes                                      | no                      |                                         |
| Last push must be approved by someone else   | no                      | yes                                      | no                      |                                         |
| Extra approval for unattributed changes      | yes                     | yes                                      | yes                     |                                         |
| All review threads must be resolved          | yes                     | yes                                      | yes                     |                                         |
| Required status checks                       | `verify / verify`       | `verify / verify`, `review / review`     | `verify / verify`, `review / review` |                            |
| Code scanning                                |                         | CodeQL, fails on errors and on security alerts high or higher |   |                                         |
| Blocks update of tags                        |                         |                                          |                         | yes                                     |

An empty cell means the rule is not part of the ruleset. The status checks must come from GitHub Actions.

`release` has one more ruleset, `main-merge`. It restricts updates of `main`, so only its bypass actors can merge into `main`: org and repo admins, and the repository role Maintain through a pull request. Everyone else merges into `dev`. The rules of `default` still apply to a maintainer. `CODEOWNERS` only decides whose approval a pull request into `main` needs, not who may merge it. To let a code owner merge into `main`, give them the role Maintain in that repository. The role counts only there, in other repositories they keep their usual role.


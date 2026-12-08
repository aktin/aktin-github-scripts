## Git hooks

Shared git hooks for the AKTIN repositories, run by [lefthook](https://lefthook.dev). They catch mistakes on your machine before they reach GitHub: secrets, patient data, broken workflow files, oversized commits and malformed commit messages. The linters and the pre-push checks run again on GitHub in the [`verify-` workflows](../.github/workflows/README.md#4-verify-workflows). The checks for data files, file size and commit messages run only here.

### 1. Terms

| Term            | What it is                                                                                                                 |
|-----------------|----------------------------------------------------------------------------------------------------------------------------|
| Git hook        | A script that git runs at a fixed point. A hook that exits with an error stops the git command                             |
| `pre-commit`    | Runs before git creates a commit. Checks the staged files                                                                  |
| `commit-msg`    | Runs after you wrote the commit message and before the commit is created. Checks the message and, here, the commit size  |
| `pre-push`      | Runs before git pushes. Runs the slower checks such as tests and build                                                     |
| Staged files    | The files you added with `git add` for the next commit. The `pre-commit` hooks only look at these                          |
| lefthook        | The hook manager. It reads `lefthook.yml` and runs the configured commands for each hook                                   |
| Remote config   | A lefthook config that lives in another repository. Your project loads the shared hooks from this repository this way      |

### 2. Install

Install lefthook 2.0.5 or newer and put these tools on your PATH: python3, [gitleaks](https://github.com/gitleaks/gitleaks), [actionlint](https://github.com/rhysd/actionlint), [hadolint](https://github.com/hadolint/hadolint) and [shellcheck](https://www.shellcheck.net). A missing tool fails the commit, it is not skipped.

Add the remote to the `lefthook.yml` of your project:

```yaml
# lefthook.yml
remotes:
  - git_url: https://github.com/aktin/aktin-github-scripts
    ref: main
    refetch_frequency: 24h
    configs:
      - hooks/lefthook.yml
      - hooks/lefthook-java.yml # optional language profile
```

| Key                 | Effect                                                                                                         |
|---------------------|----------------------------------------------------------------------------------------------------------------|
| `git_url`           | Repository that holds the hooks. Change it to use a fork                                                       |
| `ref`               | Branch or tag to use. It must not contain a slash, so use a tag or a branch name without a slash               |
| `refetch_frequency` | How often lefthook pulls the remote again. With `24h` a change here reaches your machine within a day          |
| `configs`           | The config files of the remote to load. `hooks/lefthook.yml` holds the shared hooks, add at most one language profile |

Then run `lefthook install` once in your clone. lefthook clones this repository into `.git/info/lefthook-remotes/`, merges the configs into yours and runs the scripts from the clone. A repository created with `new-repo.sh` already has the remote and the hooks installed.

The shared config sets `source_dir: hooks`. lefthook therefore also looks for the scripts of your own project in `hooks/`, not in `.lefthook/`.

### 3. Shared hooks

`hooks/lefthook.yml` runs these hooks in every project. A hook with a file filter only runs when a matching file is staged. The `pre-commit` hooks run in parallel.

| Hook                      | Git hook     | Runs on                                   |
|---------------------------|--------------|-------------------------------------------|
| gitleaks                  | `pre-commit` | every commit                              |
| actionlint                | `pre-commit` | staged files under `.github/workflows/`   |
| hadolint                  | `pre-commit` | staged files named `Dockerfile`           |
| shellcheck                | `pre-commit` | staged `*.sh` files                       |
| `block_data_files.py`     | `pre-commit` | every commit                              |
| `check_large_files.py`    | `pre-commit` | every commit                              |
| `check_commit_message.py` | `commit-msg` | every commit                              |
| `check_commit_size.py`    | `commit-msg` | every commit                              |

#### gitleaks

Scans the staged changes for secrets such as passwords, API keys and private keys and rejects the commit when it finds one. The output redacts the secret. How to allow a false positive is described in the [gitleaks documentation](https://github.com/gitleaks/gitleaks). No options.

#### actionlint

Lints the staged workflow files, `*.yml` and `*.yaml` under `.github/workflows/`. It finds syntax errors and invalid expressions and runs shellcheck on the `run:` blocks. No options.

#### hadolint

Lints the staged Dockerfiles against best practices, for example pinned base image versions. Fails only on findings of level error, warnings are printed but pass. No options.

#### shellcheck

Lints the staged shell scripts. Fails on findings of level warning or worse. Disable a single finding with a `# shellcheck disable=SCxxxx` comment above the line and say why. No options.

#### `block_data_files.py`

Rejects staged data files, because they may contain patient data. Only synthetic test data may be committed, and only into the allowed folders.

Blocked file endings: `.csv`, `.tsv`, `.xls`, `.xlsx`, `.parquet`, `.sql`, `.db`, `.sqlite`, `.log`, `.dcm`, `.hl7`. The check ignores upper and lower case.

| Option    | Default           | Effect                                                                                                    |
|-----------|-------------------|-----------------------------------------------------------------------------------------------------------|
| `--allow` | `tests/fixtures/` | Path prefixes in which data files are allowed, comma separated. The value replaces the default, so list `tests/fixtures/` again if you still need it |

#### `check_large_files.py`

Rejects staged files larger than the limit. Large files are often accidental data dumps or build output.

| Option     | Default | Effect                |
|------------|---------|-----------------------|
| `--max-kb` | `500`   | Maximum file size in KB |

#### `check_commit_message.py`

Checks the commit message against [Conventional Commits](https://www.conventionalcommits.org) with the rules of commitlint `config-conventional`. The release notes are generated from these messages, so the format matters.

The first line must look like `<type>(<scope>): <subject>`:

| Part      | Rule                                                                                                  |
|-----------|-------------------------------------------------------------------------------------------------------|
| `type`    | One of `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`   |
| `scope`   | Optional, in parentheses, names the part of the project, for example `(import)`                       |
| `!`       | Optional, directly before the colon, marks a breaking change, for example `feat(api)!: drop v1`       |
| `subject` | After a colon and one space. Starts lowercase, has no period at the end                               |
| Length    | Every line of the message is at most 100 characters                                                   |

Lines starting with `#` are ignored. Messages starting with `Merge `, `Revert `, `fixup!` or `squash!` and empty messages are not checked, so merges and interactive rebases never fail. No options.

Example: `feat(import): add CSV validation for uploads`

#### `check_commit_size.py`

Rejects a commit that changes more lines than the limit, counted as insertions plus deletions of all staged files. Binary files are not counted. Small commits are easier to review and to revert.

| Option        | Default | Effect                          |
|---------------|---------|---------------------------------|
| `--max-lines` | `200`   | Maximum changed lines per commit |

A change that cannot be split, such as a license text or a lock file, passes with `[skip-size]` in the first line of the commit message. The check runs as `commit-msg` hook because it needs the message for this.

### 4. Language profiles

A language profile adds format, lint and pre-push hooks for one build tool. Add at most one to `configs`. The profiles only call the tools, the rules of each tool stay in your project.

| Profile                     | pre-commit                                                      | pre-push                                             | Expects in the project                                                            |
|-----------------------------|-----------------------------------------------------------------|------------------------------------------------------|-----------------------------------------------------------------------------------|
| `hooks/lefthook-java.yml`   | Spotless formats and Checkstyle lints the staged `*.java` files | `./mvnw -B verify`                                   | Maven wrapper, Spotless and Checkstyle in the `pom.xml`                           |
| `hooks/lefthook-web.yml`    | ESLint fixes and Prettier formats the staged files              | `bun run typecheck`, `bun run test`, `bun run build` | bun, ESLint and Prettier as dev dependencies, the three scripts in `package.json` |
| `hooks/lefthook-python.yml` | `ruff format` and `ruff check --fix` on the staged `*.py` files | `uv run mypy`, `uv run pytest`, `uv build`           | uv, ruff, mypy and pytest configured in `pyproject.toml`                          |

A formatter or linter that fixes a file adds the fix to the commit on its own. Checkstyle only reports, fix its findings by hand.

### 5. Change a hook for your project

Override the entry of a hook in `lefthook-local.yml` of your project.

The `pre-commit` scripts receive the staged files through `{staged_files}`. Keep it when you override `args`, otherwise the script checks nothing:

```yaml
# lefthook-local.yml
pre-commit:
  scripts:
    "block_data_files.py":
      args: "--allow=tests/fixtures/,src/resources/database/ {staged_files}"
    "check_large_files.py":
      args: "--max-kb=2048 {staged_files}"

commit-msg:
  scripts:
    "check_commit_size.py":
      args: "--max-lines=300"
```

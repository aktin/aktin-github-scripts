## Workflows

Reusable GitHub workflows for the AKTIN repositories. A repository does not copy them, it calls them from its own workflow files. This page explains what each workflow does, what it needs and which inputs change its behavior.

### 1. Terms

| Term                 | What it is                                                                                                                       |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Reusable workflow    | A workflow with the trigger `workflow_call`. Another workflow runs it as a job with `uses:`, like a function call                |
| Calling workflow     | The workflow file in your repository that contains the `uses:` line. It decides when the reusable workflow runs                 |
| Input                | A parameter of a reusable workflow, set with `with:` in the calling job. Every input here has a default unless marked required   |
| Job permissions      | The rights of the `GITHUB_TOKEN` in a job. A reusable workflow can only use rights that the calling job grants it               |
| Artifact             | A file that a job uploads so a later job of the same run can download it                                                         |
| SBOM                 | Software Bill of Materials, an inventory of the components and dependencies that make up a piece of software                     |
| Attestation          | A signed statement by GitHub about a file or image: build provenance says which workflow run built it, an SBOM attestation binds the SBOM to it. Check it with `gh attestation verify` |
| GHCR                 | GitHub Container Registry, `ghcr.io`, where the container images are published                                                   |
| SARIF                | A file format for findings of analysis tools. GitHub shows uploaded SARIF files in the code scanning tab under Security          |
| Required check       | A job that must pass before a pull request can be merged. The repository settings define which jobs are required. Its name is `<calling job> / <job>`, so `verify / verify` needs a calling job named `verify` |

### 2. How the workflows fit together

The workflows come in three families. Each family has its own trigger.

| Family     | Workflows                                                                       | Runs on                                              | Purpose                                                       |
|------------|---------------------------------------------------------------------------------|------------------------------------------------------|---------------------------------------------------------------|
| `verify-`  | `verify-common`, `verify-java`, `verify-python`, `verify-web`                   | every pull request and every push to the default branch | Lint, format check, tests and build. Its job `verify` is a required check |
| `build-`   | `build-java`, `build-python`, `build-web`, `build-publish-image`, `build-publish-moving-image`, `promote-image`, `publish-release` | push of a tag `v*`, `build-publish-moving-image` on a schedule or a push to a branch | Build the release files, publish images and the GitHub Release |
| `scan-`    | `scan-codeql`, `scan-dependencies`, `scan-scorecard`, `scan-image`, `scan-image-eol` | pull requests, pushes or a schedule, see each workflow | Find vulnerabilities and outdated components              |

A repository calls the `verify-` workflow of each build tool it uses, or `verify-common` alone if it has none. Every language workflow already contains `verify-common`, so do not call both.

A release runs in this order:

1. The `verify-` workflow checks the tagged commit.
2. The `build-` workflow of each build tool builds the release files. Several of them run side by side.
3. `build-publish-image` builds and pushes the container images, if the repository has any. It can pick up the files of step 2.
4. `publish-release` creates the GitHub Release and attaches every file of steps 2 and 3.

The jobs hand files to each other through artifacts whose name starts with `release-`. Each `build-` workflow uploads one, `publish-release` downloads all of them. The artifacts are kept for one day.

### 3. Usage

Reference a workflow file inside `.github/workflows/` as a job. `@main` follows this repository, a commit SHA pins a version. Grant every job exactly the permissions listed for its workflow, a missing permission fails the run.

This example attaches a jar to a GitHub Release and packages it into an image:

```yaml
# .github/workflows/release.yml
on:
  push:
    tags:
      - "v*"

permissions:
  contents: read

jobs:
  verify:
    permissions:
      contents: write
    uses: aktin/aktin-github-scripts/.github/workflows/verify-java.yml@main
  build:
    needs: verify
    permissions:
      contents: read
      id-token: write
      attestations: write
    uses: aktin/aktin-github-scripts/.github/workflows/build-java.yml@main
  images:
    needs: build
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
    uses: aktin/aktin-github-scripts/.github/workflows/build-publish-image.yml@main
    with:
      build-command: ./build.sh
      images: '["ghcr.io/aktin/my-app"]'
      release-files-path: release-files
  publish:
    needs: images
    permissions:
      contents: write
    uses: aktin/aktin-github-scripts/.github/workflows/publish-release.yml@main
```

The starters in [`starter/`](../../starter/README.md) contain ready workflow files for each stack.

### 4. Verify workflows

#### `verify-common`

Lints the files every repository has, whatever its language. It is the server side counterpart of the shared [git hooks](../../hooks/README.md).

What it does:

1. Lints every `Dockerfile` with [hadolint](https://github.com/hadolint/hadolint). Fails on findings of level error. Skipped when the repository has no Dockerfile.
2. Lints every `*.sh` file tracked by git with [shellcheck](https://www.shellcheck.net). Fails on findings of level warning or worse.
3. Lints every workflow file with [actionlint](https://github.com/rhysd/actionlint).
4. On a pull request, adds the added and deleted lines and fails when the sum exceeds `pr-max-lines`. Skipped for pull requests opened by Dependabot and for pull requests with `[skip-size]` in the title.
5. The job `verify` collects the results. It passes when every job passed or was skipped. This job is the required check `verify / verify`.

| Input          | Default | Effect                                                                                     |
|----------------|---------|--------------------------------------------------------------------------------------------|
| `pr-max-lines` | `400`   | Maximum added plus deleted lines of a pull request. Raise it for a repository with large generated files |

Call it on `pull_request` and on push to the default branch. Permissions: `contents: read`.

#### `verify-java`

Full check of a Maven project. Server side counterpart of the hook profile `lefthook-java.yml`.

What it does:

1. Runs `verify-common`.
2. Sets up the JDK and runs `./mvnw -B verify`. This compiles, runs the tests and every check bound in the `pom.xml`. In the Java starter these are Spotless, Checkstyle and, with the profile `release`, the JaCoCo coverage limit.
3. Only on push to the default branch: submits the full Maven dependency tree to the dependency graph of the repository, so Dependabot also alerts on transitive dependencies.
4. The job `verify` passes only when steps 1 and 2 passed.

| Input               | Default   | Effect                                                     |
|---------------------|-----------|------------------------------------------------------------|
| `java-version`      | `25`      | JDK version used for the build                             |
| `java-distribution` | `temurin` | JDK distribution, any value that `actions/setup-java` accepts |
| `pr-max-lines`      | `400`     | Passed on to `verify-common`                               |

Expects the Maven wrapper (`mvnw`) in the repository root. Permissions: `contents: write`, only the dependency submission uses it.

#### `verify-python`

Full check of a [uv](https://docs.astral.sh/uv/) project. Server side counterpart of the hook profile `lefthook-python.yml`.

What it does:

1. Runs `verify-common`.
2. Installs the dependencies exactly as locked in `uv.lock` (`uv sync --frozen`).
3. Runs `ruff format --check` (formatting), `ruff check` (lint), `mypy` (types), `pytest` (tests) and `uv build` (package build), in this order. The first failing step stops the job.
4. The job `verify` passes only when steps 1 to 3 passed.

| Input          | Default | Effect                       |
|----------------|---------|------------------------------|
| `pr-max-lines` | `400`   | Passed on to `verify-common` |

Expects `uv.lock`, and ruff, mypy and pytest configured in `pyproject.toml`. Permissions: `contents: read`.

#### `verify-web`

Full check of a [bun](https://bun.sh) project. Server side counterpart of the hook profile `lefthook-web.yml`.

What it does:

1. Runs `verify-common`.
2. Installs bun in the version from `.bun-version` and the dependencies exactly as locked in `bun.lock`.
3. Runs the `package.json` scripts `format:check`, `lint`, `typecheck`, `test` and `build`, in this order. What each script does is defined in your `package.json`.
4. The job `verify` passes only when steps 1 to 3 passed.

| Input          | Default | Effect                       |
|----------------|---------|------------------------------|
| `pr-max-lines` | `400`   | Passed on to `verify-common` |

Expects `.bun-version`, `bun.lock` and the five scripts. Permissions: `contents: read`.

### 5. Build and release workflows

All `build-` workflows take the version from the tag: the tag `v1.2.3` builds version `1.2.3`. Call them on push of a tag `v*`, after the `verify-` workflow.

Every `build-` workflow has the input `attest`, `true` by default. With `true` it generates an SBOM and creates two attestations for the built files: build provenance and the SBOM. With `false` both are skipped and only the built files are handed over.

#### `build-java`

Builds the jar of a Maven project.

What it does:

1. Runs `./mvnw -B -DskipTests -Drevision=<version> package`. The tests already ran in `verify-java`.
2. Generates the SBOM `sbom-java.cdx.json` of the jar and attests the jar.
3. Uploads the jar and the SBOM as artifact `release-java`.

| Input               | Default            | Effect                                                         |
|---------------------|--------------------|----------------------------------------------------------------|
| `attest`            | `true`             | See above                                                      |
| `java-version`      | `25`               | JDK version used for the build                                 |
| `java-distribution` | `temurin`          | JDK distribution                                               |
| `artifact-path`     | `app/target/*.jar` | Glob of the built jar. Change it when the jar is built in another module |

Expects the Maven wrapper and a `pom.xml` that takes its version from the property `revision`. Permissions: `contents: read`, `id-token: write`, `attestations: write`.

#### `build-python`

Builds the wheel and the sdist of a uv project.

What it does:

1. Installs the locked dependencies and sets the project version to the tag with `uv version`.
2. Runs `uv build`, which writes both distributions to `dist/`.
3. Generates the SBOM `sbom-python.cdx.json` of the runtime dependencies from `uv.lock`, without dev dependencies, and attests the distributions.
4. Uploads the distributions and the SBOM as artifact `release-python`.

| Input    | Default | Effect    |
|----------|---------|-----------|
| `attest` | `true`  | See above |

Expects `uv.lock`. Permissions: `contents: read`, `id-token: write`, `attestations: write`.

#### `build-web`

Builds the web bundle of a bun project.

What it does:

1. Installs the locked dependencies and sets the version in `package.json` to the tag.
2. Runs `bun run build` and packs the directory `dist-dir` into `<repository>-web-<tag>.tgz`.
3. Generates the SBOM `sbom-web.cdx.json` from `bun.lock` and attests the archive.
4. Uploads the archive and the SBOM as artifact `release-web`.

| Input      | Default         | Effect                                                    |
|------------|-----------------|-----------------------------------------------------------|
| `attest`   | `true`          | See above                                                 |
| `dist-dir` | `apps/web/dist` | Directory that `bun run build` writes the bundle to. Its content goes into the archive |

Expects `.bun-version`, `bun.lock` and the `package.json` script `build`. Permissions: `contents: read`, `id-token: write`, `attestations: write`.

#### `build-publish-image`

Builds the container images of a release with the build script of your repository and pushes them to GHCR. The workflow does not know how to build your images. Your script builds them and tags each with exactly one tag, its version, in the format your repository uses. The workflow pushes this version tag, optionally also as `latest`. A rebuild or a push to a branch uses [`build-publish-moving-image`](#build-publish-moving-image) instead.

What it does:

1. Optional: downloads the files of all `release-` artifacts of the run to `release-files-path`, so the script can copy a jar or a bundle into an image.
2. Optional: restores the cache in `cache-path`.
3. Runs `build-command` from the repository root. The git tag is available to the script as `GITHUB_REF_NAME`. Fails when an image in `images` has not exactly one tag afterwards.
4. Optional: attests the files in `upload-release-files` and uploads them as artifact `release-files`.
5. Logs in to GHCR and fails when the version tag of an image already exists in the registry, so a released version is never overwritten.
6. Pushes the version tag of every image. With `latest` it also tags and pushes each image as `latest`.
7. One job per image: generates the SBOM `<image>.sbom.cdx.json`, attests build provenance and the SBOM of the image and uploads the SBOM as artifact `release-<image>`.

| Input                  | Default    | Effect                                                                                                                      |
|------------------------|------------|-----------------------------------------------------------------------------------------------------------------------------|
| `build-command`        | required   | Command that builds the images and tags each with exactly one tag, its version, for example `./build.sh`                   |
| `images`               | required   | JSON array of the image names without tag, for example `'["ghcr.io/aktin/my-app"]'`. The script must tag each image with exactly this name |
| `latest`               | `false`    | Also tag every pushed image as `latest`                                                                                     |
| `attest`               | `true`     | Generate the SBOM of each image and attest it. With `false` step 7 is skipped and no SBOM reaches the release               |
| `release-files-path`   | empty      | Path that receives the files of the `release-` artifacts before the build. Empty skips the download                        |
| `upload-release-files` | empty      | Files the script produced for the release, for example a compose file. They are attached to the GitHub Release. Empty skips the upload |
| `cache-path`           | empty      | Directory the script downloads to, kept between runs. Empty disables the cache                                              |
| `cache-key-files`      | empty      | Files whose content decides when the cache is renewed, for example a file with pinned versions. A change of these files starts a new cache |

A cache is only shared between runs when a run on the default branch filled it. A cache written by a tag run is not visible to other tags.

Call it on push of a tag `v*`. Permissions: `contents: read`, `packages: write`, `id-token: write`, `attestations: write`.

#### `build-publish-moving-image`

Builds container images with the build script of your repository like [`build-publish-image`](#build-publish-image), but pushes them under moving tags only, for example `dev` on a push to `dev` or `1.8-latest` on a nightly rebuild, and then deletes the images these tags left behind. The version tag of the script is never pushed, so a released image is never overwritten. There are no release files and no SBOM artifact, as no GitHub Release follows.

What it does:

1. Optional: restores the cache in `cache-path`.
2. Runs `build-command` from the repository root. Fails when an image in `images` has not exactly one tag afterwards.
3. Logs in to GHCR and pushes every tag of `moving-tags` of every image.
4. One job per image: generates the SBOM and attests build provenance and the SBOM of the image.
5. Unless `delete-replaced` is `false`, one job per replaced version deletes the version a moving tag pointed to before the push, together with its platform and attestation manifests, if no tag points to it any more.

| Input             | Default  | Effect                                                                                                   |
|-------------------|----------|----------------------------------------------------------------------------------------------------------|
| `build-command`   | required | Command that builds the images and tags each with exactly one tag, its version, for example `./build.sh` |
| `images`          | required | JSON array of the image names without tag, for example `'["ghcr.io/aktin/my-app"]'`                    |
| `moving-tags`     | required | Tags separated by spaces that follow the newest build, for example `dev` or `1.8-latest`                 |
| `delete-replaced` | `true`   | Delete the version each moving tag pointed to before the push if no tag points to it any more           |
| `attest`          | `true`   | Generate the SBOM of each image and attest it. With `false` step 4 is skipped                            |
| `cache-path`      | empty    | Directory the script downloads to, kept between runs. Empty disables the cache                           |
| `cache-key-files` | empty    | Files whose content decides when the cache is renewed                                                    |

Limits to know:

- A cache is only shared between runs when a run on the default branch filled it.
- `delete-replaced` needs the role Admin for the calling repository under Manage Actions access in the settings of each package.
- `delete-replaced` keeps the platform and attestation manifests the new image references, but does not check whether another tagged multi platform image references them.

Call it on push of a branch like `dev`, or on a schedule to rebuild. Permissions: `contents: read`, `packages: write`, `id-token: write`, `attestations: write`.

#### `promote-image`

Points moving tags to images that are already in GHCR, for example `1.8-latest` to the image a release just pushed as `1.8-docker2`. It builds nothing. The tag is set in the registry with `docker buildx imagetools create --prefer-index=false`, an exact copy, so the moving tag gets the same digest as its source. No new attestation is needed, as the workflow that pushed the source attested this digest. To push a fresh build under a moving tag, use [`build-publish-moving-image`](#build-publish-moving-image).

What it does:

1. Logs in to GHCR and, for every image in `sources` and every tag in `moving-tags`, notes the digest the tag points to and then points it to the source.
2. Unless `delete-replaced` is `false`, one job per replaced version deletes the version a moving tag pointed to before, together with its platform and attestation manifests, if no tag points to it any more.

| Input             | Default  | Effect                                                                                                   |
|-------------------|----------|----------------------------------------------------------------------------------------------------------|
| `sources`         | required | JSON array of the images to promote, each with its tag, for example `'["ghcr.io/aktin/my-app:1.8-docker2"]'` |
| `moving-tags`     | required | Tags separated by spaces to point to each source in its repository, for example `1.8-latest`             |
| `delete-replaced` | `true`   | Delete the version each moving tag pointed to before if no tag points to it any more                     |

The limits of `delete-replaced` in `build-publish-moving-image` apply. Call it after `build-publish-image` in a release, or on its own. Permissions: `packages: write`.

#### `publish-release`

Publishes the GitHub Release of the tag. It builds nothing itself, so at least one `build-` job must run before it.

What it does:

1. Writes the release notes with [git-cliff](https://git-cliff.org) from the commits since the previous tag. The format comes from `cliff.toml`.
2. Downloads every artifact of the run whose name starts with `release-`.
3. Publishes the GitHub Release with the notes and all downloaded files attached. Fails when there is no file.

No inputs. Expects `cliff.toml` in the repository root. Permissions: `contents: write`.

### 6. Scan workflows

| Workflow            | Results                                       | Fails the run on findings |
|---------------------|-----------------------------------------------|---------------------------|
| `scan-codeql`       | code scanning tab                             | no, the ruleset decides   |
| `scan-dependencies` | check and comment in the pull request         | yes                       |
| `scan-scorecard`    | code scanning tab and the public Scorecard API | no                       |
| `scan-image`        | code scanning tab, HIGH and CRITICAL only     | no                        |
| `scan-image-eol`    | one issue per affected version                | no                        |

#### `scan-codeql`

Runs [CodeQL](https://codeql.github.com) static analysis, which searches the source code for security bugs such as injections. Findings go to the code scanning tab. With the profile `release`, the ruleset of `main` blocks a merge while CodeQL reports errors or security alerts of severity high or higher.

| Input        | Default  | Effect                                                                                                         |
|--------------|----------|----------------------------------------------------------------------------------------------------------------|
| `languages`  | required | CodeQL languages, comma separated, for example `java-kotlin`, `javascript-typescript`, `python`, `actions`     |
| `build-mode` | empty    | `none` analyzes the source without building, `autobuild` lets CodeQL build the project, `manual` needs build steps. Empty uses the default of the language |

Call it on `pull_request` and on push to the default branch. Permissions: `actions: read`, `contents: read`, `security-events: write`.

#### `scan-dependencies`

Compares the dependencies of the pull request with those of its base branch. Fails when the pull request adds a dependency with a known vulnerability of severity high or worse and then comments the findings in the pull request. Its job `review` is the required check `review / review` in the profile `release`.

No inputs. Call it on `pull_request`. Permissions: `contents: read`, `pull-requests: write`.

#### `scan-scorecard`

Runs the [OpenSSF Scorecard](https://scorecard.dev), which rates how well the repository follows security practices, for example pinned actions, branch protection and signed releases. Publishes the result to the public Scorecard API and to the code scanning tab.

No inputs. Call it on push to the default branch and on a schedule. Permissions: `contents: read`, `security-events: write`, `id-token: write`.

#### `scan-image`

Scans published container images for known vulnerabilities with [Trivy](https://trivy.dev), one job per image. Reports findings of severity HIGH and CRITICAL to the code scanning tab. The run does not fail on findings, check the tab.

| Input    | Default  | Effect                                                                                  |
|----------|----------|-----------------------------------------------------------------------------------------|
| `images` | required | JSON array of image references with tag, for example `'["ghcr.io/aktin/my-app:latest"]'` |

Expects public images. Call it on a schedule. Permissions: `contents: read`, `security-events: write`.

#### `scan-image-eol`

Warns before a base image version reaches its end of life, the date after which it gets no more security fixes. Reads the versions from a file in your repository and the dates from [endoflife.date](https://endoflife.date).

What it does, for each entry of `products`:

1. Reads the version from the versions file, for example `POSTGRESQL_VERSION=16`.
2. Skips the version when an issue titled `EOL: <product> <version>` exists, open or closed. Close the issue once the version is updated, the next version gets a new issue.
3. Looks up the end of life date. The version is cut at the first `-`, so `8.4-apache` is looked up as `8.4`.
4. Opens the issue when the date is at most `lead-days` away or already passed. A version without an announced date gets no issue.

| Input           | Default  | Effect                                                                                                          |
|-----------------|----------|-----------------------------------------------------------------------------------------------------------------|
| `versions-file` | required | Path of the versions file, `KEY=value` lines that bash can source                                              |
| `products`      | required | JSON object from versions key to endoflife.date product, for example `'{"POSTGRESQL_VERSION": "postgresql"}'`  |
| `lead-days`     | `90`     | Days before the end of life from which an issue is opened                                                       |

Call it on a schedule. Permissions: `contents: read`, `issues: write`.

### 7. Security scans at a glance

Workflows run the scans above, the [repository settings](../../repo-settings/README.md) switch on the scans that GitHub runs itself. CodeQL default setup stays off, so CodeQL runs only through `scan-codeql`.

| Scan              | Runs as                         | Results                                     |
|-------------------|---------------------------------|---------------------------------------------|
| CodeQL            | workflow `scan-codeql`          | code scanning tab                           |
| Trivy             | workflow `scan-image`           | code scanning tab, high and critical only   |
| OpenSSF Scorecard | workflow `scan-scorecard`       | code scanning tab and the Scorecard API     |
| Dependency review | workflow `scan-dependencies`    | check and comment in the pull request       |
| Dependabot        | setting `dependabot`            | Dependabot tab and pull requests with fixes |
| Secret scanning   | setting `security_and_analysis` | secret scanning tab, rejected pushes        |

### 8. Workflows of this repository

`verify.yml` and `scan.yml` are not reusable. They check this repository itself with `verify-common` and `scan-codeql` for the language `actions`. They call the workflows by local path, so a pull request runs the version of the workflow it changes.

Inputs and requirements are also described in the comment at the top of each workflow file.

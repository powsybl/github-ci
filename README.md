# github-ci
Generic CI workflows for PowSyBl repositories

## Available composite actions for backend CI

- [Setup Dev CI](#setup-dev-ci-)
- [Fork CI](#fork-ci--pull-requests-coming-from-forks)
- [Docs validation CI](#docs-validation)

### Setup Dev CI ⚡
Default composite GitHub Action for PowSyBl Java projects.

This action shall only be used for pull requests from the same repository. Pull requests from forks should use 
`powsybl-fork-build` and `powsybl-fork-sonar`.

#### What it does 
- Checkout the project sources
- Setup Java with Maven cache
- Build and test using Maven
- Run the SonarCloud analysis.

#### Usage
```yaml
jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: powsybl/github-ci/powsybl-dev@<major version>
        with:
          sonar_token: ${{ secrets.SONAR_TOKEN }}
          sonar_projectKey: 'com.powsybl:powsybl-core'

```

#### Inputs

| Input                | Required | Default               | Description                                                                    |
|----------------------|----------|-----------------------|--------------------------------------------------------------------------------|
| `sonar_projectKey`   | ✅       | —                     | SonarCloud project key                                                         |
| `sonar_token`        | ✅       | —                     | Sonar token                                                                    |
| `maven_args_ubuntu`  | ❌       | `-B -Pjacoco install` | Maven arguments on Ubuntu                                                      |
| `maven_args_windows` | ❌       | `-B verify`           | Maven arguments on Windows                                                     |
| `maven_args_macos`   | ❌       | `-B verify`           | Maven arguments on macOS                                                       |
| `use_mvnw`           | ❌       | `true`                | Use the Maven wrapper (mvnw) if available, otherwise use the system Maven (mvn)|

#### Outputs

| Output     | Description      |
|------------|-----------------|
| `mvn_cmd`  | Resolved Maven command |

#### Requirements

- The calling job must at least run on `Linux` as the Sonar analysis requires Linux.
- Supported OS: `Linux` | `Windows` | `macOS`


### Fork CI ⚡ (pull requests coming from forks)
Pull requests from forks cannot access secrets, so the build/test and the Sonar analysis are split in two workflows
with two composite actions.

| Action                                 | Triggered by   | Secrets | Runs fork code          |
|----------------------------------------|----------------|---------|-------------------------|
| `powsybl/github-ci/powsybl-fork-build` | `pull_request` | ❌      | ✅ (Maven build)        |
| `powsybl/github-ci/powsybl-fork-sonar` | `workflow_run` | ✅      | ❌ (Sonar scanner only) |

Pull requests from the same repository should use `powsybl-dev`.

#### What it does

The first and unprivileged action:
- Checks out the project sources
- Sets up Java with Maven cache
- Builds and tests using Maven
- Regroups the build outputs, Jacoco report, and the dependencies in a single artifact.

The second and privileged action:
- Downloads the artifact produced by the first action
- Checks out the project sources, and verifies that the merge commit matches the PR head
- Sets up Java
- Runs the SonarCloud analysis.
- Deletes the artifact once the analysis is done.

#### Requirements

For the first and unprivileged action:
- The calling job must at least run on `Linux` as the Sonar analysis will require Linux.
- Supported OS: `Linux` | `Windows` | `macOS`

For the second and privileged action:
- The calling job must only run on `Linux` as the Sonar analysis requires Linux

#### 1. Build workflow (unprivileged)
```yaml
name: CI on forks - build and tests
on:
  pull_request:
jobs:
  build:
    if: github.event.pull_request.head.repo.full_name != github.repository
    runs-on: ${{ matrix.os }}
    permissions:
      contents: read
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: powsybl/github-ci/powsybl-fork-build@<major version>
        with:
          distribution_module: distribution-core
```

#### 2. Sonar workflow (privileged)
The `workflows` entry must match the `name` of the build workflow.
```yaml
name: CI on forks - Sonar analysis
on:
  workflow_run:
    workflows: ["CI on forks - build and tests"]
    types: [completed]
jobs:
  sonar:
    if: >
      github.event.workflow_run.event == 'pull_request' &&
      github.event.workflow_run.conclusion == 'success' &&
      github.event.workflow_run.head_repository.full_name != github.repository
    runs-on: ubuntu-latest
    permissions:
      contents: read
      actions: write        # download / delete the artifact
      pull-requests: write  # Sonar decoration
    steps:
      - uses: powsybl/github-ci/powsybl-fork-sonar@<major version>
        with:
          sonar_token: ${{ secrets.SONAR_TOKEN }}
          sonar_projectKey: 'com.powsybl:powsybl-core'
          distribution_module: distribution-core
```

#### Inputs

| Input                 | Action | Required | Default               | Description                                                                                                                                                                                                                                     |
|-----------------------|--------|----------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `sonar_projectKey`    | sonar  | ✅       | —                     | SonarCloud project key                                                                                                                                                                                                                          |
| `sonar_token`         | sonar  | ✅       | —                     | Sonar token                                                                                                                                                                                                                                     |
| `distribution_module` | both   | ❌       | `.`                   | Module (relative to `working_directory`) regrouping `target/dependency` and the Jacoco report (`target/site/jacoco-aggregate/jacoco.xml`, or `target/site/jacoco/jacoco.xml` for a single-module project). Keep `.` for a single-module project |
| `working_directory`   | both   | ❌       | `.`                   | Maven project directory (e.g. Java part of a mixed repository). Same value in both actions                                                                                                                                                      |
| `java_version`        | both   | ❌       | `21`                  | Java version                                                                                                                                                                                                                                    |
| `maven_args_ubuntu`   | build  | ❌       | `-B -Pjacoco install` | Maven arguments on Ubuntu                                                                                                                                                                                                                       |
| `maven_args_windows`  | build  | ❌       | `-B verify`           | Maven arguments on Windows                                                                                                                                                                                                                      |
| `maven_args_macos`    | build  | ❌       | `-B verify`           | Maven arguments on macOS                                                                                                                                                                                                                        |
| `use_mvnw`           | build   | ❌       | `true`                | Use the Maven wrapper (mvnw) if it exists in `working_directory`, otherwise use the system Maven (mvn)                                                                                                                                          |

#### Outputs

| Output     | Action | Description      |
|------------|--------|-----------------|
| `mvn_cmd`  | build   | Resolved Maven command |

#### Security model
- The privileged job analyzes the exact merge commit (base + PR head) built by the unprivileged job. Its SHA is read
  from the artifact, so it is strictly validated (40 hex characters) and verified: the commit is fetched from the base
  repository, and its second parent must equal the PR head SHA resolved from the GitHub API.
- PR number, branches and SHA come from the GitHub API/event, never from the artifact content.
- Symlinks, `sonar-project.properties` and `.sonarcloud.properties` from the fork are removed; only expected build outputs (`target/classes`, `target/generated-sources`, `target/dependency`, aggregated Jacoco report) are taken from the artifact; unsafe paths are ignored.
- No Maven cache in the privileged job; the artifact is deleted after the analysis.
- The repository must run the build with the `jacoco` profile producing `<distribution_module>/target/dependency` and the aggregated report.

### Docs validation
Composite GitHub Action to check that the Sphinx documentation builds without warnings.

#### What it does
- Setup Python
- Install the documentation requirements
- Build the HTML documentation in strict mode (`-W --keep-going`): any warning fails the build.

#### Usage
```yaml
jobs:
  docs:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: powsybl/github-ci/powsybl-docs-check@<major version>
```

#### Inputs

| Input               | Required | Default            | Description                                     |
|---------------------|----------|--------------------|-------------------------------------------------|
| `docs_directory`    | ❌       | `docs`             | Directory containing the Sphinx documentation   |
| `requirements_file` | ❌       | `requirements.txt` | Requirements file, relative to `docs_directory` |
| `python_version`    | ❌       | `3.12`             | Python version used to build the documentation  |

#### Outputs

| Output   | Description                                                |
|----------|------------------------------------------------------------|
| `result` | Result of the documentation build: `success` or `failure`  |

#### Requirements

- The documentation directory must contain a Sphinx `Makefile`.
- The calling job needs the `pull-requests: write` permission to write the potential warnings as a comment on the PR. This step is skipped for pull requests coming from forks, where the token is read-only.
- Supported OS: `Linux`

## Available composite actions for frontend CI

- [Frontend Dev CI](#frontend-dev-ci)
- [License headers](#license-headers)
- [Browser tests](#browser-tests)

### Frontend Dev CI
Default composite GitHub Action for PowSyBl JavaScript / TypeScript projects.

#### What it does
- Checkout the project sources
- Setup Node.js with npm cache
- Install dependencies (`npm ci`)
- Run the licenses check
- Build the project
- Run unit tests with coverage
- Run the SonarCloud analysis

#### Usage
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: powsybl/github-ci/frontend/dev@<major version>
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          sonar_token: ${{ secrets.SONAR_TOKEN }}
```
#### Inputs
| Input               | Required | Default                    | Description                     |
|---------------------|----------|----------------------------|---------------------------------|
| `github_token`      | ✅       | —                          | GitHub token                    |
| `sonar_token`       | ✅       | —                          | Sonar token                     |
| `node_version`      | ❌       | `24`                       | Node.js version                 |
| `licenses_command`  | ❌       | `npm run licenses-check`   | Licenses check command          |
| `build_command`     | ❌       | `npm run build:all`        | Build command                   |
| `test_command`      | ❌       | `npm run test:coverage`    | Unit tests + coverage command   |

#### Requirements
- Supported OS: `Linux`

<hr/>

### License headers
Composite GitHub Action to check source file license headers with [Apache SkyWalking Eyes](https://github.com/apache/skywalking-eyes).

#### What it does
- Checkout the project sources
- Setup Node.js
- Check license headers using the configured `.licenserc.yaml`

#### Usage
```yaml
jobs:
  license-headers:
    runs-on: ubuntu-latest
    steps:
      - uses: powsybl/github-ci/frontend/license-headers@<major version>
```

#### Inputs

| Input          | Required | Default                           | Description                         |
|----------------|----------|-----------------------------------|-------------------------------------|
| `node_version` | ❌       | `24`                              | Node.js version                     |
| `config`       | ❌       | `.github/config/.licenserc.yaml`  | Path to the SkyWalking Eyes config  |

#### Requirements

- A SkyWalking Eyes config file must exist at the given `config` path
- Supported OS: `Linux`

<hr/>

### Browser tests
Composite GitHub Action to run Vitest Playwright browser tests and upload failure screenshots.

#### What it does
- Checkout the project sources
- Setup Node.js with npm cache
- Install dependencies (`npm ci`)
- Build the project
- Run browser tests
- On failure, upload screenshots as an artifact

#### Usage
Prefer running the job in a Playwright container:

```yaml
jobs:
  browser-tests:
    runs-on: ubuntu-latest
    container:
      image: mcr.microsoft.com/playwright:v1.62.1-noble
    steps:
      - uses: powsybl/github-ci/frontend/browser-tests@<major version>
```

#### Inputs

| Input                      | Required | Default                       | Description                           |
|----------------------------|----------|-------------------------------|---------------------------------------|
| `node_version`             | ❌       | `24`                          | Node.js version                       |
| `build_command`            | ❌       | `npm run build:all`           | Build command                         |
| `browser_test_command`     | ❌       | `npm run test:browser`        | Browser test command                  |
| `screenshot_artifact_name` | ❌       | `browser-failure-screenshots` | Artifact name for failure screenshots |

#### Requirements

- Failure screenshots are expected under `packages/**/__screenshots__/**/*.png`
- Supported OS: `Linux`

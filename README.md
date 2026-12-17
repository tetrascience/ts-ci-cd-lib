# ts-ci-cd-lib <!-- omit in toc -->

Reusable CI/CD workflows for TetraScience repositories.

## Table of Contents <!-- omit in toc -->

- [Workflows](#workflows)
  - [actionlint](#actionlint)
  - [knip](#knip)
  - [publish-npm-package](#publish-npm-package)
  - [check-links](#check-links)
  - [e2e-codebuild](#e2e-codebuild)
- [Actions](#actions)
  - [coverage-check](#coverage-check)
  - [install-jfrog-npm-package](#install-jfrog-npm-package)

## Workflows

Examples below use `@main` for readability. Production callers should pin reusable workflow references to an immutable release tag or commit SHA.

### actionlint

Reusable workflow that runs [actionlint](https://github.com/rhysd/actionlint) to lint all GitHub Actions workflow files in the repo. Catches syntax errors, type mismatches, deprecated features, and security issues in workflow YAML.

#### Usage

```yaml
jobs:
  actionlint:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/ghactionlint.yml@main
```

#### Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `actionlint_version` | actionlint version to install | No | `"1.7.12"` |
| `actionlint_sha256` | SHA-256 of `actionlint_<version>_linux_amd64.tar.gz` (must match `actionlint_version`) | No | pinned to default version |
| `zizmor_version` | zizmor version to install | No | `"1.16.3"` |
| `zizmor_sha256` | SHA-256 of `zizmor-x86_64-unknown-linux-gnu.tar.gz` (must match `zizmor_version`) | No | pinned to default version |

Both binaries are downloaded from GitHub release assets and verified against pinned SHA-256 hashes. To bump either tool, set the `*_version` input alongside the matching `*_sha256`.

#### zizmor online audits

zizmor runs with the caller's default `GITHUB_TOKEN`, which enables its online audits (`impostor-commit`, `known-vulnerable-actions`, `ref-confusion`, `stale-action-refs`). That token cannot see other private or internal repositories. If a workflow references one, for example an internal reusable workflow by branch, those audits cannot run and zizmor aborts with exit code 1 and no result.

The workflow then re-runs zizmor with `--no-online-audits`, reports that result, and emits a warning naming the cause. Findings still fail the job, and so does any other error, including an error in the offline run. A broader token is deliberately not used. On a pull request from a branch in the same repository, that branch's own workflow files run with the token, so anyone who can push a branch could read it.

---

### knip

Reusable workflow that runs [knip](https://knip.dev/) to detect unused dependencies, exports, types, and files. Handles checkout, Node setup, Corepack, registry auth, install, and caching — callers just wire it up.

#### Usage

```yaml
jobs:
  knip:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/knip.yml@main
    secrets:
      AUTH_TOKEN: ${{ secrets.JFROG_ARTIFACTORY_READ_NPM_AUTH }}
      REGISTRY: ${{ secrets.JFROG_ARTIFACTORY_NPM_VIRTUAL_URL }}
```

#### With options

```yaml
  knip:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/knip.yml@main
    with:
      working_directory: packages/my-lib
      args: "--include dependencies"
    secrets:
      AUTH_TOKEN: ${{ secrets.JFROG_ARTIFACTORY_READ_NPM_AUTH }}
      REGISTRY: ${{ secrets.JFROG_ARTIFACTORY_NPM_VIRTUAL_URL }}
```

#### Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `node_version` | Node.js version | No | `"20"` |
| `knip_version` | Knip version to run | No | `"6.10.0"` |
| `working_directory` | Directory to run knip in | No | `"."` |
| `args` | Additional arguments passed to knip | No | `""` |

#### Secrets

| Secret | Description | Required |
|--------|-------------|----------|
| `AUTH_TOKEN` | JFrog npm auth token (for installing private deps) | No |
| `REGISTRY` | JFrog virtual registry URL | No |

#### Husky pre-commit

Same tool, no workflow needed — add directly to `.husky/pre-commit`:

```sh
npx --yes knip@6.10.0 --include dependencies
```

#### Knip config

For most repos, knip works out of the box. If you need to ignore specific patterns, create `knip.json`:

```json
{
  "ignore": ["src/generated/**"],
  "ignoreDependencies": ["@types/*"]
}
```

---

### publish-npm-package

Reusable workflow for publishing npm packages to JFrog Artifactory or the public npm registry.

#### Usage

```yaml
name: Publish

on:
  push:
    tags:
      - "v*"

jobs:
  publish:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/publish-npm-package.yml@main
    with:
      node_version: "20"
    secrets:
      AUTH_TOKEN: ${{ secrets.JFROG_AUTH_TOKEN }}
      REGISTRY: ${{ secrets.JFROG_NPM_REGISTRY }}
      PUBLISH_REGISTRY: ${{ secrets.JFROG_NPM_PUBLISH_REGISTRY }}
```

#### Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `node_version` | Node.js version | No | `"20"` |
| `working_directory` | Directory containing the package to publish | No | `"."` |
| `prerelease_tag` | Prerelease tag for version suffix and npm dist-tag (e.g., alpha, beta). Leave empty for non-prerelease versions. | No | `""` |
| `prerelease_version` | Exact prerelease version to publish (e.g., `1.2.0-beta.3`), instead of `<package.json version>-<prerelease_tag>.<run_number>.<run_attempt>`. Use it to number prereleases yourself, for example per release line. Requires `prerelease_tag`, and must be `X.Y.Z-<prerelease_tag>.<identifiers>`. The version is published as given, so a re-run of a successful publish fails (npm rejects a version that already exists). | No | `""` |
| `run_tests` | Whether to run tests before publishing | No | `true` |
| `publish_to_public_npm` | Set to true to confirm publishing to public npm registry | No | `false` |
| `pre_install_command` | Shell command to run after checkout and before registry auth + install. Runs at repo root (not `working_directory`). Use for codegen that produces the `working_directory` contents, and keep the value static in the caller workflow. | No | `""` |

#### Secrets

| Secret | Description | Required |
|--------|-------------|----------|
| `AUTH_TOKEN` | Authentication token for JFrog Artifactory | No |
| `REGISTRY` | JFrog Artifactory npm registry URL (for installing dependencies) | No |
| `PUBLISH_REGISTRY` | Registry URL for publishing the package | Yes |

#### Publishing to Public npm Registry

To publish to the public npm registry (`https://registry.npmjs.org`):

1. Set `publish_to_public_npm: true` in the workflow inputs
2. Configure npm trusted publishing for the package
3. Set `PUBLISH_REGISTRY` to `https://registry.npmjs.org`

The workflow uses OIDC trusted publishing for public npm publishes and automatically updates the package scope from `@tetrascience` to `@tetrascience-npm` when publishing to the public registry.

### check-links

Reusable workflow for checking broken links in markdown files using [lychee](https://lychee.cli.rs/). The calling repository provides its own `lychee.toml` configuration file in the repo root.

#### Usage

```yaml
name: Link Check

on:
  push:
    branches: [main]
    paths: ["**/*.md", "lychee.toml", ".lycheeignore"]
  pull_request:
    paths: ["**/*.md", "lychee.toml", ".lycheeignore"]
  schedule:
    - cron: "0 8 * * 1"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  check-links:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/check-links.yml@main
```

#### Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `lychee_args` | Arguments passed to lychee. The calling repo's `lychee.toml` handles most configuration. | No | `"--cache --max-cache-age 1d ."` |

#### Secrets

No secrets required. The workflow uses the automatically available `GITHUB_TOKEN` for authenticating with the GitHub API (to avoid rate limits when checking GitHub links).

#### Calling Repo Setup

Create a `lychee.toml` file in your repository root:

```toml
max_concurrency = 4
max_retries = 3
timeout = 20
accept = [200, 204, 301, 429]
exclude = [
  "^http://localhost",
  "^http://127\\.0\\.0\\.1",
  "^https?://example\\.com",
]
```

---

### e2e-codebuild

Deploys a service to a predev environment, runs E2E tests via CodeBuild, and streams results back to the PR.

#### Usage

```yaml
name: E2E Tests

on:
  pull_request:
    types: [opened, synchronize, reopened, labeled]
  push:
    branches: [development]

permissions:
  id-token: write
  contents: read

jobs:
  e2e:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/e2e-codebuild.yml@main
    with:
      environment: predev5
      deploy_paths: 'src/** migrations/** package.json yarn.lock Dockerfile'
      buildspec: buildspec.e2e.yml
    secrets:
      JFROG_ARTIFACTORY_NPM_VIRTUAL_URL: ${{ secrets.JFROG_ARTIFACTORY_NPM_VIRTUAL_URL }}
      JFROG_ARTIFACTORY_READ_NPM_AUTH: ${{ secrets.JFROG_ARTIFACTORY_READ_NPM_AUTH }}
      GITHUB_PAT: ${{ secrets.ARTIFACT_BUILD_GITHUB_TS_DEVOPS_PAT }}
```

#### Environment config

Non-secret test configuration (org slugs, app IDs, subdomain bases, etc.) should live in the service repo as a static config file (e.g. `test/e2e/environments.ts`) keyed by environment name. The workflow passes `E2E_ENVIRONMENT` so tests can select the right config at runtime. Only actual secrets (auth tokens) belong in SSM.

#### Buildspec

Each service provides its own `buildspec.e2e.yml`. The workflow passes the following as CodeBuild environment variables:

| Variable | Description |
|----------|-------------|
| `E2E_ENVIRONMENT` | Target environment name (e.g. `predev3`, `dev`) |
| `JFROG_ARTIFACTORY_URL` | JFrog npm registry URL |
| `JFROG_ARTIFACTORY_AUTH` | JFrog npm credentials, resolved by CodeBuild from SSM (see Secrets below). Absent when the caller's secret is empty. |

Authentication is handled by each service's test setup (e.g. a `globalSetup` that reads the TDP admin password from SSM and logs in). The CodeBuild IAM role has access to read SSM parameters under `/tetrascience/{environment}/platform/ADMIN_PASSWORD`.

Example buildspec:

```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      nodejs: 20
    commands:
      - npm install -g corepack
      - corepack enable
      - YARN_VERSION=$(node -p "require('./package.json').packageManager.split('@')[1]")
      - corepack prepare "yarn@$YARN_VERSION" --activate
      - |
        if [ -n "$JFROG_ARTIFACTORY_URL" ]; then
          yarn config set npmRegistryServer "$JFROG_ARTIFACTORY_URL"
          yarn config set npmAuthIdent "$JFROG_ARTIFACTORY_AUTH"
          yarn config set npmAlwaysAuth true
        fi
      - yarn install --immutable
  build:
    commands:
      - yarn test:e2e
```

#### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `environment` | **Yes** | | Target environment. One of `predev`, `predev2`…`predev8`, `dev`, `preuat`, `uat`. |
| `deploy_paths` | **Yes** | | Globs that trigger deploy. Empty = never deploy (observe-only, see below). |
| `buildspec` | **Yes** | | Path to buildspec in the caller repo |
| `deploy_workflow` | No | `ci.yml` | Workflow waited on after pushing to env branch |
| `image_override` | No | | Override CodeBuild image |
| `compute_type_override` | No | | Override CodeBuild compute (e.g. `BUILD_GENERAL1_MEDIUM`) |
| `stream_codebuild_logs` | No | `false` | Stream raw CodeBuild logs into the GitHub Actions log. Values the build fetches itself (e.g. from SSM) are **not masked** there; the run warns when this is on. |
| `timeout_minutes` | No | `25` | Max minutes for the E2E job |
| `passthrough_env` | No | | Extra **non-secret** env vars for the run, one `NAME=VALUE` per line. Secret-like names are rejected. See below. |
| `gh_environment` | No | | GitHub Environment to source per-env config from. The e2e job runs in it and forwards every `E2E_*` **variable** into the run. See below. |
| `allow_plaintext_fallback` | No | `true` | What to do when the e2e role may not write a credential to SSM. `true` sends it as a `PLAINTEXT` override and warns; `false` fails the run. See Infrastructure below. |

#### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `JFROG_ARTIFACTORY_NPM_VIRTUAL_URL` | **Yes** | JFrog npm registry URL |
| `JFROG_ARTIFACTORY_READ_NPM_AUTH` | **Yes** | JFrog npm read auth. May be empty for a suite that does not install from JFrog. |
| `GITHUB_PAT` | **Yes** | PAT for cross-repo access + deploy push |
| `ZEPHYR_API_TOKEN` | No | Zephyr Scale API token |
| `E2E_USER_PASSWORD` | No | Password of a dedicated e2e login user. Repo or org secret only. |
| `ZEPHYR_CYCLE_KEY` | No | Cycle to record into |
| `ZEPHYR_ACCOUNT_ID` | No | Jira account id for `executedById` |

GitHub secrets are the source of truth, and callers pass them as before. Credentials reach
CodeBuild as **SSM parameter references**, not values: before each build the e2e job writes
every non-empty credential to a SecureString in the target account and sends CodeBuild only
its name, as a `PARAMETER_STORE` environment variable. CodeBuild resolves it with its own role
when the build starts, so the start-build request and the build record (what
`batch-get-builds` and the console show) hold only the parameter name.

| Secret | Variable in the build | Parameter |
|--------|-----------------------|-----------|
| `JFROG_ARTIFACTORY_READ_NPM_AUTH` | `JFROG_ARTIFACTORY_AUTH` | `/tdp/e2e/ci/<repo>/jfrog-npm-read-auth` |
| `ZEPHYR_API_TOKEN` | `ZEPHYR_API_TOKEN` | `/tdp/e2e/ci/<repo>/zephyr-api-token` |
| `E2E_USER_PASSWORD` | `E2E_USER_PASSWORD` | `/tdp/e2e/ci/<repo>/e2e-user-password` |

`<repo>` is the calling repository's name without the owner, so repos do not collide. That is
a naming convention, not isolation: any workflow in the organisation that can assume the e2e
role can overwrite these parameters, or read them through a build it starts. That is the trust
boundary the role already has, since it can start `tdp-e2e` builds. Things to know:

- **Nothing is seeded by hand.** Every run writes the parameters again, so an account that was
  wiped needs no repair, and **rotating the GitHub secret is the only rotation step**.
- **The value stays in SSM** after the run, encrypted with the account's `aws/ssm` key, until
  the next run overwrites it. It is not deleted, because a parallel run of the same repo may
  still be starting its build. A parameter also stays when a caller stops passing the secret,
  and SSM keeps earlier versions in the parameter's history, so a rotated-out value remains
  there until it ages out.
- **One value per repository, credential and account.** Two workflows of one repo must not pass
  different values for the same secret into the same account at the same time: the later write
  wins for both builds. Concurrent writes of the same value are fine; a write that SSM rejects
  as concurrent or throttled is retried up to five times.
- **An empty or absent secret** writes nothing. `JFROG_ARTIFACTORY_AUTH` is then sent empty and
  the other two are not sent, so omitting the Zephyr token leaves the buildspec's own
  `/tdp/e2e/zephyr/api-token` lookup in charge. These three names are reserved: `passthrough_env`
  and Environment vars cannot set them.
- **A value over 4096 bytes fails the run** with a message naming the variable. That is what an
  SSM Standard-tier parameter holds.
- **The value never appears** in a command line or the Actions log: it goes to the AWS CLI
  through a private temporary file that is removed when the step ends.
- **A write that fails stops the run** before the build starts, with one exception, described
  under Infrastructure: a missing `ssm:PutParameter` permission falls back to `PLAINTEXT`.

The Zephyr cycle key and account id are identifiers, not credentials, so they stay plaintext
and are forwarded only when non-empty.

#### Passing per-environment config

The suite runs inside CodeBuild, so GitHub Environment values do not reach the test process on
their own; only what this workflow forwards does. There are two ways to forward config, and they
compose.

**`gh_environment` (recommended for per-environment config).** Set it to a GitHub Environment
name. The e2e job then runs in that Environment and forwards **every non-empty `E2E_*` variable
visible to the job** (org, repo, and the selected Environment, with the Environment winning) into
the run, with no per-variable wiring here. Add a new `E2E_*` var and it flows through
automatically. When `gh_environment` is unset nothing is forwarded, so callers that do not opt in
are unchanged. `E2E_USER_PASSWORD` is never forwarded as a variable even if set as one. It travels
through the `E2E_USER_PASSWORD` secret (see Secrets), which must be a repo or org secret. A
`uses:` caller cannot read Environment `vars` itself, which is why this reads them inside the job.

```yaml
with:
  environment: uat
  deploy_paths: ''
  buildspec: buildspec.e2e.yml
  gh_environment: uat        # forwards every E2E_* var visible to the job
secrets:
  E2E_USER_PASSWORD: ${{ secrets.E2E_USER_PASSWORD }}   # repo or org secret
```

**`passthrough_env` (for literal or repo-level values).** One `NAME=VALUE` per line, blanks
ignored, everything after the first `=` is the value. Use it for values the caller holds directly
(literals or repo-level `vars`), not Environment vars:

```yaml
with:
  passthrough_env: |
    E2E_WEBAPP_ORIGIN=https://example.test
    E2E_ORG_SLUG=${{ vars.E2E_ORG_SLUG }}   # a repo-level var, not an Environment var
```

Precedence when a name comes from more than one source (last wins): `passthrough_env`, then
Environment `E2E_*` vars, then the reserved vars this workflow controls (`E2E_ENVIRONMENT`,
`JFROG_ARTIFACTORY_*`). So the Environment overrides passthrough, and the reserved vars override
both. **Never put secrets in `passthrough_env`**: `with:` inputs are not masked in logs, and the
values are stored as plaintext in the CodeBuild build record. Secrets go through the workflow's
dedicated secret inputs, or the buildspec reads them from SSM under `/tdp/e2e/`. Unset values
interpolate to empty and are dropped; have the suite treat blank as unset.

As a tripwire, a name that looks like a secret fails the run before CodeBuild starts. Names are
split on `_`, compared case-insensitively, and one trailing `S` is dropped from each segment, so
every rule below covers the plural too. A name is rejected when a segment is, or ends in, `TOKEN`,
`PASSWORD`, `PASSWD`, `SECRET` or `APIKEY`, or is `KEY`, `ACCESSKEY`, `PRIVATEKEY`, `SECRETKEY`
or `PASSPHRASE`. Two exceptions keep identifiers usable: a singular `KEY` right after `CYCLE`,
`PROJECT`, `ISSUE`, `SUBDOMAIN`, `CACHE`, `OBJECT`, `PARTITION` or `SORT` (e.g.
`ZEPHYR_CYCLE_KEY`; `PROJECT_KEYS` is still rejected), and a name whose last segment refers to a
secret rather than holding one: `ID`, `ARN`, `NAME`, `PATH`, `FILE`, `URL`, `URI`, `ENDPOINT`,
`HOST`, `HEADER`, `PARAM`, `PARAMETER`, `TTL` or `TYPE`, singular or plural (e.g. `API_KEY_ID`,
`SECRET_ARNS`). So `E2E_API_TOKEN`, `DB_PASSWDS` and `PROJECT_KEYS` fail while `KEYCLOAK_URL`,
`TOKENIZER_MODEL`, `MONKEYS` and `API_KEY_ID` pass. Rename a benign variable that trips it.

> **Buildspec authors:** a buildspec that assigns these unconditionally will clobber
> what the workflow passes. Prefer the inbound value:
> ```sh
> export ZEPHYR_CYCLE_KEY="${ZEPHYR_CYCLE_KEY:-$(aws ssm get-parameter ... || echo "")}"
> ```

#### How it works

1. **check-changes** — compares changed files against `deploy_paths`. Skipped if `deploy_paths` is empty.
2. **deploy** — pushes to the env branch, waits for the deploy workflow to complete. Skipped if no service code changed.
3. **e2e** — uploads source to S3, triggers CodeBuild, writes job summary, and links CloudWatch logs. Raw log streaming is opt-in with `stream_codebuild_logs`.

#### Observe-only mode

Passing `deploy_paths: ''` skips **check-changes** and **deploy**, leaving only the
CodeBuild run. Use it against environments this pipeline does not deploy, so the suite
verifies what is already there rather than what a PR would ship. Those environments
reject a non-empty `deploy_paths` outright.

Pair it with a `workflow_dispatch` trigger in the caller. The caller workflow must exist
on whichever branch you dispatch from.

```yaml
on:
  workflow_dispatch:

jobs:
  e2e:
    uses: tetrascience/ts-ci-cd-lib/.github/workflows/e2e-codebuild.yml@main
    with:
      environment: uat
      deploy_paths: ''
      buildspec: buildspec.e2e.yml
    secrets: ...
```

`GITHUB_PAT` is still declared required even though nothing uses it once the deploy job
is skipped.

#### Infrastructure

The shared CodeBuild project (`tdp-e2e`) must exist in the target account before an
environment can be used. It comes from
[`ts-cloudformation-service/infrastructure/tdp-e2e.yaml`](https://github.com/tetrascience/ts-cloudformation-service/blob/development/infrastructure/tdp-e2e.yaml),
deployed either as a substack of the TDP service stack via `EnableE2E=true` or as a
standalone stack. One project per account serves every repo: source and buildspec are
per-call overrides, and uploads are namespaced by repo name.

The workflow derives the role and bucket names by convention, so an environment's
`CF_ENVIRONMENTS` entry must match that stack's `EnvironmentName`.

The credential parameters (see Secrets above) need no seeding, only one permission: the role
this workflow assumes, `gha-tdp-e2e-<env>`, must allow `ssm:PutParameter` on
`parameter/tdp/e2e/ci/*`. An up-to-date stack grants it. The CodeBuild role already reads
`/tdp/e2e/*`, and the default `aws/ssm` key needs no extra grant.

In an account whose stack predates that permission, the write is denied. The run then sends
that credential the old way, as a `PLAINTEXT` override, and reports it in a warning and in the
job summary, naming the variable and the missing permission. The suite still runs, but the
value is stored in cleartext in the CodeBuild build record, readable by anyone with
`codebuild:BatchGetBuilds` or console access in that account, until the stack is updated.

Only that one case falls back: an access-denied error saying the role has no policy allowing
`ssm:PutParameter`. Any other denial (KMS, an explicit deny, a service control policy, a
permissions boundary) and any other failure to write (validation, network, or throttling that
outlasts the retries) fails the run before the build starts.

Set `allow_plaintext_fallback: false` to fail in that case as well. The default is `true` only
to cover the rollout of the permission, and is meant to flip to `false` once every account
has it.

## Actions

Composite actions are referenced as a **step** (`uses:`) inside your own job, unlike the reusable workflows above (which are referenced at the job level).

### coverage-check

Posts a coverage comment on pull requests and enforces two rules: overall coverage must not regress, and new code must meet a threshold. On pushes to `main` it uploads `coverage-summary.json` as the base for later PR comparisons. It expects istanbul `json` and `json-summary` reports (Vitest: `coverage.reporter: ["json", "json-summary"]`).

#### Usage

Run it after the step that produces coverage:

```yaml
permissions:
  contents: read
  pull-requests: write
  actions: read # to download the base coverage artifact from main

steps:
  - uses: actions/checkout@v4
  # ... install, then e.g. `yarn test:coverage`
  - name: Coverage
    uses: tetrascience/ts-ci-cd-lib/coverage-check@main
    with:
      new-code-threshold: "90"
```

#### Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `coverage-path` | Coverage output directory (with trailing slash) | No | `"coverage/"` |
| `base-coverage-artifact-name` | Name of the base coverage artifact uploaded on `main` | No | `"base-coverage"` |
| `base-retention-days` | Retention for the base coverage artifact | No | `"90"` |
| `new-code-threshold` | Minimum statement coverage % for new code, per file (`0` disables) | No | `"85"` |
| `new-code-mode` | `changed-lines`: measure only statements on lines the PR adds. `whole-file`: measure every touched file's whole coverage (the behaviour before SW-2733) | No | `"changed-lines"` |
| `allowed-coverage-drop` | Percentage points overall line coverage may fall before the regression rule fails | No | `"0"` |
| `source-file-pattern` | Grep regex selecting files the new-code rule applies to | No | `'^src/.*\.(ts\|tsx)$'` |
| `source-file-exclude` | Grep regex excluding files from the new-code rule (empty excludes nothing). `index.ts`/`index.tsx` are always excluded | No | `'\.(test\|spec\|stories)\.(ts\|tsx)$'` |

#### Regression rule

The PR's line coverage is compared with the base on raw covered/total counts. It fails only when coverage fell by more than `allowed-coverage-drop` points **and** the PR leaves more lines uncovered than the base. Line totals move with formatting alone: reformatting a codebase can delete thousands of covered lines and lower the percentage while leaving fewer lines uncovered. That is not a regression.

The base is the coverage artifact from the exact `main` commit the PR was measured on (the first parent of the `pull_request` merge commit, or `pull_request.base.sha` when the caller checks out the PR head). If that commit has no artifact yet, because its `main` run is still in progress or failed, the latest `main` artifact is used and the run logs a notice saying so.

#### New-code rule

In the default `changed-lines` mode, each changed source file is measured on the statements that sit on lines the PR **added**, taken from the `patch` in the pull request files API:

- Files with no added lines (deletions only, pure renames, mode changes) are skipped.
- Change blocks that only reformat code (whitespace and line breaks between tokens, trailing commas, line-ending semicolons that ASI makes optional, comments, quote style, `{" "}` JSX spacers, parentheses around a single arrow parameter, and parentheses wrapping a whole JSX block, return value, arrow body, right-hand side or ternary branch) do not count as added lines, so a Prettier run over legacy code passes. Other parentheses, string/template/regex contents, token-separating whitespace and semantically significant semicolons are compared as written, so `!(a && b)` vs `!a && b`, `a++ + b` vs `a + ++b` and `if (x); run()` vs `if (x) run()` all count as changes.
- Added lines that hold no statements (imports, types, comments, braces) are skipped.
- Each added line is attributed to the innermost statement(s) containing it (all of them when several sit side by side on the line), so covered enclosing statements (a component, a `return (…)`) cannot dilute a new, untested one.
- Otherwise covered/changed statements, floored, must reach `new-code-threshold`. A failure lists each file as `covered/changed statements` with the uncovered line numbers, and annotates the first one.
- When GitHub omits a file's `patch` (diffs that are too large), or the patch cannot be lined up with the checked-out file, that file falls back to whole-file coverage and the run logs a warning naming it.
- Hunks are re-anchored against the checked-out file, so line numbers stay correct when CI measures the merge commit and `main` has moved since the branch point.
- A PR with 3000 or more files fails: the files API stops at 3000, and a partial list would silently skip files.

Set `new-code-mode: whole-file` to keep the previous behaviour, where any file the PR touches must meet the threshold on its whole statement coverage.

### install-jfrog-npm-package

Installs a single npm package that is published **only** to a private JFrog Artifactory registry, as a leaf tarball extracted into an already-installed `node_modules`.

Use this for packages that cannot be added to `package.json` / `yarn.lock` — for example in a repo pinned to the public npm registry, where adding a private dependency would break external contributors' `yarn install`. The action fetches just the one package via `npm pack` and extracts it in place; it deliberately does **not** use `npm install`, which reconciles the whole dependency tree and corrupts a Yarn-managed `node_modules` (`ENOTEMPTY … rmdir node_modules/<pkg>/dist`).

#### Usage

Run it **after** `yarn install` (it extracts into the existing `node_modules`):

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: "24"
      cache: "yarn"
  - run: corepack enable
  - run: yarn install --immutable

  - name: Install ts-lib-zephyr-nodejs (JFrog)
    uses: tetrascience/ts-ci-cd-lib/install-jfrog-npm-package@main
    with:
      package: ts-lib-zephyr-nodejs
      version: "0.4.0"
      # The virtual registry URL is infra info, not a credential — hardcode it
      # (or pass a non-environment-scoped secret).
      registry-url: https://<org>.jfrog.io/artifactory/api/npm/<repo>/
      auth: ${{ secrets.JFROG_ARTIFACTORY_READ_NPM_AUTH }}
```

#### Inputs

| Input          | Description                                                                                          | Required | Default |
| -------------- | ---------------------------------------------------------------------------------------------------- | -------- | ------- |
| `package`      | npm package name to install (e.g. `ts-lib-zephyr-nodejs`). Scoped names are supported.               | Yes      | —       |
| `version`      | Exact version to install (e.g. `0.4.0`).                                                             | Yes      | —       |
| `registry-url` | JFrog virtual (read) registry URL, e.g. `https://<org>.jfrog.io/artifactory/api/npm/<repo>/`.        | Yes      | —       |
| `auth`         | Read-only Artifactory credential; interpreted per `auth-type`. Pass a secret.                        | Yes      | —       |
| `auth-type`    | npm auth field: `_auth` (base64 `username:password`) or `_authToken` (bearer token).                 | No       | `_auth` |

> **auth-type:** most TetraScience `JFROG_ARTIFACTORY_*_NPM_AUTH` secrets are a base64 `username:password` identity (npm `_auth`, equivalent to Yarn's `npmAuthIdent`) — the default. Set `auth-type: _authToken` only if your credential is a bearer token.

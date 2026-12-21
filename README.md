# workflows

Reusable GitHub Actions workflows shared by the GunarsK-portfolio repos, on GitHub-hosted runners. Callers pin a commit SHA.

## Workflows

| Workflow | Called by | Does |
| -------- | --------- | ---- |
| `go-ci.yml` | each Go repo's `ci.yml` | The Go CI below |
| `web-ci.yml` | public-web's and admin-web's `ci.yml` | The web CI below |
| `repo-checks.yml` | every repo's CI, `go-ci.yml` and `web-ci.yml` included | The secret, lint and config checks below |
| `ci-image.yml` | `go-ci.yml` and `web-ci.yml` | Builds the image, scans it with Trivy and pushes it to ghcr.io; `develop` also moves `latest` |
| `e2e.yml` | `go-ci.yml` and `web-ci.yml` | Runs the full e2e suite against the GHCR images, the caller's by its pushed digest |
| `cleanup-pr-image.yml` | each image repo's `cleanup-pr-image.yml` | Deletes a closed pull request's ghcr.io image |
| `release.yml` | each image repo's `release.yml`, on a `v*` tag | Builds the arm64 release image, scans it with Trivy and pushes it to ghcr.io under the tag |
| `require-green-ci.yml` | `release.yml` | Fails unless the caller's `ci.yml` has a successful run for the commit |
| `ci.yml` | pushes and pull requests to this repo's `main` | Runs `repo-checks.yml` on this repo |

Nested calls use `$/.github/workflows/<file>.yml`, which resolves to this repo at the commit running, so a caller's SHA pin pins every nested call too.

### go-ci.yml

Inputs: `image` (default `true`: build, scan and publish the image and scan the Dockerfile), `e2e` (default `false`: run the e2e suite on pull requests) and `go-version` (default `1.27.5`).

1. **Lint** - golangci-lint
2. **Test** - unit tests with race detection; coverage to Codecov and as the `coverage-report` artifact (`coverage.html`)
3. **Vulnerability Scan** - govulncheck over the dependencies
4. **CI image** - `ci-image.yml`, when `image` is set
5. **E2E** - `e2e.yml` with the pushed digest, on same-repo pull requests when `e2e` is set
6. **Security Analysis** - gosec, SARIF to the Security tab
7. **Code Quality Checks** - `go mod tidy`, gofmt, go vet and ineffassign
8. **Repo checks** - `repo-checks.yml`; the Dockerfile scan runs when `image` is set
9. **CI Success** - fails when a job above failed or was cancelled; a skipped job passes

### web-ci.yml

Inputs: `node-version` (default `26`), `build-args` (the image's `VITE_*` arguments, one per line) and `e2e` (default `false`).

1. **Lint** - ESLint, `npm run typecheck` when the repo has that script, and Prettier over the whole repo
2. **Test** - Vitest
3. **Build** - `vite build`; `dist/` as the `build-output` artifact
4. **Security Audit** - `npm audit --omit=dev --audit-level=high`
5. **Security Analysis** - Semgrep `p/default`, SARIF to the Security tab
6. **CI image** - `ci-image.yml` with `build-args`
7. **E2E** - as in `go-ci.yml`
8. **Repo checks** - `repo-checks.yml` with the Dockerfile scan
9. **CI Success** - as in `go-ci.yml`

### repo-checks.yml

| Job | Checks | Input |
| --- | ------ | ----- |
| Secret Scanning | TruffleHog over the full history | always runs; `trufflehog-exclude-detectors` (default `JDBC,Roaring`) sets the skipped detectors |
| Markdown Lint | markdownlint-cli2 with the repo's config | `markdown-lint` (default `true`); `markdown-globs` adds globs |
| Workflow Lint | actionlint over the repo's workflows | always runs; `actionlint-ignore` drops matching errors |
| Dockerfile Scan | Trivy config scan, failing on CRITICAL and HIGH | `dockerfile-scan-ref`, the path to scan; empty skips |
| YAML Lint | yamllint with the repo's `.yamllint.yml` | `yaml-lint` |
| Docker Compose Validation | `docker compose config` | `compose-validate` |
| SQL Lint | sqlfluff, postgres dialect | `sql-lint-paths`, space-separated; empty skips |

`persist-credentials` (default `true`) sets the checkouts' option; the Dockerfile scan never keeps the token.

### ci-image.yml

The image is tagged `pr-<number>` on a pull request and `sha-<short commit>` otherwise, carries the pull request's head commit (else the pushed commit) as its revision label, and outputs the pushed `digest`. One Trivy scan feeds the Security tab and fails the job on CRITICAL and HIGH before the push. `latest` moves only while the run's commit is still `develop`'s head. Input `build-args` adds build arguments. Docker Hub login runs only when both Docker Hub secrets are passed.

### e2e.yml

Checks out `infrastructure`, `database` and `e2e-tests`, pulls the eight service images (the caller's by the `digest` input, the rest at `latest`), starts the stack with infrastructure's `docker-compose.ci.yml` overlay, waits for every service's health, and runs `run_tests.py` in the Playwright image inside Traefik's network namespace: four tests at once on four CPUs, with 15-second waits, stopping after three failures. The suite logs in with the seeded dev accounts. It uploads `test-results/` and dumps the service logs on failure.

### release.yml

After `require-green-ci.yml` passes, builds the image for `linux/arm64` on a GitHub-hosted `ubuntu-24.04-arm` runner, fails on CRITICAL and HIGH vulnerabilities before the push, pushes it under the tag and writes its digest to the job summary. A tag already on ghcr.io is reused when its image carries the run's commit as `org.opencontainers.image.revision`, so a re-run reports the published digest; built from another commit, it fails, as a moved tag needs a new version. `latest` never moves. Input `build-args` adds build arguments.

### Fork pull requests

Build, test and scan jobs run on fork pull requests. What needs a write token or the pushed image skips: the image push, the SARIF uploads and the e2e job. A skipped job passes `CI Success`.

## Calling

```yaml
jobs:
  ci:
    uses: GunarsK-portfolio/workflows/.github/workflows/go-ci.yml@<sha> # main
    secrets:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
    permissions:
      contents: read
      packages: write
      security-events: write
```

An image repo's `release.yml`:

```yaml
on:
  push:
    tags: ['v*']

permissions:
  contents: read

jobs:
  release:
    uses: GunarsK-portfolio/workflows/.github/workflows/release.yml@<sha> # main
    permissions:
      contents: read
      packages: write
      actions: read
```

Callers pin the full commit SHA with a `# main` comment, never a tag or branch; Renovate bumps it.

A called workflow gets no more permissions than its caller job grants:

| Workflow | Caller job grants |
| -------- | ----------------- |
| `go-ci.yml`, `web-ci.yml`, `ci-image.yml` | `contents: read`, `packages: write`, `security-events: write` |
| `repo-checks.yml` | `contents: read` |
| `e2e.yml` | `contents: read`, `packages: read` |
| `cleanup-pr-image.yml` | `packages: write` |
| `release.yml` | `contents: read`, `packages: write`, `actions: read` |

## Secrets

Callers pass each secret by name, never `secrets: inherit`. No job needs one to pass.

| Secret | Set on | Used for |
| ------ | ------ | -------- |
| `CODECOV_TOKEN` | organization | Coverage upload in `go-ci.yml`; without it the upload fails softly |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | optional | Docker Hub login before the CI image build, against pull rate limits |

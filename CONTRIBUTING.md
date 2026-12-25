# Contributing

Pull requests are squash merged into `main`. The branch prefix sets the
[next version](RELEASES.md#versions).

## Setup

Install Go (the version in `go.mod`), golangci-lint (built with that version),
and `jq` 1.7 or later, then:

```sh
export PIP_UPLOADED_PRIOR_TO=P7D
python3 -m venv .venv
.venv/bin/pip install -r ci/requirements.txt
export PATH="$PWD/.venv/bin:$PATH"
pre-commit install
```

`pre-commit install` also adds a push hook that scans the pushed commits for
secrets with gitleaks.

## Checks

```sh
go test -race -coverprofile=coverage.out ./...
go tool cover -func=coverage.out | tail -n 1
GOOS=linux golangci-lint run ./...
GOOS=darwin golangci-lint run ./...
go tool -modfile=ci/tools/go.mod govulncheck ./...
shellcheck -s sh scripts/*.sh
yamllint --strict .
go build -o bin/mcp-allowlist-proxy ./cmd/mcp-allowlist-proxy
sh scripts/test-check-server-tools.sh bin/mcp-allowlist-proxy
pre-commit run --all-files
```

The total test coverage, which the second command prints, must be at least 90 percent.

## Continuous integration

Jobs of the continuous integration (CI) workflow, `.github/workflows/ci.yaml`,
which runs on pull requests, on `main`, and weekly:

| Job | Does |
|---|---|
| Lint | golangci-lint for Linux and macOS, shellcheck, yamllint, and the pre-commit hooks |
| Secret scan | gitleaks over the checked-out commit's history |
| Test and build | Tests with at least 90 percent coverage, govulncheck, linked modules' licenses against `ci/allowed-licenses`, and builds for macOS and Linux |
| Server allowlists | Checks that each server image is pinned by tag and full digest, and each server's tools against its [lists](docs/allowlists.md). Images run with no network and no capabilities; the Snyk command-line tool runs on the runner with no token |
| SonarCloud | Sends the analysis and test coverage, and fails when the quality gate does, which includes 80 percent coverage of new code. Runs on pushes to `main` and on this repository's own pull requests |
| Snyk | Fails on a high or critical issue in `ci/requirements.txt`, a scan error, or a missing token |
| Tool drift | Weekly; opens an issue when Go, Python, gitleaks, or the Snyk command-line tool is behind its latest release |

### Tool versions

| Tools | Pinned in | Updated by |
|---|---|---|
| Python tools | `ci/requirements.txt` | Dependabot |
| actionlint, golangci-lint, and the other hooks | `.pre-commit-config.yaml` | Dependabot |
| govulncheck and go-licenses | `ci/tools/go.mod`, a module apart from the proxy's build | Dependabot |
| Actions, by commit | `.github/workflows` | Dependabot |
| Go | `go.mod`, `ci/tools/go.mod`, and the golangci-lint hook | Hand |
| gitleaks, the Snyk command-line tool, and Python | `.github/workflows/ci.yaml`, all but Python with a checksum | Hand |

### Package cooldown

CI installs no Python package released less than seven days ago
(`PIP_UPLOADED_PRIOR_TO` in `ci.yaml`), and Dependabot's version updates wait the
same seven days.

Its security updates do not wait, so CI fails on one for a Python package until
the release is seven days old. To merge it sooner, push a commit to its branch
that sets `PIP_UPLOADED_PRIOR_TO` to `P0D` in `ci.yaml`, and restore `P7D` once
the release is seven days old.

### Secrets

- `SNYK_TOKEN` is both an Actions and a Dependabot secret, because Dependabot's
  pull requests cannot read Actions secrets.
- `AWS_SONARCLOUD_ROLE_ARN` is the Amazon Resource Name (ARN) of an Amazon Web
  Services (AWS) role. The SonarCloud job assumes it with the run's OpenID Connect
  (OIDC) token and reads the SonarCloud token from Systems Manager Parameter
  Store. Dependabot and fork pull requests get no OIDC token and skip the job;
  `main` is analyzed after their merge.

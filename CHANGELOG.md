# Changelog

- 2026-12-30
  - The workflow files are checked by arbitre v3.2.0, a maintained fork of actionlint, instead of actionlint, because actionlint has had no commit since April 2026. The checks stay the same, plus about 15 that only arbitre has. arbitre knows the Ubuntu 26.04 runner labels, so `.github/actionlint.yaml` is removed. Until 2027-01-03, the job's hooks step accepts Python packages uploaded before 2026-12-27, because this release is less than seven days old. Found internally from backlog item 345.
- 2026-12-25
  - Every job runs on GitHub's Ubuntu 26.04 image instead of Ubuntu 24.04, and the Tool drift call moves to v1.1.3, which does too. `.github/actionlint.yaml` declares the `ubuntu-26.04` label, which actionlint v1.7.12 does not know yet. Found internally from backlog item 664.
  - Continuous integration (CI) installs no Python package released less than seven days ago, dependencies and those of pre-commit's Python hooks included, so a compromised release has a week to be found before CI runs it. Dependabot's version updates wait the same seven days, and `CONTRIBUTING.md` says how to merge a security update sooner. Found internally from backlog item 861.
  - The release workflow's three `grep -q` checks read saved output instead of a pipe, because shellcheck 0.12 refuses the pipe (SC2337). They check the same things as before. Found internally from backlog item 664.
- 2026-12-23
  - The README is shorter: usage, the full threat model, and the allowlist files move to `docs/`, each server's section to `servers/<name>/README.md`, and the release steps to `RELEASES.md`; continuous integration (CI) and the checks to run are in `CONTRIBUTING.md`. The documentation now names `createNotification` instead of `addNotification`, and a release that exists in the verification example. Found internally from backlog item 847.
  - The README shows badges for the Release workflow, the latest release, the SonarCloud quality gate, and test coverage. Found internally from backlog item 847.
  - `yamllint --strict .` passes in a clone that holds the `.venv` that `CONTRIBUTING.md` creates, because yamllint skips what `.gitignore` lists, which now has `.venv/`. Found internally from backlog item 848.
  - `CONTRIBUTING.md` no longer asks for gitleaks: pre-commit builds it for the push hook. Found internally from backlog item 848.
- 2026-12-12
  - The proxy is built and tested with Go 1.27.5 (`go.mod`, the CI tool module, and the golangci-lint hook) in place of 1.27.4, whose standard library govulncheck reports as affected by four fixed vulnerabilities the proxy reaches, in `net/http` (among them GO-2026-7051 and GO-2026-7049) and `encoding/json` (GO-2026-7038). The README's minimum Go is 1.27.5. Found internally from backlog item 746.
- 2026-12-11
  - The `servers/uptime-kuma` pin moves from mcp-uptime-kuma 0.17.0 to 0.18.0, which keeps each monitor's maintenance flag current as maintenance windows change and leaves the tool definitions (`src/tools/`) untouched, so the allowlist and hidden list keep their entries and `tools.lock` its hashes. Found internally from backlog item 746.
- 2026-12-06
  - CI steps that test a value hand it to `grep` as a here-string, or capture a command's output first, instead of piping it into `grep -q`: under `pipefail` an early-exiting `grep` can fail the writer and so the step (shellcheck SC2337, reported once Homebrew's shellcheck was upgraded).
  - Continuous integration (CI) pins the Snyk command-line tool 1.1309.1 (by version and checksum) in place of 1.1308.4, the newest releases the CI runners can install. Found internally from backlog item 637.
- 2026-12-05
  - Every release binary is built from a clean tree: all but the first binary of each release carried a `+dirty` version stamp because the release wrote binaries into the untracked `dist/` (v0.1.0) and `build/` (v0.2.0-rc.1). Both are now ignored, and the release fails when a binary's build information does not show `vcs.modified=false`.
  - Each release binary is published in an archive, `mcp-allowlist-proxy-<version>-<os>-<arch>.tar.gz`, with the license texts it must carry: the repository's `LICENSE` and the Go standard library's, under `third_party/go/`. The bare `mcp-allowlist-proxy-<os>-<arch>` release files are gone. The release build checks and collects the texts with go-licenses v2.0.1, pinned in `ci/tools/go.mod`. Found internally from backlog item 713.
  - Continuous integration (CI) fails when a module linked into the macOS or Linux build carries a license not on `ci/allowed-licenses` (BSD 2-Clause, BSD 3-Clause, MIT, ISC, and Apache 2.0), and govulncheck also scans the go-licenses binary built from the CI tool module. Found internally from backlog item 713.
  - The README's Licenses section names the repository's license and the Go standard library's license, the only third-party code in the release binaries. Found internally from backlog item 712.
- 2026-11-23
  - Continuous integration (CI) retries each pinned tool download (`--retry 8 --retry-delay 30 --retry-max-time 300 --retry-all-errors`) for up to about five minutes, so a passing error from GitHub's release download service, such as the 504 replies of 2026-11-08, no longer fails the job before its checks run; the SHA-256 check after each download is unchanged. Found internally from backlog item 516.
- 2026-11-22
  - Continuous integration (CI) installs Python 3.13.18 with `actions/setup-python` (`PYTHON_VERSION` in the workflow's `env:` block) in every job that runs Python, instead of using the runner image's own `python3`, whose version changed with the image. The weekly Tool drift job checks the pin against its line's latest patch release. Found internally from backlog item 536.
- 2026-11-21
  - The `servers/uptime-kuma` pin moves from mcp-uptime-kuma 0.15.0 to 0.17.0. 0.16.0 renamed tools and merged the pause and resume pairs, so the allowlist now names `listMaintenanceWindows`, `createNotification`, `createTag`, `createMaintenanceWindow`, `updateMaintenanceWindow`, `setMonitorActive`, and `setMaintenanceWindowActive`, and `getHeartbeats` is gone. Of the 30 tools 0.17.0 adds, the allowlist admits the read-only ones except `listAPIKeys` and `listPM2Processes`, plus `updateTag` and `testNotification`; the rest (history and database resets, settings, incidents, proxies, remote browsers, API keys, `testChrome`) are in `hidden.txt`. 34 of the server's 67 tools are allowed, and `tools.lock` holds the new hashes. Found internally from backlog item 627.
  - `scripts/check-server-tools.sh` reads the tools/list reply's own `nextCursor`, as the proxy does, instead of searching the reply's text for it: mcp-uptime-kuma 0.17.0's paged list tools declare a `nextCursor` property in their output schemas, which the text search took for a paged tool list. `scripts/test-check-server-tools.sh` covers both cases. Found internally from backlog item 627.
  - Releases: a signed release candidate tag `vX.Y.Z-rc.N` on `main` runs the new Release workflow, which tests, builds the macOS (arm64 and amd64) and Linux (amd64) binaries with `-version` set from the tag, and publishes a pre-release with a `SHA256SUMS` file and build provenance attestations; a signed `vX.Y.Z` tag on the same commit publishes the candidate's own files, checked against both, without rebuilding. Found internally from backlog item 573.
  - `scripts/next-version.sh` proposes the next version from the branch prefixes of the pull requests merged since the last release (`fix/` patch, `feat/` minor, `major/` major), and `CONTRIBUTING.md` covers the branch prefixes and cutting a release.
- 2026-11-19
  - Dependabot raised the `servers/uptime-kuma` pin to mcp-uptime-kuma 0.15.0, which adds the read-only `getMonitorTypeFields` tool and moves type-specific monitor settings into a `typeFields` argument of `createMonitor` and `updateMonitor`. The allowlist admits `getMonitorTypeFields`, since those two tools no longer describe the fields themselves, and `tools.lock` holds the new hashes; every tool's other fields changed because 0.15.0 adds Model Context Protocol (MCP) annotations (read-only, destructive, and idempotent hints) to all of them.
- 2026-11-18
  - A Snyk job in continuous integration (CI) tests the Python tools pinned in `ci/requirements.txt`, which Snyk's repository import skips, and fails on any high or critical issue, a scan error, or a missing `SNYK_TOKEN` secret. The Snyk CLI 1.1308.4 is downloaded from its GitHub release and verified by its checksum; found internally from backlog item 572.
- 2026-11-15
  - SonarCloud analyses the proxy from continuous integration (CI) instead of its automatic analysis, so the analysis now carries test coverage and the quality gate's coverage condition on new code applies. The new `SonarCloud` job runs pysonar, pinned in `ci/requirements.txt`, reading its token from Amazon Web Services (AWS) Systems Manager Parameter Store through OpenID Connect (OIDC). Found internally from backlog item 582.

- 2026-11-14
  - Added `servers/snyk-cli` for the Model Context Protocol (MCP) server built into the Snyk command-line interface (CLI), with the `lite` tool profile and folder trust disabled. The allowlist admits the dependency scan, the static analysis scan, and `snyk_version`, and hides sign-in, sign-out, folder trust, and feedback. Found internally from backlog item 548.
  - The Snyk CLI is pinned as a checksum-verified release in the continuous integration (CI) workflow's `env` (`SNYK_VERSION` 1.1308.4 and `SNYK_SHA256`), which the Server allowlists job downloads and checks, because the CLI is a self-contained binary and its images carry no version tags. Found internally from backlog item 548.
  - The weekly Tool drift job calls the Tool drift workflow v1.1.1, which also checks the `SNYK_VERSION` pin against the latest Snyk CLI release.
  - Added `servers/pysnyk-mcp` for pysnyk-mcp, a read-only MCP server for the Snyk API, pinned to its upstream image by commit tag and digest; 22 of its 23 tools are allowed, and `snyk_list_members`, which returns member email addresses, is hidden. The Snyk API needs an Enterprise plan: on the Free and Team plans its token reaches only the user lookup. Found internally from backlog item 548.
  - The README shows badges for CI on `main`, pre-commit, the Go version, and the license, and this changelog starts, filled in from the repository's history.

- 2026-11-12
  - Builds with Go 1.27.4, which fixes GO-2026-6859 (Common Vulnerabilities and Exposures entry CVE-2026-97054), a crash of HTTP/1 servers in the standard library `net/http` package. Found internally from backlog item 547.

- 2026-11-09
  - The weekly Tool drift job calls the Tool drift workflow v1.1.0, which also reads the Go version in `go.mod` and opens an issue when a newer patch release of its line exists or the line reaches its end of life. Found internally from backlog item 382.

- 2026-11-03
  - Dependabot raised check-jsonschema from 0.38.2 to 0.39.0, as both the pre-commit hook and the CI Python tool.

- 2026-10-24
  - The CI secret scan downloads gitleaks 8.30.1, up from 8.21.2, verified by its checksum, and the download accepts only HTTPS with Transport Layer Security (TLS) 1.2 or later, so a redirect cannot drop it to plain HTTP. Found internally from backlog item 381.

- 2026-10-23
  - CI fails when an allowed tool's description, input schema, or any other field changes: `servers/<name>/tools.lock` holds a SHA-256 (Secure Hash Algorithm, 256-bit) hash of each, and `scripts/check-server-tools.sh` compares them with the tool list the client sees through the proxy. `scripts/test-check-server-tools.sh` tests that check against a fake server.
  - Dependabot raised the `servers/uptime-kuma` pin to mcp-uptime-kuma 0.12.1, which adds optional database-monitor fields to `createMonitor` and `updateMonitor` and no tool; the list headers and the README name 0.12.1.
  - Tool versions moved where Dependabot updates them: `ci/requirements.txt`, `.pre-commit-config.yaml`, and `ci/tools/go.mod`. pre-commit now runs ripsecrets and detect-private-key, and a pre-push hook runs gitleaks over the commits being pushed. Found internally from backlog items 357, 356, 361, and 380.
  - The secret scan covers the history of the checked-out commit, a weekly Tool drift job reports when the gitleaks pin falls behind, checkouts no longer keep their credentials, and the build moved to Go 1.27.3.
  - Dependabot raised golangci-lint to 2.15.0.

- 2026-10-20
  - First release: an MCP proxy over standard input and output that passes through only the tools on an allowlist and fails closed, reaching the server as a child process or as a Streamable HTTP endpoint. `servers/uptime-kuma` pins the mcp-uptime-kuma image (0.12.0, by digest) and admits 24 of its 35 tools, refusing every delete, status-page, and Docker-host change.
  - CI lints, tests with at least 90 percent coverage, runs govulncheck, scans the history with gitleaks, and checks each pinned server's tools against its lists. The macOS lint step installs golangci-lint for the runner and lints for macOS.

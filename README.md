# mcp-allowlist-proxy

[![CI](https://github.com/cdf-eagles/mcp-allowlist-proxy/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/cdf-eagles/mcp-allowlist-proxy/actions/workflows/ci.yaml?query=branch%3Amain)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit)
[![Go](https://img.shields.io/github/go-mod/go-version/cdf-eagles/mcp-allowlist-proxy)](go.mod)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)

A proxy for Model Context Protocol (MCP) servers that lets through only the
tools named in an allowlist. It speaks MCP over standard input and output to
the client, and reaches the server either as a child process (stdio) or as a
remote endpoint (Streamable HTTP). It removes every other tool from the
server's tool lists, and answers a `tools/call` for any other tool with a
JSON-RPC error without forwarding it.

Use it in front of an MCP server that has no read-only mode or tool filter of
its own, when the client must not be able to call some of its tools. The
guard sits outside the client, so it holds whatever the client or the model
decides to do.

## Threat model

The proxy limits the **client**: what an MCP client, and the model driving
it, can see and call. It does not limit the **server**.

- The server runs with whatever credentials it is given. If those grant full
  access to the backend (as they do for Uptime Kuma, which has a single
  administrator account), a compromised or malicious server release can use
  all of it, and the proxy cannot stop it. The server image or release binary
  and everything in it are the trust boundary; pin it by digest or checksum
  (see `servers/uptime-kuma` and `servers/snyk-cli`) and review every bump.
- In remote mode the allowlist is enforced where the proxy runs, not at the
  endpoint. Anyone holding the endpoint's bearer token can call every tool
  the server offers directly. Treat that token like the backend credential.
- The proxy does not inspect tool descriptions or input schemas either. They
  reach the client as the server sends them, and a description can carry
  instructions meant for the model. CI covers the pinned server only:
  `tools.lock` holds a hash of each allowed tool's metadata, and a server
  bump that changes any of it fails until someone regenerates the file and
  reads what changed. A server that answers differently at run time than the
  image or release CI tested is not caught.
- The proxy does not inspect tool arguments or results. An allowed tool can
  do everything that tool does: `updateMonitor` can rewrite a monitor
  completely. Some tools reach further than their names suggest: a
  notification tool (`addNotification`, `updateNotification`) can point
  alerts and webhooks at any URL, which can carry data out, and a monitor
  tool (`createMonitor`, `updateMonitor`) can make the backend probe any host
  it can reach, internal ones included. Choose the allowlist with that in
  mind.
- Anyone who can run commands as the proxy's user can read the token file
  and talk to the endpoint directly. The proxy is a guard on an MCP session,
  not a sandbox.

## Build

Go 1.27.4 or later, no other dependencies:

```sh
go build -o bin/mcp-allowlist-proxy ./cmd/mcp-allowlist-proxy
```

`bin/` is ignored by git. A build from source reports its version as `dev`;
a release binary reports its release (`mcp-allowlist-proxy -version`).

## Releases

Each release on the
[releases page](https://github.com/cdf-eagles/mcp-allowlist-proxy/releases)
holds an archive for macOS (`darwin-arm64`, `darwin-amd64`) and Linux
(`linux-amd64`), `mcp-allowlist-proxy-<version>-<os>-<arch>.tar.gz`, holding
the binary and its license texts, plus a `SHA256SUMS` file and a build
provenance attestation for every archive. To check a download before
unpacking it, for example the macOS arm64 archive of version 0.1.1:

```sh
grep ' mcp-allowlist-proxy-0.1.1-darwin-arm64.tar.gz$' SHA256SUMS | shasum -a 256 -c
gh attestation verify mcp-allowlist-proxy-0.1.1-darwin-arm64.tar.gz --repo cdf-eagles/mcp-allowlist-proxy
tar -xzf mcp-allowlist-proxy-0.1.1-darwin-arm64.tar.gz
```

The binaries are not notarized, so macOS refuses to start one that a web
browser downloaded until its quarantine attribute is removed
(`xattr -d com.apple.quarantine mcp-allowlist-proxy-0.1.1-darwin-arm64/mcp-allowlist-proxy`);
`gh release download` sets no such attribute.

Work is squash merged into `main` from `fix/`, `feat/`, `major/`, `build/`,
or `ignore/` branches, and the prefix decides the next version: `fix/` a
patch, `feat/` a minor, and `major/` a major release. `build/`, `ignore/`,
and Dependabot pull requests do not bump the version and ship with the next
release. A release is cut from `main`:

1. `scripts/next-version.sh` proposes the next version from the branch
   prefixes of the pull requests merged since the last release tag (it looks
   them up with the GitHub CLI, `gh`) and prints the tag commands.
2. A signed release candidate tag `vX.Y.Z-rc.N` on a `main` commit runs
   `.github/workflows/release.yaml`, which refuses a tag that is not
   annotated, not verified-signed, or not on `main`, then tests, builds the
   binaries with the version set from the tag, and publishes a pre-release.
3. After the release candidate is proven, the same commit is tagged
   `vX.Y.Z`. The workflow checks the release candidate's files against its
   checksums and attestations and publishes those same files as the
   release; nothing is rebuilt.

See `CONTRIBUTING.md` for cutting a release and `CHANGELOG.md` for changes.

## Usage

```sh
mcp-allowlist-proxy -allow FILE -- COMMAND [ARG...]
mcp-allowlist-proxy -allow FILE -url URL -token-file FILE
```

**Stdio mode** starts `COMMAND` with the proxy's environment and relays
between it and the client. The server's standard error passes through. The
proxy exits with the server's exit status and forwards SIGINT, SIGTERM, and
SIGHUP to it.

**Remote mode** POSTs each client message to `URL` (Streamable HTTP) with
`Authorization: Bearer <token>`, and relays the reply, whether a JSON body or
an event stream. `URL` must be `https://` (plain `http://` only for a
loopback host) and must carry no user information; redirects are never
followed. The token file must be a regular file that grants no access to
group or others. `initialize` is answered before anything else is sent;
other requests run concurrently, so a slow tool call does not hold up the
next one. Every request gets an answer: the server's response, or a JSON-RPC
error when the connection fails, the server answers with an HTTP error or a
redirect, or its reply holds no response. The proxy carries a session id and
protocol version when the server assigns them, and ends the session when the
client closes or on SIGINT, SIGTERM, or SIGHUP.

In both modes the proxy logs to standard error: its version and allowlist
size at start, each refused call (tool name only, quoted and truncated, never
arguments), and the result of each `tools/list` filter when it changes,
including any allowlisted tool the server no longer offers. It never logs the
token.

## Allowlist and hidden list

`allowlist.txt` holds one tool name per line; `#` starts a comment, blank
lines are ignored. Names are matched exactly and case sensitively. An invalid
name, a name listed twice, or a file that names no tools stops the proxy at
start. A tool not on the allowlist is hidden and refused, so a tool added by a
new server release stays blocked until someone lists it.

Each server directory also keeps `hidden.txt`, the tools that were reviewed
and deliberately left off. The proxy does not read it; CI does
(`scripts/check-server-tools.sh`), and fails when the pinned server offers a
tool in neither file, when an allowlisted tool disappears, or when a hidden
tool is no longer offered. A server upgrade therefore cannot merge until
every tool it offers has been decided.

Each server directory also keeps `tools.lock`: one line per allowed tool with
the SHA-256 hash of its description, of its input schema, and of every other
field of its entry in the tool list (title, output schema, annotations, and
so on), each hashed as canonical JSON. `scripts/check-server-tools.sh`
computes the same hashes from the tool list as the client sees it, and fails
when any hash differs, when an allowed tool has no line, or when a line has
no tool. Hidden tools are refused and never reach the client, so they are not
hashed. Write the file with `-w`, which needs `jq` 1.7 or later and writes
only after the other checks pass:

```sh
image=$(sed -n 's/^FROM \([^ ]*\).*/\1/p' servers/uptime-kuma/Dockerfile)
sh scripts/check-server-tools.sh -w bin/mcp-allowlist-proxy servers/uptime-kuma -- \
  docker run --rm -i --network none --cap-drop ALL --security-opt no-new-privileges \
  --pids-limit 256 --memory 512m -e UPTIME_KUMA_URL=http://127.0.0.1:9 "$image"
```

The file holds hashes, so its diff shows which tools changed and which part,
not what the new text says. Read the new descriptions in the server's
release notes or source before committing it.

## What the proxy checks

- Every message in either direction must be a single JSON object. JSON-RPC
  batches from the client are refused with an error; non-JSON lines are
  dropped and logged.
- Messages are decoded by exact key (`method`, `params`, `name`), never by
  case-insensitive matching, and a repeated key keeps its last value, as
  JavaScript's `JSON.parse` does. Client messages are re-encoded from the
  decoded form, so the server receives exactly what the proxy checked.
- Every server message whose result carries a tools list is filtered,
  whatever its id or other keys; request ids are matched by value (`1`,
  `1.0`, and `1e0` are one id).

## Servers

Each directory under `servers/` holds an allowlist, a hidden list, a tool
lock, and the pin of the server they were reviewed against.

### servers/uptime-kuma

For [mcp-uptime-kuma](https://github.com/DavidFuchs/mcp-uptime-kuma), run as
its container image. `Dockerfile` is a pin, never built: it records
`davidfuchs/mcp-uptime-kuma` **0.18.0** by tag and digest, which is the image
CI checks the lists against and the one to deploy.

The allowlist admits reading (monitors and their uptime, heartbeats,
notifications and their types, tags, maintenance windows, incidents, status
pages, Docker hosts, proxies, remote browsers, settings, and database
information), the setup helpers that change nothing, creating, changing,
pausing, and resuming monitors and maintenance windows, creating and changing
notifications and tags, and sending a test notification (34 of the server's
67 tools). Every delete; every status-page, incident, Docker-host, proxy,
remote-browser, API-key, and settings change; every history or database
reset; and the API key list are in `hidden.txt`.

The intended deployment runs the image on a server with its Streamable HTTP
transport (`-t streamable-http`), its bearer token (`MCP_AUTH_TOKEN`) set, and
TLS and source-address limits in a reverse proxy in front of it. The proxy
runs on each client machine in remote mode. Client configuration (Claude
desktop app, `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "uptime-kuma": {
      "command": "/absolute/path/to/mcp-allowlist-proxy/bin/mcp-allowlist-proxy",
      "args": [
        "-allow", "/absolute/path/to/mcp-allowlist-proxy/servers/uptime-kuma/allowlist.txt",
        "-url", "https://kuma-mcp.example.net/mcp",
        "-token-file", "/absolute/path/to/bearer-token-file"
      ]
    }
  }
}
```

The server's HTTP transport rate-limits each source address to 100 requests
in 15 minutes; behind a reverse proxy without `TRUST_PROXY`, every client
shares one budget.

Upgrading: Dependabot opens one pull request per image release. Read the
release notes, decide every new tool in `allowlist.txt` or `hidden.txt`,
regenerate `tools.lock` and read what each changed tool now says, until CI
passes, merge, then deploy the same tag and digest and restart the client.

### servers/pysnyk-mcp

For [pysnyk-mcp](https://github.com/polarpoint-io/snyk-mcp), a Model
Context Protocol server for the Snyk API, run as its container image.
`Dockerfile` is a pin, never built: it records
`ghcr.io/polarpoint-io/snyk-mcp` by its commit tag `sha-bbfed62` and index
digest, which is the image CI checks the lists against and the one to deploy.
Upstream publishes images for linux/amd64 only and tags them by commit, not
by version.

The allowlist admits 22 of the server's 23 tools, all of which read:
organizations, projects, issues, CVEs (Common Vulnerabilities and
Exposures), dependencies, licenses, integrations, project tags, the token's
own user, and single package tests, which count against the organization's
Snyk test limits. `snyk_list_members`, which returns every member's name,
email address, and role, is in `hidden.txt`.

The server reads the Snyk API token from `SNYK_TOKEN` and sends it to
`SNYK_API_URL` (default `https://api.snyk.io/v1`); leave that variable
unset. Run it over standard input and output only: its HTTP transport has
no authentication. The intended deployment runs the image on the client
machine through Podman, with the proxy in stdio mode in front of it and the
token passed from a 1Password secret reference by `op run`. Client
configuration (Claude desktop app, `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "snyk-api": {
      "command": "/absolute/path/to/op",
      "args": [
        "run", "--no-masking", "--",
        "/absolute/path/to/mcp-allowlist-proxy/bin/mcp-allowlist-proxy",
        "-allow", "/absolute/path/to/mcp-allowlist-proxy/servers/pysnyk-mcp/allowlist.txt",
        "--",
        "/absolute/path/to/podman", "run", "--rm", "-i",
        "--platform", "linux/amd64",
        "--read-only", "--tmpfs", "/tmp",
        "--cap-drop", "ALL", "--security-opt", "no-new-privileges",
        "--pids-limit", "256", "--memory", "512m",
        "-e", "SNYK_TOKEN",
        "ghcr.io/polarpoint-io/snyk-mcp:sha-bbfed62@sha256:bc19a8b3a434bc38eb51a78612b46d087eaba9958971654b4ff84928f0939307"
      ],
      "env": {
        "SNYK_TOKEN": "op://VAULT/ITEM/credential"
      }
    }
  }
}
```

`-e SNYK_TOKEN` passes the value from the proxy's environment, so the token
never appears on a command line. On an Apple silicon Mac the image runs
under emulation in the Podman machine.

Upgrading: with no version tags, Dependabot cannot propose a bump. Review
the upstream source at the new commit, pin its `sha-` tag and index digest
in `Dockerfile`, decide every new tool in `allowlist.txt` or `hidden.txt`,
regenerate `tools.lock` and read what each changed tool now says, until CI
passes, merge, then deploy the same tag and digest and restart the client.

### servers/snyk-cli

For the MCP server built into the [Snyk CLI](https://github.com/snyk/cli)
(`snyk mcp`), with the `lite` tool profile and folder trust disabled. The CLI
is a self-contained release binary, not an image, so its pin is
`SNYK_VERSION` and `SNYK_SHA256` in `.github/workflows/ci.yaml`: CI downloads
that release, verifies its checksum, and checks its tool list. On the Snyk
Free and Team plans a personal token authenticates the CLI but has no access
to the Snyk API, which `servers/pysnyk-mcp` needs.

The allowlist admits 3 of the `lite` profile's 7 tools: `snyk_sca_scan`
(open source dependencies), `snyk_code_scan` (static analysis), and
`snyk_version`. `snyk_auth`, `snyk_logout`, `snyk_trust`, and
`snyk_send_feedback` are in `hidden.txt`. Neither scan registers a project
for monitoring. `snyk_code_scan` uploads the scanned source to Snyk.
`snyk_sca_scan` runs the project's package manager, and its `command`
argument names the Python executable it runs, so a client chooses a program
that runs on the client machine; the proxy does not inspect arguments.

The server reads the Snyk token from `SNYK_TOKEN` and the organization from
`SNYK_CFG_ORG`. Client configuration (Claude desktop app,
`claude_desktop_config.json`), with the token passed from a 1Password secret
reference by `op run`:

```json
{
  "mcpServers": {
    "snyk-cli": {
      "command": "/absolute/path/to/op",
      "args": [
        "run", "--no-masking", "--",
        "/absolute/path/to/mcp-allowlist-proxy/bin/mcp-allowlist-proxy",
        "-allow", "/absolute/path/to/mcp-allowlist-proxy/servers/snyk-cli/allowlist.txt",
        "--",
        "/absolute/path/to/snyk", "mcp", "-t", "stdio",
        "--profile=lite", "--disable-trust"
      ],
      "env": {
        "SNYK_TOKEN": "op://VAULT/ITEM/credential",
        "SNYK_CFG_ORG": "ORGANIZATION",
        "SNYK_DISABLE_ANALYTICS": "1"
      }
    }
  }
}
```

A client machine that installs the CLI from a package manager can run a
newer release than the pin. The proxy still hides every tool the allowlist
does not name, but a changed description of an allowed tool reaches the
client unchecked until the pin moves.

Upgrading: the weekly Tool drift job opens an issue when a Snyk CLI release
passes `SNYK_VERSION`. Set the new version and the checksum the release
publishes, decide every new tool in `allowlist.txt` or `hidden.txt`, run
`sh scripts/check-server-tools.sh -w bin/mcp-allowlist-proxy servers/snyk-cli -- SNYK mcp -t stdio --profile=lite --disable-trust`
with `SNYK` replaced by the new release's path, read what each changed tool
now says, and merge when CI passes.

## CI

`.github/workflows/ci.yaml` runs on every pull request and push to `main`,
and weekly:

- **Lint**: golangci-lint for Linux and macOS, shellcheck, yamllint, and the
  pre-commit hooks, which include the workflow and Dependabot schemas,
  actionlint, ripsecrets, and detect-private-key (each tool runs once).
- **Secret scan**: gitleaks over the history of the checked-out commit (on a
  pull request, `main` plus the pull request), from a checksum-verified
  release, on an unshallow clone.
- **Test and build**: `go test -race` with at least 90 percent coverage,
  govulncheck, and builds for macOS (arm64 and amd64) and Linux.
- **Server allowlists**: for each image server, a check that its image is
  pinned by tag and full digest, then `scripts/check-server-tools.sh` against
  that image, run with no network, no capabilities, and limited processes and
  memory; for `snyk-cli`, the same script against the checksum-verified Snyk
  CLI release, run on the runner with no token. A paged tool list fails the check, and so does an allowed tool whose
  description, input schema, or any other field differs from `tools.lock`.
  `scripts/test-check-server-tools.sh` first tests that script against a fake
  server.
- **SonarCloud**: the tests with a coverage profile (`coverage.out`), then the
  analysis and the coverage sent to SonarCloud with pysonar, configured by
  `sonar-project.properties`; fails when the quality gate fails, which
  includes 80 percent coverage of new code. It reads its SonarCloud token from
  Amazon Web Services (AWS) Systems Manager Parameter Store through a role it
  assumes with the run's OpenID Connect (OIDC) token; the role's Amazon
  Resource Name (ARN) is the `AWS_SONARCLOUD_ROLE_ARN` secret. It runs on
  pushes to `main` and on pull requests from this repository's own branches;
  Dependabot and fork pull requests receive no OIDC token and skip it, and
  `main` is analysed when their change merges.
- **Snyk**: the Python tools pinned in `ci/requirements.txt`, tested with the
  Snyk CLI; fails on any high or critical dependency issue, a scan error, or
  a missing `SNYK_TOKEN` secret, which is set both as an Actions secret and
  as a Dependabot secret because Dependabot's pull requests cannot read
  Actions secrets.

Every action is pinned to a commit, and every tool CI installs to an exact
version; the runner image is pinned to Ubuntu 24.04, whose own packages are
not, so the Python the tools run on is installed by `actions/setup-python`
at the exact patch release in `PYTHON_VERSION`. Tool versions live where
Dependabot updates them weekly: the Python tools in `ci/requirements.txt`,
actionlint and the golangci-lint version in `.pre-commit-config.yaml`, and
govulncheck in `ci/tools/go.mod`, a separate module that stays out of the
build. gitleaks and the Snyk CLI are pinned with their checksums in the
workflow, and the weekly run's **Tool drift** job opens an issue when either
falls behind its latest release.

`.github/workflows/release.yaml` runs only for `v*` tags; see Releases.

## Development

See also `CONTRIBUTING.md`.

Gates before committing: `go test -race ./...` (coverage at least 90
percent), `golangci-lint run ./...` for `GOOS=linux` and `GOOS=darwin` with
the committed `.golangci.yml`, `go tool -modfile=ci/tools/go.mod govulncheck ./...`,
`shellcheck -s sh` on every shell script, `yamllint --strict .`,
`sh scripts/test-check-server-tools.sh bin/mcp-allowlist-proxy` (needs `jq`),
and `pre-commit run --all-files`. Run `pre-commit install` once per clone: it also
installs a push hook that runs gitleaks over the commits being pushed.

## Licenses

The files in this repository are under the [BSD 3-Clause license](LICENSE).

The release binaries are statically linked Go programs that use only the Go
standard library, which is under the BSD 3-Clause license and whose source is
at [go.dev](https://go.dev/dl/); `go.mod` requires no other module. Each
release archive carries this repository's `LICENSE` and the Go standard
library's (`third_party/go/LICENSE`), and would carry the `LICENSE` and
`NOTICE` files of any module the binary linked. The release build collects
them with [go-licenses](https://github.com/google/go-licenses), pinned in
`ci/tools/go.mod`, and fails if a linked module's license is not on
`ci/allowed-licenses`; CI runs the same check on every pull request. The
`servers/*/Dockerfile` files only pin the upstream MCP server images the proxy
is tested against: this repository neither builds nor publishes them, and each
keeps its own license.

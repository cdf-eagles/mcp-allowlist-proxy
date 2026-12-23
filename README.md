# mcp-allowlist-proxy

[![CI](https://github.com/cdf-eagles/mcp-allowlist-proxy/actions/workflows/ci.yaml/badge.svg?branch=main)](https://github.com/cdf-eagles/mcp-allowlist-proxy/actions/workflows/ci.yaml?query=branch%3Amain)
[![Release](https://github.com/cdf-eagles/mcp-allowlist-proxy/actions/workflows/release.yaml/badge.svg)](https://github.com/cdf-eagles/mcp-allowlist-proxy/actions/workflows/release.yaml)
[![Latest release](https://img.shields.io/github/v/release/cdf-eagles/mcp-allowlist-proxy)](https://github.com/cdf-eagles/mcp-allowlist-proxy/releases/latest)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=cdf-eagles_mcp-allowlist-proxy&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=cdf-eagles_mcp-allowlist-proxy)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=cdf-eagles_mcp-allowlist-proxy&metric=coverage)](https://sonarcloud.io/component_measures?id=cdf-eagles_mcp-allowlist-proxy&metric=coverage)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit)
[![Go](https://img.shields.io/github/go-mod/go-version/cdf-eagles/mcp-allowlist-proxy)](go.mod)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)

A proxy for Model Context Protocol (MCP) servers that lets a client see and call
only the tools named in an allowlist. Use it in front of a server that has no
read-only mode or tool filter of its own.

The client talks to the proxy over standard input and output (stdio). The server
is a child process or a remote endpoint (Streamable HTTP, the Hypertext Transfer
Protocol (HTTP) transport of MCP).

## Documentation

- [Usage](docs/usage.md): both modes, and what is logged
- [Threat model](docs/threat-model.md): what the proxy checks and does not
- [Allowlists](docs/allowlists.md): the files in `servers/<name>/`
- [Contributing](CONTRIBUTING.md), [releases](RELEASES.md), and
  [changelog](CHANGELOG.md)

Reviewed lists and client configuration for each server:

| Server | Runs as |
|---|---|
| [uptime-kuma](servers/uptime-kuma/README.md) | Remote endpoint |
| [pysnyk-mcp](servers/pysnyk-mcp/README.md), for the Snyk application programming interface (API) | Local container |
| [snyk-cli](servers/snyk-cli/README.md), the Snyk command-line tool | Local binary |

## Threat model

- The proxy limits the client, **not the server**.
- The server can use everything its credentials allow. Its pinned release is the
  trust boundary: review every bump.
- Anyone holding a remote endpoint's bearer token can bypass the proxy and call
  every tool.
- Tool arguments, results, descriptions, and input schemas are not inspected.
- The proxy is not a sandbox: anyone who can run commands as its user can read
  the token file.

Read the [full threat model](docs/threat-model.md) before choosing an allowlist.

## Install

Download and [verify](RELEASES.md#verify-a-download) a release for macOS (arm64
and amd64) or Linux (amd64), or build with Go 1.27.5 or later:

```sh
go build -o bin/mcp-allowlist-proxy ./cmd/mcp-allowlist-proxy
```

A release archive holds no allowlists: take them from `servers/`.

## Use

```sh
mcp-allowlist-proxy -allow FILE -- COMMAND [ARG...]
mcp-allowlist-proxy -allow FILE -url URL -token-file FILE
```

## Licenses

The files in this repository are under the [BSD 3-Clause license](LICENSE).

The release binaries are statically linked Go programs that use only the Go
standard library, also under the BSD 3-Clause license, with its source at
[go.dev](https://go.dev/dl/). Each release archive carries this repository's
`LICENSE`, the Go standard library's (`third_party/go/LICENSE`), and the
`LICENSE` and `NOTICE` files of any other linked module (none today).

The release build collects them with
[go-licenses](https://github.com/google/go-licenses), pinned in
`ci/tools/go.mod`, and fails on a license not in `ci/allowed-licenses`, as does
every pull request's check.

The `servers/*/Dockerfile` files only pin upstream server images. This repository
neither builds nor publishes them, and each keeps its own license.

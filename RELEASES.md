# Releases

[CHANGELOG.md](CHANGELOG.md) lists the changes, and
[GitHub releases](https://github.com/cdf-eagles/mcp-allowlist-proxy/releases) hold
the files: one `mcp-allowlist-proxy-<version>-<os>-<arch>.tar.gz` for each of
`darwin-arm64`, `darwin-amd64`, and `linux-amd64`, and `SHA256SUMS`.

## Verify a download

`SHA256SUMS` covers every archive, and each archive has an attestation of its
build provenance:

```sh
grep ' mcp-allowlist-proxy-0.2.1-darwin-arm64.tar.gz$' SHA256SUMS | shasum -a 256 -c
gh attestation verify mcp-allowlist-proxy-0.2.1-darwin-arm64.tar.gz --repo cdf-eagles/mcp-allowlist-proxy
tar -xzf mcp-allowlist-proxy-0.2.1-darwin-arm64.tar.gz
```

The binaries are not notarized. macOS refuses to start one that a web browser
downloaded until you remove its quarantine attribute; `gh release download` sets
none:

```sh
xattr -d com.apple.quarantine mcp-allowlist-proxy-0.2.1-darwin-arm64/mcp-allowlist-proxy
```

## Versions

| Branch prefix | Raises | For |
|---|---|---|
| `major/` | Major version | A change that breaks how the proxy is run or configured; its changelog item says what a user must change |
| `feat/` | Minor version | New behavior or a new server |
| `fix/` | Patch version | A defect fix |
| `build/`, `ignore/`, and `dependabot/` | Nothing; ships with the next release | Workflows, documentation, tooling, and dependencies |

## Make a release

1. On an up-to-date `main`, run `sh scripts/next-version.sh`. It proposes the
   version from the pull requests merged since the last release and prints the tag
   commands. It needs the GitHub command-line tool, `gh`, and exits 1 when there
   is nothing to release.
2. Run the printed commands for the signed `vX.Y.Z-rc.N` tag. The workflow refuses
   a tag that is not annotated, not verified as signed, or not on `main`. It then
   tests, builds, and publishes a pre-release.
3. Prove the release candidate: [verify a download](#verify-a-download), and check
   that `mcp-allowlist-proxy -version` prints `X.Y.Z`.
4. Run the printed commands for the signed `vX.Y.Z` tag on the same commit. The
   workflow publishes the candidate's own files after checking their checksums and
   attestations.

**A release tag cannot be moved or deleted.** Leave a failed candidate as a
pre-release, and ship the fix as `vX.Y.Z-rc.N+1` from a later `main` commit.

# snyk-cli

Lists for the Model Context Protocol (MCP) server built into the
[Snyk command-line tool](https://github.com/snyk/cli) (`snyk mcp`), with its
`lite` tool profile and folder trust disabled.

**Pin:** `SNYK_VERSION` and `SNYK_SHA256` in
[`.github/workflows/ci.yaml`](../../.github/workflows/ci.yaml), because the tool
is a release binary and not an image.

## Tools

| | |
|---|---|
| [Allowed](allowlist.txt) | `snyk_sca_scan` (open source dependencies), `snyk_code_scan` (static analysis), and `snyk_version` |
| [Hidden](hidden.txt) | `snyk_auth`, `snyk_logout`, `snyk_trust`, and `snyk_send_feedback` |

## Warnings

- `snyk_code_scan` **uploads the scanned source to Snyk**.
- `snyk_sca_scan` runs the project's package manager, and its `command` argument
  names the Python executable to run. **The client therefore chooses a program
  that runs on the client machine**, and the proxy does not inspect arguments.
- A package manager can install a newer release than the pin. Tools not on the
  allowlist stay hidden, but a changed description of an allowed tool reaches the
  client unchecked until the pin moves.

Neither scan registers a project for monitoring.

## Client configuration

`op run` passes the token from a 1Password secret reference. A personal token is
enough on the Snyk Free and Team plans.

For the Claude desktop app, in `claude_desktop_config.json`:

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

## Upgrade

The weekly Tool drift job opens an issue when a newer release exists.

1. Set `SNYK_VERSION`, and `SNYK_SHA256` to the checksum that the release
   publishes for `snyk-linux`.
2. Put every new tool in `allowlist.txt` or `hidden.txt`.
3. Build the proxy and regenerate `tools.lock` (it needs `jq` 1.7 or later),
   with `SNYK` replaced by the new release's path, and read what each changed
   tool now says:

   ```sh
   go build -o bin/mcp-allowlist-proxy ./cmd/mcp-allowlist-proxy
   sh scripts/check-server-tools.sh -w bin/mcp-allowlist-proxy servers/snyk-cli -- \
     SNYK mcp -t stdio --profile=lite --disable-trust
   ```

4. Merge when the checks pass.

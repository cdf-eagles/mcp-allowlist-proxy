# pysnyk-mcp

Lists for [pysnyk-mcp](https://github.com/polarpoint-io/snyk-mcp), a Model Context
Protocol (MCP) server for the Snyk application programming interface (API) that
runs as a container image.

**Pin:** the commit tag and index digest in [`Dockerfile`](Dockerfile), which is
never built. Deploy exactly that image. Upstream publishes images for linux/amd64
only, with no version tags.

## Tools

| | |
|---|---|
| [Allowed](allowlist.txt) | Reading organizations, projects, issues, Common Vulnerabilities and Exposures (CVEs), dependencies, licenses, integrations, project tags, and the token's own user; testing single packages |
| [Hidden](hidden.txt) | `snyk_list_members`, which returns every member's name, email address, and role |

Package tests count against the organization's Snyk test limits.

## Warnings

- Run it over standard input and output only. Its HTTP (Hypertext Transfer
  Protocol) transport has **no authentication**.
- Leave `SNYK_API_URL` unset. The server sends the token to that address (default
  `https://api.snyk.io/v1`).
- On the Snyk Free and Team plans, a personal token has no access to the Snyk API.

## Client configuration

The image runs on the client machine through Podman, behind the proxy in stdio
mode. `op run` passes the token from a 1Password secret reference, and
`-e SNYK_TOKEN` keeps its value off the command line.

For the Claude desktop app, in `claude_desktop_config.json`, with `IMAGE` replaced
by the whole image reference after `FROM` in [`Dockerfile`](Dockerfile):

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
        "IMAGE"
      ],
      "env": {
        "SNYK_TOKEN": "op://VAULT/ITEM/credential"
      }
    }
  }
}
```

On an Apple silicon Mac the image runs under emulation.

## Upgrade

Dependabot cannot propose a bump, because there are no version tags.

1. Review the upstream source at the new commit.
2. Pin its `sha-` tag and index digest in `Dockerfile`.
3. Put every new tool in `allowlist.txt` or `hidden.txt`.
4. [Regenerate `tools.lock`](../../docs/allowlists.md#regenerate-toolslock), and
   read what each changed tool now says.
5. Merge when the checks pass.
6. Deploy the same tag and digest, and restart the client.

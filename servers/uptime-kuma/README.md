# uptime-kuma

Lists for [mcp-uptime-kuma](https://github.com/DavidFuchs/mcp-uptime-kuma), a
Model Context Protocol (MCP) server that runs as a container image.

**Pin:** the tag and digest in [`Dockerfile`](Dockerfile), which is never built.
Deploy exactly that image.

## Tools

| | |
|---|---|
| [Allowed](allowlist.txt) | Reading; creating, changing, pausing, and resuming monitors and maintenance windows; creating and changing notifications and tags; sending a test notification |
| [Hidden](hidden.txt) | Every delete; every change to status pages, incidents, Docker hosts, proxies, remote browsers, application programming interface (API) keys, and settings; history and database resets; the API key list |

**Allowed tools can send data to any address and probe internal hosts:** see the
[threat model](../../docs/threat-model.md#what-it-does-not-protect-against).

## Deploy

1. Run the image on a server with its Streamable HTTP (Hypertext Transfer
   Protocol) transport, `-t streamable-http`, and its bearer token,
   `MCP_AUTH_TOKEN`, set.
2. Put a reverse proxy in front of it for Transport Layer Security (TLS) and
   source-address limits.
3. Run `mcp-allowlist-proxy` on each client machine in remote mode.

The server allows each source address 100 requests in 15 minutes. Behind a
reverse proxy, every client shares that budget unless `TRUST_PROXY` is set.

## Client configuration

For the Claude desktop app, in `claude_desktop_config.json`:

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

## Upgrade

Dependabot opens a pull request for each image release.

1. Read the release notes.
2. Put every new tool in `allowlist.txt` or `hidden.txt`.
3. [Regenerate `tools.lock`](../../docs/allowlists.md#regenerate-toolslock), and
   read what each changed tool now says.
4. Merge when the checks pass.
5. Deploy the same tag and digest, and restart the client.

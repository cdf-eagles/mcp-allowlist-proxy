# Allowlists

Each directory under `servers/` holds the reviewed lists for one Model Context
Protocol (MCP) server:

| File | Holds | Read by |
|---|---|---|
| `allowlist.txt` | Tools the client can see and call | The proxy, and the check |
| `hidden.txt` | Tools reviewed and left off | The check |
| `tools.lock` | Hashes of each allowed tool's description, input schema, and other fields | The check |

The check is `scripts/check-server-tools.sh`, which continuous integration (CI)
runs against each pinned server.

## Format

`allowlist.txt` and `hidden.txt` hold one tool name per line. `#` starts a
comment, and blank lines are ignored.

Allowlist names are matched exactly, including case. The proxy does not start
when the allowlist has an invalid name, a name listed twice, or no names.

## What the check requires

- Every tool the server offers is in one of the two lists. A new tool stays
  hidden and refused until it is on the allowlist.
- Every listed tool is still offered.
- Every allowed tool matches its line in `tools.lock`, and every line has a tool.
- The server sends its tool list in one page.

## Regenerate tools.lock

Regenerate it when a server bump changes an allowed tool, or when the allowlist
changes. `-w` needs `jq` 1.7 or later, and writes only when the other checks pass.

For a server that runs as an image:

```sh
go build -o bin/mcp-allowlist-proxy ./cmd/mcp-allowlist-proxy
image=$(sed -n 's/^FROM \([^ ]*\).*/\1/p' servers/uptime-kuma/Dockerfile)
sh scripts/check-server-tools.sh -w bin/mcp-allowlist-proxy servers/uptime-kuma -- \
  docker run --rm -i --network none --cap-drop ALL --security-opt no-new-privileges \
  --pids-limit 256 --memory 512m -e UPTIME_KUMA_URL=http://127.0.0.1:9 "$image"
```

For `pysnyk-mcp`, change both paths and leave out `-e UPTIME_KUMA_URL=...`. For
`snyk-cli`, see [its page](../servers/snyk-cli/README.md#upgrade).

**The diff shows which tools changed, not what they now say.** Read the new
descriptions in the server's release notes or source before committing the file.

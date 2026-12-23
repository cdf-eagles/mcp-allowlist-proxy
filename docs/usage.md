# Usage

`mcp-allowlist-proxy` relays Model Context Protocol (MCP) messages between a
client on its standard input and output (stdio) and one server. `-allow` names
the [allowlist](allowlists.md) in both modes. `-version` prints the release, or
`dev` for a build from source.

## Stdio mode

```sh
mcp-allowlist-proxy -allow FILE -- COMMAND [ARG...]
```

- `COMMAND` gets the proxy's environment, and its standard error passes through.
- `SIGINT`, `SIGTERM`, and `SIGHUP` are forwarded to it.
- The proxy exits with the server's exit status.

## Remote mode

```sh
mcp-allowlist-proxy -allow FILE -url URL -token-file FILE
```

Each client message is sent to `URL` over Streamable HTTP, the Hypertext Transfer
Protocol (HTTP) transport of MCP, with `Authorization: Bearer <token>`.

- `URL` must be `https://` (plain `http://` only for a loopback host), with no
  user information or fragment.
- The token file must be a regular file, not a symbolic link, with no access for
  group or others (`chmod 600`).
- Redirects are never followed.
- Requests after `initialize` run concurrently.
- A failed connection, an HTTP error, a redirect, or a reply without a response
  reaches the client as a JSON-RPC (JavaScript Object Notation remote procedure
  call) error.
- The server's session ends when the client closes, or on `SIGINT`, `SIGTERM`, or
  `SIGHUP`.

## Log

The proxy logs to standard error:

- its version and the number of tools allowed, at start
- each refused call, by tool name only
- the tools allowed and hidden, and any allowlisted tool that the server does not
  offer, when that changes

It never logs tool arguments or the token.

# Threat model

The proxy limits the **client**: what a Model Context Protocol (MCP) client, and
the model driving it, can see and call. It holds whatever the client or the model
decides to do. It does not limit the **server**.

## What it does not protect against

- **The server itself.** It runs with whatever credentials it is given. If those
  grant full access to the backend, as Uptime Kuma's single administrator account
  does, a compromised or malicious server release can use all of it. The server
  image or release binary, and everything in it, is the trust boundary: pin it by
  digest or checksum, and review every bump.
- **Direct access to a remote endpoint.** The allowlist is enforced where the
  proxy runs, not at the endpoint. Anyone holding the endpoint's bearer token can
  call every tool the server offers. Treat that token like the backend
  credential.
- **Tool descriptions and input schemas.** They reach the client as the server
  sends them, and a description can carry instructions meant for the model.
  Continuous integration (CI) compares them with [`tools.lock`](allowlists.md),
  for the pinned server only. A server that answers differently at run time than
  the release CI tested is not caught.
- **Tool arguments and results.** An allowed tool can do everything that tool
  does, which can be more than its name suggests:

  | Tool | Can |
  |---|---|
  | `updateMonitor` | Rewrite a monitor completely |
  | `createNotification`, `updateNotification` | Point alerts and webhooks at any address, which can carry data out |
  | `createMonitor`, `updateMonitor` | Make the backend probe any host it can reach, internal ones included |

  Choose the allowlist with that in mind.
- **Other processes of the same user.** Anyone who can run commands as the
  proxy's user can read the token file and talk to the endpoint directly. The
  proxy guards an MCP session; it is not a sandbox.

## What it checks

- A tool that is not on the allowlist is removed from every tool list. A call to
  it is refused with an error and never forwarded.
- Every message must be a single JSON (JavaScript Object Notation) object.
  Batches from the client are refused with an error, and anything else is dropped
  and logged. In remote mode, a batch in a server's reply is split, and each
  message is checked by itself.
- Keys are matched exactly, never ignoring case. A repeated key keeps its last
  value.
- Client messages are encoded again from what was decoded, so the server receives
  exactly what the proxy checked.
- Every server message whose result carries a tool list is filtered, whatever its
  id or other keys. Ids are matched by value: `1`, `1.0`, and `1e0` are one id.

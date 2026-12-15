# MCP <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

The ***Model Context Protocol*** and the tooling that sits around it, starting with transport
bridges that connect MCP clients and servers that don't speak the same transport.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Transports](#transports)
  - [Transport bridges](#transport-bridges)
- [Supergateway](#supergateway)
  - [Supergateway install](#supergateway-install)
  - [Supergateway examples](#supergateway-examples)
- [mcp-proxy](#mcp-proxy)
  - [mcp-proxy install](#mcp-proxy-install)
  - [mcp-proxy examples](#mcp-proxy-examples)
- [Comparison](#comparison)

## Overview
***MCP (Model Context Protocol)*** is the open protocol Anthropic introduced for connecting agents to
external tools, data and prompts. An MCP ***client*** (Claude Code, Claude Desktop, Cursor, an
orchestrator, etc.) connects to one or more MCP ***servers***, each exposing a set of tools. MCP is
the de facto standard for the agent-to-tool layer; other protocols such as A2A (agent-to-agent)
and ACP (editor-to-agent) work at different layers alongside it rather than replacing it.

### Transports
MCP messages are JSON-RPC, but they can travel over different transports:
* ***stdio*** - the client spawns the server as a child process and talks over stdin/stdout. The
  simplest option and the one most servers ship with, but local-only
* ***SSE (HTTP + Server-Sent Events)*** - the original remote transport: a `GET` on `/sse` to
  subscribe and a `POST` to `/message` to send. Deprecated in the spec in favor of Streamable HTTP
  but still widely deployed
* ***Streamable HTTP*** - the current remote transport: a single endpoint (usually `/mcp`) that
  accepts `POST` requests and can stream responses back, optionally with sessions

### Transport bridges
Many servers only speak stdio and many clients only speak one transport, so a ***transport
bridge*** sits in between and translates. The two common directions are:
* ***stdio → remote*** - wrap a local stdio server and expose it over SSE or Streamable HTTP, so it
  can run on another machine, in a container, or be shared by several clients
* ***remote → stdio*** - present a remote SSE or Streamable HTTP server as a local stdio process,
  for clients that can only launch stdio servers

Both `Supergateway` and `mcp-proxy` do both directions; they differ mainly in runtime and extras.

## Supergateway
[Supergateway](https://github.com/supercorp-ai/supergateway) is a Node.js bridge from Supercorp that
runs MCP stdio servers over SSE, WebSocket or Streamable HTTP with one command, and can also
expose a remote SSE or Streamable HTTP server as local stdio.

* Directions: stdio → SSE (default), stdio → WebSocket, stdio → Streamable HTTP, SSE → stdio,
  Streamable HTTP → stdio
* Streamable HTTP output is stateless by default; `--stateful` with `--sessionTimeout <ms>` keeps
  sessions
* Default endpoints on port `8000`: `/sse` + `/message` for SSE, `/mcp` for Streamable HTTP,
  `ws://.../message` for WebSocket
* Inbound auth with `--apiKey` (or `SUPERGATEWAY_API_KEY`), plus OAuth/JWT options in newer releases
* Outbound auth to a remote server with `--oauth2Bearer` and repeatable `--header`
* Extras: `--cors`, `--healthEndpoint`, tool filtering and renaming (`--tools`, `--toolPrefix`),
  and a `--config` file in the `mcpServers` format to serve several servers at `/<name>`

**WARNING** `--host` defaults to every interface; pass `--host 127.0.0.1` unless you intend to expose
the server, and add `--apiKey` if you do.

### Supergateway install
No install needed with `npx`; Docker images and a Homebrew tap are also published:
```bash
# Run directly
npx -y supergateway --help

# Docker
docker run -it --rm -p 8000:8000 supercorp/supergateway --stdio "npx -y @modelcontextprotocol/server-filesystem /"
```

### Supergateway examples
Expose a local stdio server over SSE at `http://localhost:8000/sse`:
```bash
npx -y supergateway --stdio "npx -y @modelcontextprotocol/server-filesystem ./my-folder" \
  --host 127.0.0.1 --port 8000
```

Expose it over Streamable HTTP at `http://localhost:8000/mcp` with sessions:
```bash
npx -y supergateway --stdio "npx -y @modelcontextprotocol/server-filesystem ./my-folder" \
  --outputTransport streamableHttp --stateful --sessionTimeout 60000 --port 8000
```

Use a remote Streamable HTTP server from a stdio-only client:
```bash
npx -y supergateway --streamableHttp "https://mcp.example.com/mcp" --oauth2Bearer "$UPSTREAM_TOKEN"
```

As a client config entry (`mcpServers` format used by Claude Desktop and others):
```json
{
  "mcpServers": {
    "remote-example": {
      "command": "npx",
      "args": ["-y", "supergateway", "--sse", "https://mcp.example.com/sse"]
    }
  }
}
```

## mcp-proxy
[mcp-proxy](https://github.com/sparfenyuk/mcp-proxy) is a Python CLI that does the same job. Its
mode is picked by the positional argument:
* A ***URL*** runs ***client mode***: remote SSE or Streamable HTTP → local stdio
* A ***command*** runs ***server mode***: local stdio server → SSE and Streamable HTTP

**WARNING** Several unrelated projects share the name, e.g. `punkpeye/mcp-proxy` is a different
TypeScript tool with different flags. This section covers `sparfenyuk/mcp-proxy` on PyPI.

* Client mode defaults to SSE; pass `--transport streamablehttp` for Streamable HTTP servers
* Outbound auth with `--headers KEY VALUE`, `API_ACCESS_TOKEN`, or OAuth client credentials
  (`--client-id`, `--client-secret`, `--token-url`)
* Server mode binds `127.0.0.1` by default on a random port, so set `--port` explicitly
* Inbound auth with `--auth-bearer-token` or `MCP_PROXY_AUTH_TOKEN`; unauthenticated otherwise
* Multiple servers behind one port with repeatable `--named-server` or a `--named-server-config`
  JSON file, each served at `/servers/<name>/`, with a `/status` endpoint reporting their state
* Environment control with `-e KEY VALUE` and `--pass-environment`; `--stateless` for Streamable HTTP

### mcp-proxy install
```bash
# Install as a tool
uv tool install mcp-proxy

# Or run without installing
uvx mcp-proxy --help

# Docker (-debian-node variants include npx for Node-based servers)
docker run --rm -t ghcr.io/sparfenyuk/mcp-proxy:v0.12.0 --help
```

### mcp-proxy examples
Expose a local stdio server on port `8080` (SSE at `http://127.0.0.1:8080/sse`):
```bash
mcp-proxy --port=8080 uvx mcp-server-fetch
```

Pass flags to the wrapped server after `--`:
```bash
mcp-proxy --port=8080 -- uvx mcp-server-fetch --user-agent=MyAgent
```

Serve several named servers from one port:
```bash
mcp-proxy --port=8080 --named-server fetch 'uvx mcp-server-fetch' --named-server git 'uvx mcp-server-git'
```

Use a remote Streamable HTTP server from a stdio-only client:
```bash
mcp-proxy --transport streamablehttp https://mcp.example.com/mcp
```

As a client config entry:
```json
{
  "mcpServers": {
    "remote-example": {
      "command": "mcp-proxy",
      "args": ["--transport", "streamablehttp", "https://mcp.example.com/mcp"],
      "env": { "API_ACCESS_TOKEN": "<token>" }
    }
  }
}
```

If the client logs `ENOENT`, use the full path from `which mcp-proxy` as `command`.

## Comparison
| Feature                   | Supergateway                               | mcp-proxy                                        |
| ------------------------- | ------------------------------------------ | ------------------------------------------------ |
| Runtime                   | Node.js (`npx`)                            | Python (`uvx` / `uv tool install`)               |
| stdio → SSE               | Yes (default)                              | Yes                                              |
| stdio → Streamable HTTP   | Yes (`--outputTransport streamableHttp`)   | Yes                                              |
| stdio → WebSocket         | Yes (`--outputTransport ws`)               | No                                               |
| Remote → stdio            | SSE and Streamable HTTP                    | SSE (default) and Streamable HTTP                |
| Default bind              | All interfaces, port `8000`                | `127.0.0.1`, random port                         |
| Inbound auth              | API keys, OAuth/JWT                        | Single bearer token                              |
| Multiple servers          | `--config` file, served at `/<name>`       | `--named-server(-config)`, at `/servers/<name>/` |
| Tool filtering / renaming | Yes                                        | No                                               |
| Docker images             | `supercorp/supergateway`                   | `ghcr.io/sparfenyuk/mcp-proxy`                   |

Pick ***Supergateway*** if you're already in the Node ecosystem, need WebSocket output, or want API
keys and tool filtering at the gateway. Pick ***mcp-proxy*** if you're in a Python/`uv` setup or want
a localhost-by-default proxy that serves several named servers from one port.

**References**
* [Supergateway on GitHub](https://github.com/supercorp-ai/supergateway)
* [mcp-proxy on GitHub](https://github.com/sparfenyuk/mcp-proxy)
* [MCP transports specification](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)

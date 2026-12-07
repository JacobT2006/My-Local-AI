---
tags:
  - agents/mcp
  - reference
---

# MCP servers and OpenCode

The Model Context Protocol (MCP) is a standard for exposing tools and other context to an AI client. An MCP server is a separate process or remote service; connecting it does not make its tools safe or grant the model a security sandbox.

## Add a server to OpenCode

OpenCode configuration uses `mcp.servers`. For example, this local server gives access to a single directory:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "project-files": {
        "type": "local",
        "command": [
          "npx",
          "-y",
          "@modelcontextprotocol/server-filesystem",
          "/absolute/path/to/allowed/project"
        ]
      }
    }
  }
}
```

Replace the example path. The filesystem server and `npx` must be available on the machine. On Windows, follow the server's current Windows launch instructions if the host cannot start the `.cmd` shim directly.

For remote servers, use their documented Streamable HTTP endpoint and authentication. Do not put API keys directly in a shared config file; use environment-variable substitution supported by OpenCode.

## Limit access

- Connect only trusted servers you need. A server may read, write, or access the network based on its own configuration.
- Restrict local filesystem roots and database permissions.
- Use separate test credentials and data.
- Review the client permission policy. In OpenCode, permissions are configured as ordered `permissions` rules; do not copy old `permission`, `tools`, or `bash` examples from V1-era guides.
- A subagent can help keep a task's context focused, but it does not automatically create an OS-level security boundary.

## Check connection

Run `opencode mcp list` or use `/mcps` in the OpenCode interface. If the server is disconnected, inspect its launch command, runtime, logs, network endpoint, and credentials.

See [[Reference/Agent Tools/MCP/Subagent Example|working example]], [OpenCode MCP documentation](https://opencode.ai/docs/mcp-servers/), and [OpenCode permissions](https://opencode.ai/docs/permissions/).

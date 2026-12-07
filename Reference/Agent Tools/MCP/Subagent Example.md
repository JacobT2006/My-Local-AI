---
tags:
  - agents/mcp
  - examples
---

# Example: MCP tools available only to an OpenCode subagent

This is an optional OpenCode configuration pattern. It registers a local filesystem MCP server and uses V2 `permissions` rules to deny its tools generally, then allow them for one subagent. Confirm that your installed OpenCode version uses the current V2 schema before copying it.

Save as `opencode.json` or `opencode.jsonc` in the project:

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
          "/absolute/path/to/test-project"
        ]
      }
    }
  },
  "permissions": [
    {
      "action": "project-files_*",
      "resource": "*",
      "effect": "deny"
    }
  ],
  "agents": {
    "file-reader": {
      "description": "Reads files from the explicitly allowed project directory",
      "mode": "subagent",
      "system": "Use the project-files MCP tools only to inspect the test project. Do not edit or delete files. Return a concise summary.",
      "permissions": [
        {
          "action": "project-files_*",
          "resource": "*",
          "effect": "allow"
        }
      ]
    }
  }
}
```

The `project-files_*` action pattern is based on the configured MCP server ID; if you rename the server, update the permission pattern too. Replace the sample path with a real, narrowly scoped directory. Test the permission behavior in a disposable project before relying on it.

The example restricts this server's OpenCode tool actions; it does not restrict other access the agent may have, nor does it turn the process into a sandbox. Review the [OpenCode MCP](https://opencode.ai/docs/mcp-servers/), [agent](https://opencode.ai/docs/agents/), and [permissions](https://opencode.ai/docs/permissions/) docs for version-specific behavior.

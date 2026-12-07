---
tags:
  - agents/mcp
  - how-to/MCP
---

In this section I will provide the how to for adding the Obsidian MCP server to any LLM

The Obsidian MCP server enables controlled interaction with your Obsidian vault (a local directory containing Markdown notes).
This MCP server allows the model to read, search, and update notes within specified vault directories, providing structured access without exposing your full file system. Permissions and vault paths are defined in the MCP.json configuration file. You can also run the Obsidian MCP within a Docker container for additional isolation and security, especially when managing multiple vaults or sensitive content.


```json
{
  "mcpServers": {
    "obsidian": {
      "type": "filesystem",
      "name": "Obsidian MCP Server",
      "config": {
        "vault_path": "/Users/username/Documents/ObsidianVault",
        "allowed_extensions": [".md", ".json"],
        "permissions": {
          "read": true,
          "write": true,
          "delete": false
        }
      },
      "security": {
        "sandbox": true,
        "allow_symlinks": false
      }
    }
  }
}
```


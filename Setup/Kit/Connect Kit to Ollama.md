---
tags:
  - setup/ollama
  - setup/kit
---

# Connect Mark3labs Kit to Ollama

This guide is for the **Mark3labs Kit coding agent**, not Cased Kit. If you have not installed it, see [[Setup/Kit/Install Kit]].

## 1. Start Ollama and download a model

Make sure the Ollama app/service is running, then download a model that supports tool calling:

```sh
ollama pull qwen3:8b
ollama list
```

Model capabilities vary by model and version. Check the [Ollama model library](https://ollama.com/library) and test tool calls before relying on them.

## 2. Configure Kit

Create `~/.kit.yml` (or a project-local `.kit.yml`) with:

```yaml
model: ollama/qwen3:8b
```

Alternatively, choose the model for one run:

```sh
kit --model ollama/qwen3:8b
```

If your Kit version does not automatically connect to Ollama, set the OpenAI-compatible provider endpoint:

```sh
kit --model ollama/qwen3:8b --provider-url http://localhost:11434/v1
```

Ollama's OpenAI-compatible local API does not require a real API key. Some clients still require a non-empty placeholder; follow the client-specific documentation.

## 3. Add an MCP server only if you need one

Kit already has built-in shell and file tools. To add an MCP server, place it in the same Kit config file. This illustrative local filesystem server is deliberately limited to one directory:

```yaml
mcpServers:
  project-files:
    type: local
    command:
      - npx
      - -y
      - "@modelcontextprotocol/server-filesystem"
      - /absolute/path/to/allowed/project
```

Replace the example path with a real directory. The server package/runtime must be installed or available (for example, `npx` requires Node.js). Grant access only to folders the agent needs. Confirm the exact server options and supported transport in the [Kit documentation](https://github.com/mark3labs/kit).

## 4. Verify

Start Kit and ask a harmless question first:

```sh
kit
```

Then test one tool call using a non-sensitive test directory. If Kit cannot reach the model, check that Ollama is running and try the explicit `--provider-url` command above. If tool calls fail, test the model's tool-calling support and consult Kit's current provider/config docs.

## Keep in mind

- Local inference does not mean all agent actions are safe. Kit's built-in shell and file tools can act with your account's permissions.
- MCP servers are separate programs and may have their own access, network, and credential requirements.
- A larger context window can use substantially more memory; do not copy a hardware-specific value without measuring your system.

References: [Mark3labs Kit](https://github.com/mark3labs/kit), [Ollama OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility).

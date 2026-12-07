---
tags:
  - setup/opencode
  - setup/ollama
---

# Use OpenCode with Ollama

OpenCode is a coding agent that can inspect and edit a project and run commands. Ollama provides local models. They are separate applications; **local inference does not sandbox OpenCode's tools**.

## 1. Install both tools

Install Ollama from [ollama.com/download](https://ollama.com/download). Install OpenCode using its [official installation guide](https://opencode.ai/docs/). On Windows, the Ollama integration currently documents:

```powershell
npm install -g opencode-ai
```

Node.js is required for the npm install. Follow OpenCode's current documentation if the installation method has changed.

## 2. Download a model

Choose a model from the [Ollama library](https://ollama.com/library), check its context and hardware requirements, then pull it. Example:

```sh
ollama pull qwen3:8b
```

OpenCode's coding-agent workload benefits from a large context. Ollama's current guidance recommends at least 64K for coding agents, but that may exceed the memory available on consumer hardware. Start with a model/context combination your device can run, then check performance with `ollama ps`; CPU offload can make generation slower. Do not treat 8 GB VRAM or a particular context size as a guarantee.

## 3. Launch with Ollama

The simplest supported setup is:

```sh
ollama launch opencode
```

Follow the prompts to choose an installed model. To inspect the configuration Ollama would use without starting an interactive session, run:

```sh
ollama launch opencode --config
```

If configuring manually, use Ollama's [OpenCode integration instructions](https://docs.ollama.com/integrations/opencode) alongside OpenCode's [provider documentation](https://opencode.ai/docs/providers/). Their schemas may differ by version; validate the configuration against the schema shipped with your installed OpenCode rather than assuming an older `provider`, `agent`, or `tools` example still applies.

## 4. Add MCP only when needed

OpenCode can connect to MCP servers. Add only servers you trust and need; their tools and outputs consume context and can have real access to your machine or network. See [[Reference/Agent Tools/MCP/OpenCode MCP|MCP setup and permissions]].

## Verify the setup

1. Start OpenCode from a test project directory.
2. Ask it to explain the project without making changes.
3. Confirm Ollama is serving the selected model with `ollama ps`.
4. Review any proposed shell command or file edit before allowing it.

Official references: [Ollama's OpenCode integration](https://docs.ollama.com/integrations/opencode), [OpenCode install](https://opencode.ai/docs/), [OpenCode configuration](https://opencode.ai/docs/config/), [Ollama context length](https://docs.ollama.com/context-length).

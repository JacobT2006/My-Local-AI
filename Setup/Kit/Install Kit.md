---
tags:
  - setup/kit
---

# Choose and install Kit

“Kit” refers to two unrelated projects in these notes. Pick the one you mean before running an install command.

## Option A: Mark3labs Kit — coding agent

This is the Go-based command-line coding agent used in [[Setup/Kit/Connect Kit to Ollama|the Ollama connection guide]]. It can chat with a model, use built-in tools, and connect to MCP servers.

Install on macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/mark3labs/kit/master/install.sh | bash
```

Or install using Go:

```sh
go install github.com/mark3labs/kit/cmd/kit@latest
```

The project also publishes an npm package and release binaries. Use the current instructions in the [Mark3labs Kit repository](https://github.com/mark3labs/kit) for Windows and other installation choices. After installation, check:

```sh
kit --help
```

Kit's built-in shell and file tools can make changes on your behalf. A project working directory is not a security sandbox. Review tool actions and use a restricted account or isolated environment for untrusted repositories.

## Option B: Cased Kit — code intelligence toolkit

[Cased Kit](https://github.com/cased/kit) is a separate Python toolkit for code search, symbol extraction, repository mapping, and a development MCP server. It is not the Mark3labs coding agent, and its `kit` command/configuration is not interchangeable.

Install the base CLI with `uv`:

```sh
uv tool install cased-kit
```

For the optional `kit-dev-mcp` server and additional features, follow the current [Cased Kit installation guide](https://github.com/cased/kit#quick-installation). Confirm the command is on `PATH`:

```sh
kit --help
```

The two projects may install a command named `kit`; do not install both into the same environment unless you know how your shell resolves that name.

## Continue

- To configure the Mark3labs agent with Ollama, see [[Setup/Kit/Connect Kit to Ollama]].
- For Cased Kit, start with the [Cased Kit README](https://github.com/cased/kit) and its linked docs.

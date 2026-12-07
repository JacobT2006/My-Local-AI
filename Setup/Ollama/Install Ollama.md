---
tags:
  - setup/ollama
---

# Install Ollama

Ollama runs language models locally and exposes a local API, normally at `http://localhost:11434`. The application and model files are separate: model downloads can require several gigabytes or more, depending on the model.

## 1. Install the application

Download Ollama for your operating system from [ollama.com/download](https://ollama.com/download) and follow its installer. On macOS and Windows, open the app after installation. On Linux, start the server with `ollama serve` only if the installer has not already started it.

## 2. Check the command and server

Open a terminal (PowerShell on Windows) and run:

```sh
ollama --version
ollama list
```

If the CLI cannot connect, check that the Ollama app or service is running. Do not start a second `ollama serve` process if the app already owns the local server.

## 3. Download and try a model

Choose a model from the [Ollama library](https://ollama.com/library). Check its size, hardware requirements, and whether it supports the features you need. For an agent, verify tool/function-calling support rather than assuming every model can use tools reliably.

For example:

```sh
ollama pull qwen3:8b
ollama run qwen3:8b
```

Enter a prompt in the interactive session, then type `/bye` to exit. The model tag is an example; confirm it is available in the library before using it.

## Troubleshooting

- `ollama --version` works but requests fail: the CLI may be installed while the server is stopped. Start the app/service and try again.
- The model is slow or will not load: try a smaller model or lower context length. Ollama can use system RAM when GPU memory is insufficient, which may be slower.
- To inspect loaded models and their CPU/GPU split, run `ollama ps`.

## Continue

- [[Setup/Kit/Install Kit|Install a Kit tool]]
- [[Setup/Kit/Connect Kit to Ollama|Connect Mark3labs Kit to Ollama]]
- [[Setup/Ollama/Modelfile|Customize a model with a Modelfile]]
- [[Setup/OpenCode/OpenCode with Ollama|Use Ollama with OpenCode]]

Official references: [Ollama Quickstart](https://docs.ollama.com/quickstart), [Context length](https://docs.ollama.com/context-length), [GPU support](https://docs.ollama.com/gpu).

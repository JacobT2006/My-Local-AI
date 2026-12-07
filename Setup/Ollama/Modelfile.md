---
tags:
  - ollama/modelfile
---

# Customize an Ollama model with a Modelfile

An Ollama `Modelfile` describes how to build a model variant. It does not retrain the base model. The `FROM` instruction is required; `PARAMETER` and `SYSTEM` are optional.

## Example: set context and temperature

Create a plain text file named `Modelfile` in an empty working folder:

```text
FROM qwen3:8b
PARAMETER num_ctx 8192
PARAMETER temperature 0.2
```

Choose a base model that is already available in the [Ollama library](https://ollama.com/library) or on your machine. The context value is an example, not a recommended universal setting: a larger context increases memory use and may reduce speed.

Build and test the variant:

```sh
ollama pull qwen3:8b
ollama create qwen3-local -f ./Modelfile
ollama run qwen3-local
```

Kit or OpenCode can then select `qwen3-local` as the model, using the provider/model syntax required by that client.

## Common instructions

- `FROM`: base model name/tag or a local supported model directory/GGUF file.
- `PARAMETER`: runtime settings such as `num_ctx`, `temperature`, `top_p`, and `repeat_penalty`.
- `SYSTEM`: a default system message.
- `MESSAGE`: example conversation messages.
- `TEMPLATE`: the prompt template; changing it incorrectly can break model behavior.

Do not add a custom `TEMPLATE` unless you understand the base model's expected chat format. Prefer the base model's existing template.

Inspect the source model's generated configuration with:

```sh
ollama show --modelfile qwen3:8b
```

See the official [Modelfile reference](https://docs.ollama.com/modelfile) for supported instructions and parameters.

---
tags:
  - how-to/ollama
  - reference/hardware
---

# Understand context length and token use

A token is a piece of text processed by a language model; it may be a word, part of a word, punctuation, or other data. A model's **context window** is the maximum input-and-conversation content it can consider for a request. It is not the same as the number of tokens the model can generate in its answer.

The prompt, conversation history, tool descriptions/results, system instructions, and generated response can all consume context. If the limit is reached, the client may truncate or summarize older content, or the request may fail.

## Context also uses memory

When a model runs locally, memory is used by model weights, the KV cache, runtime buffers, and other processes. KV-cache use grows with context length; the exact amount depends on model architecture, cache precision, and inference engine. A larger context is therefore not “free,” and a model can use system RAM if it does not fit entirely in VRAM.

For illustration, the approximate KV-cache bytes per token for a standard transformer are:

```text
2 × layers × KV heads × head dimension × bytes per cache value
```

This is only an estimate. Architectures such as sliding-window attention, grouped-query attention, and quantized caches change the result. Use `ollama ps` to inspect the actual loaded model, context, and processor split.

## Practical tuning

1. Start with the model's default context.
2. Increase it only when the task needs more prompt capacity and your device has memory headroom.
3. If the model becomes slow or fails to load, try a smaller model or lower context.
4. Limit simultaneous requests on memory-constrained machines.
5. Check current Ollama guidance before tuning environment variables; supported settings and defaults can change.

OpenCode's Ollama integration currently recommends a 64K-or-larger context for coding-agent workloads. That may be impractical on a modest GPU; choose a workable local setup rather than assuming a specific VRAM amount can meet that recommendation.

References: [Ollama context length](https://docs.ollama.com/context-length), [Ollama FAQ](https://docs.ollama.com/faq). See [[Reference/AI Concepts/Quantization|quantization]] and [[Reference/AI Concepts/Model Parameters|parameters]].

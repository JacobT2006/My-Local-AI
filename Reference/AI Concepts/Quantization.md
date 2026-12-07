---
tags:
  - ai/concepts
---

# What is quantization in AI?

**Quantization** represents model values using a lower-precision format than the original. For example, a model may store weights in 8-bit or 4-bit representations rather than 16-bit floating point.

Quantization can reduce model-file size and memory use, making some models easier to run on consumer hardware. It does not reduce the number of parameters. Actual speed and quality depend on the quantization method, model architecture, hardware, and inference software.

## Trade-offs

- **Higher precision:** generally larger and may preserve more of the original model's behavior.
- **Lower precision:** generally smaller, but can reduce quality; some hardware may also run a particular format more slowly.
- **Quantized KV cache:** a separate option from weight quantization that may reduce memory used by conversation context, if the inference engine supports it.

Tags such as `Q4_K_M` or `Q8_0` name particular formats, not a universal quality score. Model file size is not the only memory requirement: runtime buffers and context/KV cache also need memory.

See [[Reference/AI Concepts/Model Parameters|parameters]], [[Reference/AI Concepts/Model Weights|weights]], and [[Guides/Understand Tokens|context and token use]].

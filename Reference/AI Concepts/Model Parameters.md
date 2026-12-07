---
aliases:
  - AI parameters
tags:
  - ai/concepts
---

# What are parameters in AI?

In a trained neural network, **parameters** are the numerical values the model learned from data. They include weights and, in many architectures, biases and other learned values. A model described as “8B” has roughly eight billion parameters.

Parameters are different from **hyperparameters**, which are choices made for training, such as learning rate or batch size. At inference time, people also call adjustable generation settings—such as temperature or top-p—“parameters,” although those settings are not learned neural-network weights.

## Why parameter count matters

Parameter count is one clue about a model's size, not a direct measure of quality or capability. Training data, architecture, training methods, context, quantization, and task fit also matter.

More parameters usually require more memory and compute. A quantized model stores its parameters using fewer bits, which can reduce its memory footprint without changing the parameter count. See [[Reference/AI Concepts/Quantization|quantization]] and [[Reference/AI Concepts/Model Weights|model weights]].

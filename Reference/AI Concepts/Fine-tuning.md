---
tags:
  - ai/concepts
---

# What is fine-tuning?

**Fine-tuning** continues training a pretrained model on a selected dataset so its behavior adapts to a task, domain, or response style. Methods range from updating many model weights to parameter-efficient techniques such as LoRA.

## Example

A support team could fine-tune a model on reviewed examples of messages paired with labels such as category and urgency. The model may learn task patterns from those examples, but it does not become a deterministic rules engine and it is not guaranteed to return valid JSON.

For structured output, use schema validation and, when supported, constrained output or tool/function calling. Keep a test set that was not used for training and measure accuracy, failure cases, and regressions before deployment.

## When it may help

- The task repeats often and has a stable, representative set of examples.
- Prompting alone is not producing the desired behavior consistently.
- The team can evaluate the change and maintain the training data.

Fine-tuning is not the best way to give a model frequently changing facts; retrieval (see [[Reference/AI Concepts/RAG|RAG]]) is often more suitable. A trained model also does not necessarily use fewer tokens per request: prompt length depends on the system design.

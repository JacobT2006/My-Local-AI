---
aliases:
  - Abliterated AI
tags:
  - ai/concepts
  - ai/safety
---

# What does “abliterated AI” mean?

“Abliterated” is an informal name for an open-weight model modified to reduce some refusal behavior. The related technical term **abliteration** describes a family of techniques that attempt to identify and alter internal representations associated with refusals.

The term is not a standardized guarantee about how a model was changed. Methods and results differ. It is inaccurate to assume that refusal behavior corresponds to one universal switch or that removing one representation leaves every other capability unchanged.

## Compare related terms

| Term | What it describes |
|---|---|
| Abliterated | A model's weights have been modified with a refusal-reduction technique. |
| Fine-tuned | A model has been further trained on a dataset; the goal may be unrelated to refusals. |
| Jailbroken | A prompt or interaction attempts to bypass a model's normal behavior without changing its weights. |

These categories can overlap; for example, a modified model may also be fine-tuned.

## Risks

Reduced refusal behavior can make a model more likely to produce unsafe or otherwise inappropriate answers. Downloaded model files are also third-party software artifacts: verify the source, license, checksums when provided, and avoid giving an untrusted model or agent access to sensitive files, credentials, or unrestricted tools.

This note is descriptive, not an endorsement. See [[Reference/AI Concepts/Model Parameters|model parameters]] and [[Reference/AI Concepts/Fine-tuning|fine-tuning]].

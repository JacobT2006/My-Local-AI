---
aliases:
  - Retrieval-augmented generation
tags:
  - ai/concepts
---

# What is RAG in AI?

**Retrieval-augmented generation (RAG)** supplies relevant information from an external source to a language model when it answers a question. The source might be documents, a knowledge base, or a database.

## Basic flow

1. **Prepare the source:** extract text, split it into chunks, and index the chunks. A system may use keyword search, vector search, or both.
2. **Retrieve:** search for content relevant to the question.
3. **Generate:** give the retrieved passages and question to the model, optionally asking it to cite the supplied sources.

## What RAG helps with—and what it does not

RAG can make private or frequently updated information available without retraining the model. It can also make source checking easier when retrieval results are preserved.

RAG does **not** guarantee correct answers. Retrieval may miss relevant passages, sources may be stale or wrong, and the model may misinterpret the text. Citations are only useful if they point to the material actually used and are checked.

See [[Reference/AI Concepts/Fine-tuning|fine-tuning]] for a different way of adapting model behavior.

---
tags:
  - how-to/workflows
---

# How to design an agent workflow

A reliable workflow is explicit about its inputs, steps, checks, and stopping conditions. Keep a person in the loop for consequential actions.

## Example: turn course handouts into a study tracker

This workflow organizes assignments; it does not complete or verify academic work for you.

1. **Prepare:** Keep original PDFs unchanged. Work on copies in a clearly named input folder.
2. **Extract:** Use a PDF text extractor or an AI to draft assignment titles, due dates, and source filenames.
3. **Review:** Compare each extracted item against the source document. Mark uncertain dates rather than guessing.
4. **Validate:** Use a script to check required fields, date formats, and duplicate records. A successful schema check confirms structure, not factual accuracy.
5. **Export:** Save a CSV or JSON tracker in an output folder and keep links back to source files.
6. **Stop:** Review the output before sharing, submitting, or changing the originals.

## A good workflow definition includes

- Required inputs and their trusted source.
- Ordered steps and the tools permitted at each step.
- Checks that can be objectively verified.
- A clear response when information is missing or ambiguous.
- A stopping point and a human confirmation step for external or irreversible actions.

Avoid claims such as “100% accuracy” based on a successful script run. Validate real outputs against their sources.

For repeatable agent instructions, see [[Guides/Workflows/Build a Playbook|build a playbook]] and [[Reference/AI Concepts/AI Agents|AI agents]].

---
aliases:
  - AI playbook
tags:
  - ai/concepts
---

# What is an AI playbook?

An **AI playbook** is a reusable set of instructions and procedures for completing a task consistently with an AI system. It may describe the task, inputs, steps, tools, checks, boundaries, and expected output.

## Common pieces

1. **Goal and role:** what the system is being asked to do.
2. **Procedure:** the steps or decision points for the task.
3. **Tools and data:** which sources or tools may be used.
4. **Boundaries:** actions to avoid, limits, and when to ask a person.
5. **Output and checks:** the required format and how to verify the result.

The implementation depends on the client: instructions may live in a `SKILL.md`, an agent profile, a prompt template, a workflow engine, or human-facing documentation. A playbook is not automatically enforced security policy; configure tool permissions separately.

See [[Guides/Workflows/Build a Playbook|how to build a playbook]] and [[Reference/AI Concepts/AI Agents|AI agents]].

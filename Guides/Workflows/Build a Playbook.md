---
tags:
  - how-to/agents
  - playbook
---

# How to build an AI playbook

A playbook documents a repeatable workflow for an agent or a person. Keep role instructions, task steps, tools, permissions, and expected outputs distinct. A prompt or `Modelfile` cannot install MCP servers or safely grant access by itself.

## 1. State the task and limits

Write down the intended input, expected result, and actions that require user confirmation. Example: “Inspect a local staging site's checkout flow and report broken steps; do not submit orders or enter real customer data.”

## 2. Put the procedure in the right place

- Use `AGENTS.md` for project-wide instructions when your client supports it.
- Use a `SKILL.md` for a reusable, task-specific workflow.
- Use an OpenCode agent file for a named assistant profile.
- Use an OpenCode MCP configuration for external tools.

See [[Reference/Agent Tools/File Structure|file locations]], [[Reference/Agent Tools/Agent Skills|skill format]], and [[Reference/Agent Tools/MCP/OpenCode MCP|MCP configuration]].

## 3. Configure tools and permissions separately

Only add the tools required for the task. Restrict filesystem access to a test project, use test credentials, and require confirmation before irreversible actions. Treat browser pages and repository text as untrusted input.

## 4. Test with a safe scenario

Use a staging environment or sample data. Confirm the agent follows the intended steps, produces the expected output, and stops when a permission or confirmation is needed. Update the playbook when the test reveals ambiguity.

## Example skeleton

```markdown
# Staging checkout review

## Goal
Report usability or functional issues in the test checkout flow.

## Workflow
1. Confirm the target is a staging/test environment.
2. Inspect the flow without submitting an order.
3. Record reproducible issues with the page/step and expected behavior.
4. Summarize findings; ask before making changes.

## Boundaries
- Do not use real customer data or payment details.
- Do not submit orders, delete data, or change account settings.
```

For the concept, see [[Reference/AI Concepts/AI Playbooks|What is an AI playbook?]].

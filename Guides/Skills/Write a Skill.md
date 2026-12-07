---
tags:
  - how-to/agents
  - how-to/skills
---

# How to write an agent skill

A useful skill gives an agent a repeatable procedure for a narrow task. Keep instructions specific, concise, and testable. Skills do not grant tool access or guarantee that an agent will follow every instruction.

## 1. Pick one task

State what the skill does and when it should be used. Avoid making a single skill responsible for unrelated tasks.

## 2. Create the required file

Create `<skill-id>/SKILL.md`. Use a lowercase kebab-case folder and matching `name`:

```markdown
---
name: safe-review
description: Reviews a proposed code change for concrete bugs and missing edge cases. Use when asked to review a diff.
---

# Workflow
1. Read the diff and relevant surrounding code.
2. Verify each suspected issue against the code.
3. Report findings with severity, file, and line number.

# Boundaries
- Do not modify files.
- Do not report style preferences as bugs.
- If there are no concrete findings, say so.
```

## 3. Add supporting files only as needed

Place longer checklists in `references/`, deterministic helpers in `scripts/`, and templates in `assets/`. Describe when and how the agent should use each file. Do not put credentials in the skill.

## 4. Validate and try it

Check the metadata and directory layout against the [Agent Skills specification](https://agentskills.io/specification). Then install it in a client-supported location, start a fresh session if required, and ask the client to load the skill for a small test task.

For setup and location differences, see [[Reference/Agent Tools/Agent Skills|Agent Skills format]] and [[Guides/Skills/Install a Skill|install a skill]].

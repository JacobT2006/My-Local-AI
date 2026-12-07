---
tags:
  - agents
  - skills
  - reference
---

# Agent Skills format

An Agent Skill is a directory containing a `SKILL.md` file. The file begins with YAML frontmatter and then contains the instructions. Skills can also include supporting scripts, references, or assets.

```text
safe-review/
├── SKILL.md
├── references/
│   └── review-checklist.md
└── scripts/
    └── collect-diff.sh
```

## Required metadata

The portable [Agent Skills specification](https://agentskills.io/specification) requires `name` and `description`.

```markdown
---
name: safe-review
description: Reviews a code change for concrete bugs and missing edge cases. Use when asked to review a diff.
---

# Review workflow
1. Read the change and the directly related code.
2. Report only specific, actionable findings with file and line references.
3. Do not edit files or run commands unless the user asks.
```

For broad portability, use a lowercase kebab-case name that matches the directory name. The spec permits optional metadata such as `license`, `compatibility`, `metadata`, and experimental `allowed-tools`; support for optional fields varies by client.

## Important distinctions

- A skill describes *how to do a task*; it does not itself grant tools or enforce permissions.
- A skill is not a model fine-tune or an Ollama `Modelfile`.
- An application must support skill discovery and loading. OpenCode supports skills in `.opencode/skills/`, `.agents/skills/`, and other documented locations.
- A folder named `skills` is not enough: use the directory layout expected by the specific client.

See [[Guides/Skills/Write a Skill|write a skill]], [[Guides/Skills/Install a Skill|install a skill]], and [[Guides/Skills/Project Skills|use a project skill]].

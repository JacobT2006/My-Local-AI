---
tags:
  - how-to/agents
  - how-to/skills
---

# How to use a project-scoped skill

A project skill travels with one repository and can be version-controlled with its documentation. The client must support the skill directory you choose.

## Portable layout

From the project root, create:

```text
.agents/
└── skills/
    └── safe-review/
        └── SKILL.md
```

Put valid Agent Skills frontmatter and the task instructions in `SKILL.md`. See [[Guides/Skills/Write a Skill|how to write the skill]].

## OpenCode

OpenCode supports the portable `.agents/skills/` path and its native `.opencode/skills/` path. It discovers project skills from the current directory and ancestor directories. The OpenCode-native form is:

```text
.opencode/
└── skills/
    └── safe-review/
        └── SKILL.md
```

See the current [OpenCode skills documentation](https://opencode.ai/docs/skills/) for discovery, collisions, and loading behavior.

## Verify discovery

Restart or refresh the client if needed, then ask it to list or load the skill by ID. If it does not appear, check that:

1. The repository root is the client's working directory.
2. The folder and file names match the expected layout exactly.
3. The frontmatter parses and contains a useful `description`.
4. No other skill with the same ID is overriding it.

Project instructions such as `AGENTS.md` are separate from skills; see [[Reference/Agent Tools/File Structure|agent file locations]].

---
tags:
  - agents
  - reference
---

# Agent, instruction, and skill files

These file types have different jobs. A folder name alone does not make a file load: the agent application must support and discover that location.

| File | Purpose | Example location |
|---|---|---|
| Project instructions | Rules that apply to work in a project | `AGENTS.md` at the project root (supported by Kit and other compatible clients) |
| Skill | Reusable procedure for a particular task | `.agents/skills/<skill-id>/SKILL.md` |
| OpenCode agent | A named assistant profile, optionally a subagent | `.opencode/agents/<agent-id>.md` |
| OpenCode command | A reusable prompt invoked as a slash command | `.opencode/commands/<command>.md` |

## Example project layout

```text
my-project/
├── AGENTS.md
├── .agents/
│   └── skills/
│       └── safe-review/
│           └── SKILL.md
└── .opencode/
    ├── agents/
    │   └── reviewer.md
    └── commands/
        └── review.md
```

OpenCode also discovers skills in `.opencode/skills/`, `.claude/skills/`, and global skill directories. Its search rules are documented in the [OpenCode skills guide](https://opencode.ai/docs/skills/). Other clients have their own conventions.

## Keep names and scope clear

- Give each skill its own folder and required `SKILL.md`.
- Put project-specific instructions in the project, not in a global user directory.
- Keep secrets out of instruction files. Use environment variables or the application's credential store.
- Use a read-only profile for review tasks where possible, but treat tool permissions as a separate security control.

See [[Reference/Agent Tools/Agent Skills|Agent Skills format]] and [[Guides/Skills/Project Skills|project-scoped skills]].

---
tags:
  - how-to/agents
  - how-to/skills
---

# How to install an agent skill

Skill directories are discovered by compatible agent clients. There is no single global folder that every agent uses.

## OpenCode

For a project-only skill, use `.opencode/skills/<skill-id>/SKILL.md` or the supported compatibility path `.agents/skills/<skill-id>/SKILL.md`. For a user-wide skill, use:

```text
~/.config/opencode/skills/<skill-id>/SKILL.md
```

On Windows, the user-wide path is usually:

```text
%USERPROFILE%\.config\opencode\skills\<skill-id>\SKILL.md
```

Create the directories in File Explorer or PowerShell, then add a valid `SKILL.md`. OpenCode also reads other documented compatibility paths; see its [skills guide](https://opencode.ai/docs/skills/).

## Other clients

Check the documentation for the client you actually use. A path such as `.agents/skills/` is supported by several clients, but discovery and optional metadata are not identical everywhere.

## Check that it loaded

Open the project in the client, start or refresh a session, and ask the agent to use the skill for a small, safe task. If it cannot find the skill, verify the path, frontmatter, and skill ID.

Related: [[Reference/Agent Tools/Agent Skills|skill format]], [[Guides/Skills/Write a Skill|writing a skill]], [[Guides/Skills/Project Skills|project skills]].

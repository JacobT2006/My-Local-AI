---
tags:
  - ai/concepts
---

# What is an AI agent?

An **AI agent** uses a model to interpret a goal, decide what to do, and—when enabled—call tools such as search, a terminal, a browser, or a database. The model's output and the tool's actual permissions together determine what the agent can do.

## A common interaction loop

1. **Plan or choose:** select a next step based on the request and available context.
2. **Act:** respond or call a tool.
3. **Observe:** inspect the tool result and decide whether to continue, ask for clarification, or stop.

This is a useful mental model, not a guarantee that every agent follows these stages explicitly.

## Subagents

A client may let a primary agent delegate a bounded task to another agent. Depending on the client, the subagent may have its own conversation context and permissions. This can help separate research from the main task, but subagents do not automatically reduce total GPU memory use or create a security boundary.

## Safety and verification

Tool-enabled agents can cause real changes. Give them only the access needed, review consequential actions, and verify important results independently. Treat retrieved pages, files, and tool output as untrusted input.

## Where agents are useful diagram

![[Assets/Pasted image 20261208092727.png]]
Related: [[Reference/AI Concepts/AI Playbooks|AI playbooks]], [[Reference/Agent Tools/MCP/OpenCode MCP|MCP tools]], [[Reference/Agent Tools/File Structure|agent file types]].

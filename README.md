---
aliases:
  - Home
tags:
  - index
---

# Local AI and agent notes

This vault was created with Obsidian and is a practical notebook about local models, coding agents, MCP, skills, and reusable workflows. Start here, then follow the path that matches what you want to do. The keep in mind the main OS I set this up for was windows. **Note: I have no idea what RAM/VRAM you have so please do your own research given your hardware**

**Browse:** [[Setup/Setup|Setup]] · [[Guides/Guides|Guides]] · [[Reference/Reference|Reference]] · [[MyKB]]

## Get a local coding setup running

1. [[Setup/Ollama/Install Ollama|Install Ollama]] — download the app and confirm the local model server works.
2. [[Setup/Kit/Install Kit|Choose and install Kit]] — this vault mentions two different tools called Kit; read this before installing one.
3. [[Setup/Kit/Connect Kit to Ollama|Connect Mark3labs Kit to Ollama]] — configure the Go-based coding agent to use a local model.
4. [[Setup/Ollama/Modelfile|Customize an Ollama model]] — optional settings such as context length and temperature.
5. [[Setup/OpenCode/OpenCode with Ollama|Use Ollama with OpenCode]] — a separate coding-agent option.

The Ollama, Kit, and OpenCode guides are separate choices; you do not need to install every tool. I experimented with many different tools from openWebUI to Hermes and these seemed to have the least overhead and be simple enough to setup especially with AMD GPU.

## Browse the reference notes

- [[Reference/AI Concepts/AI Agents|AI agents]]
- [[Reference/AI Concepts/AI Playbooks|AI playbooks]]
- [[Reference/AI Concepts/RAG|Retrieval-augmented generation (RAG)]]
- [[Reference/AI Concepts/Fine-tuning|Fine-tuning]]
- [[Reference/AI Concepts/Quantization|Quantization]]
- [[Reference/AI Concepts/Model Parameters|Model parameters]]
- [[Reference/AI Concepts/Model Weights|Model weights]]
- [[Reference/AI Concepts/Explore vs. Exploit|Explore vs. exploit]]
- [[Reference/AI Concepts/Abliterated Models|Abliterated models]]

## How-to guides

- [[Setup/Windows/Ollama Model Storage|Find or move Ollama model files on Windows]]
- [[Guides/Skills/Install a Skill|Set up an agent skill]]
- [[Guides/Skills/Write a Skill|Write a useful skill]]
- [[Guides/Skills/Project Skills|Use project-scoped skills]]
- [[Guides/Workflows/Build a Playbook|Build a playbook]]
- [[Guides/Workflows/Design a Workflow|Design a repeatable workflow]]
- [[Guides/Understand Tokens|Understand context and token use]]

## Agents and MCP

- [[Reference/Agent Tools/File Structure|Agent, instruction, and skill file locations]]
- [[Reference/Agent Tools/Agent Skills|Agent Skills format and discovery]]
- [[Reference/Agent Tools/MCP/OpenCode MCP|MCP servers and OpenCode configuration]]
- [[Reference/Agent Tools/MCP/Subagent Example|MCP configuration example]]
- [[Reference/Agent Tools/MCP/Servers Examples/How to use MCP with Obsidian|Using MCP with Obsidian]]

## Browse Knowledge

[[MyKB/ClassNotes/Database_Management_Index|Class Notes for Database Management Systems]]

[[MyKB/ClassNotes/Data_Structures_Index|Data Structures and Algorithms lecture notes]]

## Reliability notes

- Product behavior and configuration change. Follow the linked official documentation when it differs from a saved example.
- Hardware figures are estimates, not guarantees. Model size, quantization, context length, GPU, and other running applications all affect performance. (My hardware is listed for reference below)
- A local model does not make an agent's tools harmless. Review commands, restrict file access, and avoid giving an agent credentials or access it doesn't need.
- Commands and configuration in these notes are examples. Replace sample paths, model IDs, and server names with values that exist on your machine.

## Official documentation

- [Ollama documentation](https://docs.ollama.com/)
- [OpenCode documentation](https://opencode.ai/docs/)
- [Mark3labs Kit](https://github.com/mark3labs/kit)
- [Cased Kit](https://github.com/cased/kit)
- [Agent Skills specification](https://agentskills.io/specification)

### My Hardware I used
- AMD Ryzen 7 9700x
- 32gb ddr5 cl36 at 6000MT/s
- XFX Mercury AMD Radeon 9060 XT 16gb
- Variety of SSD's
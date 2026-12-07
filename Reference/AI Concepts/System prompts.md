---
tags:
  - ai/concepts
---
# What is system prompt in AI?
An **AI system prompt** is a set of behind-the-scenes instructions given to a model before a conversation starts to define its role, tone, boundaries, and rules. Unlike a user prompt—which asks for a specific task or answer—the system prompt shapes how the model behaves across every turn in the chat. [[1](https://ai.yale.edu/yales-ai-tools-and-resources/clarity-platform/system-prompts), [2](https://medium.com/@adityaa9971/system-prompts-explained-what-they-are-how-they-work-and-how-to-write-them-properly-d91e3f611046), [3](https://www.youtube.com/watch?v=3qhDWW2QQfU&t=17), [4](https://www.youtube.com/shorts/m9-iC1InyhE)]

## Key Building Blocks

- **Role & Persona:** Sets who the model is and its area of expertise (e.g., Socratic tutor, coding assistant, support agent).

- **Tone & Style:** Controls formality, conciseness, and formatting (e.g., bullet points, plain language, or structured templates).

- **Rules & Guardrails:** States what the model should or shouldn't do, such as avoiding speculation, staying on topic, or escalating edge cases to humans.

- **Context & Tools:** Supplies background info, retrieved knowledge, or instructions on when to use external tools. [[1](https://www.reddit.com/r/PromptEngineering/comments/1f7mltz/ai_system_prompts_compared/), [2](https://www.youtube.com/watch?v=N03BO_jZZAw), [3](https://trustible.ai/ai-mitigations/system-prompt-guidance/), [4](https://ai.yale.edu/yales-ai-tools-and-resources/clarity-platform/system-prompts), [5](https://medium.com/@adityaa9971/system-prompts-explained-what-they-are-how-they-work-and-how-to-write-them-properly-d91e3f611046), [6](https://www.youtube.com/watch?v=3qhDWW2QQfU&t=17), [7](https://www.youtube.com/shorts/m9-iC1InyhE)]

## Tips for Writing & Using Them

- **Be explicit:** Clear constraints reduce ambiguity and inconsistent outputs.

- **Iterate and test:** Small tweaks to wording or structure can noticeably change behavior, especially in agents and coding tools.

- **Don't rely on prompts for hard security:** System prompts can sometimes be bypassed via prompt injection, so enforce real access controls and permissions in application code. [[1](https://www.youtube.com/shorts/ReRk3pHy3t4), [2](https://medium.com/@adityaa9971/system-prompts-explained-what-they-are-how-they-work-and-how-to-write-them-properly-d91e3f611046), [3](https://ai.yale.edu/yales-ai-tools-and-resources/clarity-platform/system-prompts), [4](https://trustible.ai/ai-mitigations/system-prompt-guidance/), [5](https://www.youtube.com/watch?v=3qhDWW2QQfU&t=17)]

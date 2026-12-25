---
name: llm-agents
description: Use when designing or changing LLM agents, tools, prompts, schemas, model routing or agent output.
---

# LLM agents & prompts

## Layering
- **The agent loop stays agnostic.** No feature code in the loop; a tool that needs something carried adds a generic field to its result.
- **Agent memory travels in tool results**, visible in history. Never put one agent's private state in shared structures (session, conversation).
- Tool output is observation, not a control channel. Step labels come from the model's own reason or the real argument.
- **Tool names by scope**: `<feature>_<object>`; labels are the user's words for the action, never a backend name.

## Let the model judge
- **No code gates on judgment.** Don't decide with counters ("≥ 3 tool calls"); put the criteria in the prompt. Code enforces only facts.
- **Agents see real names.** Give the full list of real names (tables, documents, tags) with descriptions plus a tool that opens one by exact name. No word-splitting regex search in between.
- **Thresholds are tool parameters.** The user's value wins; if it changes the answer a lot, the agent asks; otherwise it picks from the data and says which. Statistical cuts validated on real data stay in the tool; the agent never lowers one to find something.
- **Agents doubt before explaining.** Tools return data-specific doubts (what could make the result wrong, which record would confirm it). The agent confirms with a second source and grades findings. Re-running the same call is not verification.

## Prompts
- Write instructions in positive form: say what to do ("read the section before you talk about it"), not what to avoid. When moving an old prompt, rewrite its "never"/"do NOT" lines; keep every rule.
- No shouting: no ALL-CAPS labels or emphasis (NEVER, MUST, ONLY, GATE). Order and headings carry the weight.
- Describe the work, not a persona: "Working on the report open on screen: …", never "You are the maintenance engineer …".
- A rule that spans turns is written as the procedure: "show a short before → after and ask; after the user approves in a later message, call the tool".
- Put each instruction where it applies: what depends on what is open on screen goes in that screen's note; what depends on the question goes in a skill reference the model reads when it needs it; what always applies goes in the skill body.
- After rewording a prompt, re-run the live check of the behaviour it carries (the confirmation gate, the edit format).
- Language: models follow the user's language already. It breaks when the engine sends its own English text as `role=user`; fix it there. Engine notices are English; generated content follows the configured language.
- Plain words by default; real table/column names and SQL only when the user asks technically. Internal tool names never.
- Closed schemas with named required-nullable fields; optional `x?` fields loop structured output.

## Skills
- One general agent, many skills: a chat screen is the same agent with its skill preloaded and a note of what is open, not a separate agent.
- Skills follow the Agent Skills format (agentskills.io): `skills/<name>/SKILL.md` with `name` (equal to the folder) and `description` (what it does and when to load it), the method as the body (under 500 lines), long or occasional parts in `references/` read on demand. Code holds only what a folder can't: tools, permission, availability, databases.
- Name a skill by its area as the user calls it (`drilling`, `reports`, `series-analysis`), never by the role of an old agent.
- The catalog lists only skills the user may load and that work here; a skill tied to what a screen has open is preloaded there and offered nowhere else.
- A screen's skill reuses what the screen already read this turn; its tools replace the general ones of the same name.
- Handing the conversation to another agent leaves the screen's context behind: prefer a skill reference the same agent follows.

## Sources and output
- Sources come from what tools returned, not from what the model cites. Citations resolve only against that list.
- Web answers without source links fall back to a search that has them.
- Exports draw charts or show tables; never raw JSON.
- Integrate declared values verbatim; show discrepancies as plain prose.
- **Valid against the schema is not complete.** Strict structured output guarantees the shape, not that every row came. Splitting, numbering, merging and counting live in code; a count that doesn't match fails loudly, and nothing partial is saved in silence.

## Models and providers
- Exact model pins. Swaps are the human's call, with evidence.
- Direct providers (Anthropic, OpenAI, Gemini, Azure) must work fully; a proxy that can't carry a feature skips it.

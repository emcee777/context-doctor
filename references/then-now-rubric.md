# Then→Now Context Audit Rubric

Origin: [Anthropic, “The new rules of context engineering for Claude 5-generation models”](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models). Use public principles only; do not reproduce proprietary prompt text.

| Then → now | Audit question |
|---|---|
| Rules → judgement | Does this surface prescribe style or routine judgment that surrounding code and task context can decide? |
| Examples → interfaces | Could constraining examples become enums, expressive parameters, schemas, or other clearer interfaces? |
| Upfront → progressive disclosure | Is task-specific detail loaded before it is needed instead of deferred through a focused skill or reference? |
| Repetition → simple tool descriptions | Does the same tool-use guidance recur here instead of living once in a concise tool description? |
| Manual memory → auto-memory | Does the surface duplicate transient memory; and does it preserve the durable explicit log that auto-memory must not replace? |
| Markdown specs → rich references | Would executable code, HTML, tests, rubrics, or another high-fidelity reference communicate the requirement better? |

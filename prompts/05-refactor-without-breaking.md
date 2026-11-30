# 05 · Refactor without breaking

Refactor a file for readability with a plan-first, step-by-step flow and no behaviour change.

**Use it when:** A file grew messy and you want it cleaner without a risky rewrite.

**You provide:** the file to refactor

**You get:** A plan of at most 5 steps, then one step at a time after your OK, with public names unchanged.

## Prompt
```
Refactor this file for readability.
Rules:
- Behavior must stay exactly the same.
- No new dependencies.
- Keep public function names.
Show the plan first (max 5 steps), wait for my OK, then do it step by step.
```

## Tips
- Commit before you start so every step is easy to review and revert.
- Approve the plan only if every step is small and testable on its own.
- Run your tests after each step, not only at the end.

---
[All prompts](../README.md) · [gorkemkara.net/prompts/ship-faster](https://gorkemkara.net/prompts/ship-faster)

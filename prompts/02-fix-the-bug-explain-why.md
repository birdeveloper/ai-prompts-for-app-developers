# 02 · Fix the bug, explain why

Get the smallest possible fix for a bug plus a plain explanation of the real cause.

**Use it when:** A crash, a failing test or a wrong value, and you want to understand it, not just make it disappear.

**You provide:** error message / stack trace, relevant code

**You get:** Two sentences on the cause, a minimal diff, and one concrete way to verify the fix.

## Prompt
```
Here is the error and the code around it.
1. Explain in 2 sentences what is actually going wrong.
2. Give the smallest change that fixes it.
3. Tell me how to check the fix worked.
Do not rewrite code that isn't related to the bug.
```

## Tips
- Paste the full error and stack trace, not a summary.
- Include the code around the failing line, plus anything it calls.
- If the fix touches more than a few lines, ask why. Big fixes for small bugs are a warning sign.

---
[All prompts](../README.md) · [gorkemkara.net/prompts/ship-faster](https://gorkemkara.net/prompts/ship-faster)

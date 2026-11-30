# 04 · Tests for what I just built

Generate tests for a feature you just finished, focused on how real users break things.

**Use it when:** A feature works on your machine and you want tests before you move on.

**You provide:** the feature code (or the files changed)

**You get:** Tests for the happy path, three realistic misuse cases and one edge case, using the project's existing test tools.

## Prompt
```
Here is a feature I just finished.
Write tests for:
- the happy path
- the 3 most likely ways a real user breaks it
- one edge case I probably forgot
Use the test setup already in this project. Don't add new libraries.
After the tests, tell me which case you think is most likely to fail.
```

## Tips
- Run it inside your coding agent so it can see the existing test setup.
- Keep the "most likely to fail" answer. It is a good place to start manual testing.
- Reject any new library it adds; the prompt asks it not to.

---
[All prompts](../README.md) · [gorkemkara.net/prompts/ship-faster](https://gorkemkara.net/prompts/ship-faster)

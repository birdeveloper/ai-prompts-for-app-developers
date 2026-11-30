# 01 · Screen from a sketch

Turn a rough sketch or screenshot into a working screen in SwiftUI, Jetpack Compose or React Native.

**Use it when:** You have a whiteboard photo, a napkin sketch or a competitor screenshot and want a first working version fast.

**You provide:** framework (SwiftUI / Jetpack Compose / React Native), the sketch image

**You get:** Before any code, a short list of open questions (max 5). After you answer, one screen file with the layout and a single place for sample data.

## Prompt
```
You are a senior mobile UI engineer.
I'm attaching a rough sketch of a screen.
Build it in [SwiftUI / Jetpack Compose / React Native].
Rules:
- Match the layout, not the exact pixels.
- Use the platform's default components first.
- Support dark mode and dynamic text size.
- Put fake data in one place so I can swap it later.
Before writing code, list what you're unsure about in max 5 bullets.
```

## Tips
- Pick one UI framework per run; mixing them makes the output vague.
- Read the "unsure" list first. Answering it before the code is generated saves most of the rework.
- Ask for previews (SwiftUI `#Preview`, Compose `@Preview`) so you can check the layout without running the app.

---
[All prompts](../README.md) · [gorkemkara.net/prompts/ship-faster](https://gorkemkara.net/prompts/ship-faster)

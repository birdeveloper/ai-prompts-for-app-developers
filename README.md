<p align="center"><img src="assets/banner.png" alt="AI prompts for app developers: 6 copy-paste prompts to ship app features faster" width="100%"></p>

# AI Prompts for App Developers

Copy-paste prompts for building mobile apps with AI: from a sketch to a working screen, bug fixes, tests, refactors, store listings, launch posts, screen transitions by name and an App Review precheck. Plus a one-page DESIGN.md template your agent reads before touching UI. They work in any chat assistant and as slash commands in Claude Code.

**Full guide and updates:** [gorkemkara.net/prompts/ship-faster](https://gorkemkara.net/prompts/ship-faster)

## What's inside

| # | Prompt | What it does |
|---|---|---|
| 01 | [Screen from a sketch](prompts/01-screen-from-a-sketch.md) | Turn a rough sketch or screenshot into a working screen in SwiftUI, Jetpack Compose or React Native. |
| 02 | [Fix the bug, explain why](prompts/02-fix-the-bug-explain-why.md) | Get the smallest possible fix for a bug plus a plain explanation of the real cause. |
| 03 | [Store listing that converts](prompts/03-store-listing-that-converts.md) | Write an App Store / Google Play subtitle, the visible part of the description and keyword ideas with hard limits. |
| 04 | [Tests for what I just built](prompts/04-tests-for-what-i-just-built.md) | Generate tests for a feature you just finished, focused on how real users break things. |
| 05 | [Refactor without breaking](prompts/05-refactor-without-breaking.md) | Refactor a file for readability with a plan-first, step-by-step flow and no behaviour change. |
| 06 | [Launch post in my voice](prompts/06-launch-post-in-my-voice.md) | Draft a launch post that sounds like you, based on posts you wrote yourself. |
| 08 | [Name the transition](prompts/08-name-the-transition.md) | 8 named screen transitions with one prompt each for Jetpack Compose and SwiftUI. |
| 09 | [App Review precheck](prompts/09-app-review-precheck.md) | Check an iOS app against guidelines 4.3, 5.1.1(v), 2.1, 3.1.1 and the demo account before you submit, with file:line for every finding. |

Each prompt file explains when to use it, what to paste in, what you get back and tips from real use.

## Quick start

**Any chat assistant (Claude, ChatGPT, Gemini…)**
1. Open a prompt in [`prompts/`](prompts/).
2. Copy the block under **Prompt**, replace the `[brackets]`, paste your code, error or sketch.

**Claude Code (slash commands)**
```bash
# project-level: available in this repo only
mkdir -p .claude/commands
cp claude-code-commands/*.md .claude/commands/

# or user-level: available in every project
mkdir -p ~/.claude/commands
cp claude-code-commands/*.md ~/.claude/commands/
```
Then run, for example:
```
/fix-the-bug-explain-why TypeError in CartViewModel when the list is empty
```
Whatever you type after the command is passed in as `$ARGUMENTS`.

## Screen transitions by name

"Make it smoother" means nothing to an AI. Say the name of the transition and you get that animation:

| Transition | Use it for |
|---|---|
| Crossfade | switching content in one area: tabs, loading → loaded |
| Slide / push | going deeper: list → detail |
| Shared element (hero) | the same image or title on both screens |
| Container transform | a card that grows into its own screen |
| Scale + fade | dialogs, menus, popovers |
| Bottom sheet | short side tasks: filters, share, pickers |
| Parallax scroll | detail pages with a big header image |
| Matched geometry morph | a button that turns into a panel on the same screen |

Each one has a Compose and a SwiftUI prompt with the real API names in [`prompts/08-name-the-transition.md`](prompts/08-name-the-transition.md). In Claude Code:
```
/name-the-transition container transform from ProductCard to ProductDetailScreen
```
Demo and all 8 prompts on one page: [gorkemkara.net/ai/screen-transitions](https://gorkemkara.net/ai/screen-transitions)

## DESIGN.md template for mobile apps

A real DESIGN.md beats 40 messages of "make it look nicer". [`templates/DESIGN.md`](templates/DESIGN.md) is one page:

- 1 accent color and where it's allowed
- 5 text sizes, that's it
- spacing 4 / 8 / 16 / 24 / 32
- every screen has loading, empty, error and content
- a banned list: gradients on cards, fake stats, emoji as icons, placeholder text

Copy it to your repo root, fill in the brackets, and point your agent at it:
```bash
cp templates/DESIGN.md ./DESIGN.md
echo "Read DESIGN.md before creating or changing any UI." >> CLAUDE.md
```

## App Review precheck

Before you press Submit, let the agent read the project and check the rules that reject the most apps: 4.3 spam, 5.1.1(v) account deletion, 2.1 completeness, 3.1.1 in-app purchase and the demo account. Every finding cites a file and line, anything it can't see in code is marked CHECK MANUALLY.
```
/app-review-precheck demo account: review@example.com, login with email code
```
Prompt version for any assistant: [`prompts/09-app-review-precheck.md`](prompts/09-app-review-precheck.md)

## Examples

- **Screen from a sketch:** attach a photo of a hand-drawn settings screen, set the framework to Jetpack Compose. Expect a short list of questions first ("Should the toggle rows be grouped?"), then one Compose file with `@Preview`.
- **Store listing:** "App: a habit tracker that reminds you with one tap. Audience: busy students." Expect a subtitle under 30 characters, three opening lines and five keyword ideas.
- **Refactor:** paste a 400-line view model. Expect a 5-step plan and no code until you reply "OK".

## Why these work

- **Limits beat clever wording.** Character limits, "no new libraries" and "max 5 bullets" stop the model from padding.
- **Questions before code.** Making the model list what it is unsure about catches wrong assumptions early.
- **Small, checkable steps.** Plans and minimal diffs keep you in control of your codebase.

## Works with

Any chat-based assistant that accepts plain text. The slash command files use the Claude Code custom command format (`.claude/commands/*.md`).

## Contributing

Found a better wording or a new use case? Open an issue or a PR. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE): use them in personal and commercial projects.

---
Made by [Gorkem Kara](https://gorkemkara.net) · new prompt sets every week: X / Instagram / Threads [@gorkemkaranet](https://x.com/gorkemkaranet)

# DESIGN.md · [App name]

<!--
Mobile app design rules, one page. Put this file in the root of your repo and tell your agent
(CLAUDE.md, AGENTS.md, .cursor/rules) to read it before touching any UI.
Fill in every [bracket]. Delete this comment when you're done.
-->

Read this before you create or change any screen. If a rule here conflicts with a request, ask me first.

## 1. Brand
- One sentence: [what the app does, for whom].
- Feel: [3 words, e.g. calm, fast, trustworthy]. Not: [3 words you never want, e.g. playful, loud, corporate].

## 2. Color
| Token | Light | Dark | Allowed on |
|---|---|---|---|
| `accent` | [#hex] | [#hex] | primary button, selected tab, links, progress. Nothing else |
| `background` | [#hex] | [#hex] | screen background |
| `surface` | [#hex] | [#hex] | cards, sheets, inputs |
| `text` | [#hex] | [#hex] | body and titles |
| `textMuted` | [#hex] | [#hex] | captions, hints, timestamps |
| `danger` | [#hex] | [#hex] | destructive actions and errors only |

- One accent. Never a second brand color "for variety".
- Body text contrast at least 4.5:1 on its background, in both modes.

## 3. Type: 5 sizes, that's it
| Token | Size / line height | Weight | Use |
|---|---|---|---|
| `display` | 32 / 40 | Bold | one per screen, top of onboarding or empty states |
| `title` | 22 / 28 | Semibold | screen titles |
| `headline` | 17 / 24 | Semibold | section headers, card titles |
| `body` | 15 / 22 | Regular | everything else |
| `caption` | 12 / 16 | Regular | metadata, helper text |

- Font: [system font / font name]. Respect Dynamic Type (iOS) and font scale (Android), nothing clips at the largest setting.

## 4. Spacing
- Scale: `4 · 8 · 16 · 24 · 32`. No other values.
- Screen side padding: 16. Between sections: 24. Inside cards: 16.
- Corner radius: [8 / 12 / 16], one value for cards, one for buttons.
- Touch targets at least 44 pt (iOS) / 48 dp (Android).

## 5. Components
- Use platform components first (SwiftUI / Material 3). Custom component only when the platform one can't do it.
- Buttons: one primary per screen, the rest secondary or text buttons.
- Icons: [SF Symbols / Material Symbols], one style, one weight.
- Lists over grids unless the content is visual (photos, products).

## 6. Every screen has 4 states
Never ship a screen with only the happy path.
| State | What to show |
|---|---|
| Loading | skeleton in the shape of the real content, no spinner on a blank screen |
| Empty | one line on why it's empty + one action that fixes it |
| Error | what went wrong in plain words + Retry. Never a raw error code alone |
| Content | the real thing |

## 7. Motion
- Durations 150-300 ms, one easing for the whole app.
- Name the transition (crossfade, push, shared element, bottom sheet…), never "make it smooth".
- Reduce motion on: fade only.

## 8. Copy
- Sentence case everywhere. Buttons are verbs ("Save", "Add habit"), not "OK" / "Submit".
- No exclamation marks in errors. No jokes in errors.

## 9. Banned
- Gradients on cards and buttons.
- Fake stats, fake reviews, fake user counts or "trusted by" logos.
- Emoji as icons.
- Placeholder text ("Lorem ipsum", "John Doe", "Coming soon") in anything that ships.
- A second accent color, glow effects, glassmorphism on content.
- Text on top of photos without a scrim.
- Hidden content behind the tab bar or home indicator.

## 10. Before you say a screen is done
- [ ] Light and dark mode both checked
- [ ] Largest text size checked, nothing clipped
- [ ] Loading, empty and error states exist
- [ ] Only tokens from this file are used (colors, sizes, spacing)
- [ ] Nothing from the banned list

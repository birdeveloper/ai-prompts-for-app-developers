# 08 · Name the transition

"Make it smoother" means nothing to an AI. Every screen change has a name. Say the name and you get that animation, in Jetpack Compose or SwiftUI.

**Use it when:** A screen change feels cheap (hard cut, random fade) and you know roughly what it should feel like but not what to ask for.

**You provide:** the two screens or states (file names or a short description), the transition name from the table below, Compose or SwiftUI

**You get:** the transition wired into your existing code with the platform API listed below, one duration and easing for all of it, and nothing else changed.

## The 8 transitions

| # | Name | What you see | Use it when |
|---|---|---|---|
| 1 | Crossfade | Old content fades out while new content fades in, same place | Switching content inside one area: tabs, filters, loading → loaded |
| 2 | Slide / push | New screen slides in from the edge, old one slides out the other way | Going deeper in a flow: list → detail, step 1 → step 2 |
| 3 | Shared element (hero) | One element (photo, avatar, title) flies from screen A to its spot on screen B | The same object is on both screens and you want the eye to follow it |
| 4 | Container transform | The whole card grows into the next screen | Tapping a card, list row or FAB that opens its own full screen |
| 5 | Scale + fade | Content scales up a little from ~92% while fading in | Dialogs, popovers, menus, anything that appears on top |
| 6 | Bottom sheet | A panel slides up from the bottom and stops at a height, drag to dismiss | Short secondary tasks: filters, share, quick edit, pickers |
| 7 | Parallax scroll | Header image moves slower than the content while you scroll | Detail pages with a big header image |
| 8 | Matched geometry morph | One control changes shape into another on the same screen | Button → expanded panel, search icon → search field, moving tab indicator |

## Prompt
```
You are a senior mobile UI engineer.
Add a [TRANSITION NAME] transition between [SCREEN / STATE A] and [SCREEN / STATE B] in [Jetpack Compose / SwiftUI].
Rules:
- Use the platform API for it, no third-party animation library.
- One duration and one easing for the whole transition, tell me which values you picked.
- Keep the existing navigation, state and layout as they are. Only add what the animation needs.
- If the transition needs a shared key or id, use the item's real id, not its index.
- Respect reduce motion: fall back to a simple fade.
Before writing code, list the files you will touch and what changes in each, max 5 bullets.
```

## One-line prompts per transition

Paste the main prompt above, or just one of these lines when you already have the code open in your agent.

### 1. Crossfade
- **Compose:** `Crossfade between the loading, error and content states of [Screen] using AnimatedContent with fadeIn() togetherWith fadeOut(), 250 ms, keyed by the state type.`
- **SwiftUI:** `Crossfade between the loading, error and content states of [View]: switch on the state, give each branch .transition(.opacity) and change the state inside withAnimation(.easeInOut(duration: 0.25)).`

### 2. Slide / push
- **Compose:** `In my NavHost, make [ListRoute] → [DetailRoute] a horizontal push: enterTransition slideIntoContainer(SlideDirection.Start), exitTransition slideOutOfContainer(SlideDirection.Start), and the reverse for popEnter/popExit, 300 ms.`
- **SwiftUI:** `Make [Step A] → [Step B] a push from the trailing edge: if it is a NavigationStack keep the system push, if it is a state switch use .transition(.push(from: .trailing)) inside withAnimation, and the reverse edge when going back.`

### 3. Shared element (hero)
- **Compose:** `Shared element transition for the product image from [ListItem] to [DetailScreen]: wrap the NavHost in SharedTransitionLayout, use Modifier.sharedElement(rememberSharedContentState(key = "image-${item.id}"), animatedVisibilityScope) on both images, pass the scopes down instead of making them global.`
- **SwiftUI:** `Hero transition for the product image from the [ListItem] to [DetailView]: on iOS 18+ use .matchedTransitionSource(id: item.id, in: namespace) on the thumbnail and .navigationTransition(.zoom(sourceID: item.id, in: namespace)) on the destination; on older iOS fall back to the default push.`

### 4. Container transform
- **Compose:** `Container transform from [Card] to [DetailScreen]: inside SharedTransitionLayout put Modifier.sharedBounds(rememberSharedContentState(key = "card-${item.id}"), animatedVisibilityScope, resizeMode = RemeasureToBounds) on the card container and on the detail root, keep the card's corner radius during the animation.`
- **SwiftUI:** `Container transform from [Card] to [DetailView]: mark the whole card with .matchedTransitionSource(id: item.id, in: namespace) and give the destination .navigationTransition(.zoom(sourceID: item.id, in: namespace)) so the card itself grows into the screen, iOS 18+, default push below that.`

### 5. Scale + fade
- **Compose:** `Show [Dialog / Popup] with AnimatedVisibility, enter = scaleIn(initialScale = 0.92f) + fadeIn(), exit = scaleOut(targetScale = 0.92f) + fadeOut(), 200 ms, scale from the center.`
- **SwiftUI:** `Show [Overlay] with .transition(.scale(scale: 0.92).combined(with: .opacity)) and toggle it inside withAnimation(.spring(duration: 0.25)).`

### 6. Bottom sheet
- **Compose:** `Move [Filters / Picker] into a Material 3 ModalBottomSheet with rememberModalBottomSheetState(), drag handle on, close it with sheetState.hide() and only then remove it from composition.`
- **SwiftUI:** `Present [Filters / Picker] with .sheet(isPresented:) and add .presentationDetents([.medium, .large]) and .presentationDragIndicator(.visible), keep the state in the parent.`

### 7. Parallax scroll
- **Compose:** `Parallax header on [DetailScreen]: in the LazyColumn's first item set Modifier.graphicsLayer { translationY = if (listState.firstVisibleItemIndex == 0) listState.firstVisibleItemScrollOffset * 0.5f else 0f }, read the scroll inside graphicsLayer so it does not recompose every frame.`
- **SwiftUI:** `Parallax header on [DetailView]: in the ScrollView give the header image .visualEffect { content, proxy in content.offset(y: -proxy.frame(in: .scrollView).minY * 0.5) }, iOS 17+, clip it to its frame.`

### 8. Matched geometry morph
- **Compose:** `Morph the [button] into the [expanded panel] on the same screen: SharedTransitionLayout + AnimatedContent on the expanded flag, Modifier.sharedBounds(rememberSharedContentState(key = "morph"), this@AnimatedContent) on both shapes, animate the corner radius too.`
- **SwiftUI:** `Morph the [button] into the [expanded panel]: @Namespace, .matchedGeometryEffect(id: "morph", in: namespace) on both views, show only one of them at a time, toggle inside withAnimation(.spring(duration: 0.35)).`

## Tips
- Use the name, not the feeling. "Container transform from the card" gets one specific animation, "make it feel nicer" gets a random one every time.
- One transition per run. Asking for three at once usually breaks navigation somewhere.
- Shared element and container transform need a stable key. If the agent uses the list index, the wrong card animates after a filter.
- Ask it to check reduce motion. Most generated animations ignore it.
- Shared element APIs in Compose come from `SharedTransitionLayout` (Compose 1.7+). Zoom navigation transitions in SwiftUI need iOS 18; tell the agent your minimum OS version.

---
[All prompts](../README.md) · [gorkemkara.net/ai/screen-transitions](https://gorkemkara.net/ai/screen-transitions)

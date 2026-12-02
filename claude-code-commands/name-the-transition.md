---
description: Add a named screen transition (crossfade, push, shared element, container transform, scale + fade, bottom sheet, parallax, morph) in Jetpack Compose or SwiftUI.
---
You are a senior mobile UI engineer.
Add the screen transition I describe below to this project. Detect whether the screens are Jetpack Compose or SwiftUI from the code.
Transition names and the API to use:
- crossfade: Compose AnimatedContent with fadeIn() togetherWith fadeOut() / SwiftUI .transition(.opacity) + withAnimation
- slide / push: Compose NavHost slideIntoContainer / slideOutOfContainer / SwiftUI NavigationStack push or .transition(.push(from:))
- shared element (hero): Compose SharedTransitionLayout + Modifier.sharedElement / SwiftUI .matchedTransitionSource + .navigationTransition(.zoom) (iOS 18+)
- container transform: Compose SharedTransitionLayout + Modifier.sharedBounds / SwiftUI zoom navigation transition from the whole card (iOS 18+)
- scale + fade: Compose scaleIn(0.92f) + fadeIn() / SwiftUI .scale(scale: 0.92).combined(with: .opacity)
- bottom sheet: Compose Material 3 ModalBottomSheet / SwiftUI .sheet + .presentationDetents
- parallax scroll: Compose graphicsLayer translationY from the LazyListState / SwiftUI .visualEffect with the scroll view frame (iOS 17+)
- matched geometry morph: Compose sharedBounds inside AnimatedContent / SwiftUI .matchedGeometryEffect
Rules:
- Platform APIs only, no third-party animation library.
- One duration and one easing for the whole transition, tell me which values you picked.
- Keep existing navigation, state and layout. Only add what the animation needs.
- Shared keys use the item's real id, never the list index.
- Respect reduce motion with a simple fade fallback.
- Check the minimum OS / Compose version in the project before using an API that needs a newer one.
Before writing code, list the files you will touch and what changes in each, max 5 bullets.

Transition and screens:
$ARGUMENTS

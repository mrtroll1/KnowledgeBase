# SwiftUI / iOS Development — Weaknesses

**Source:** Republic iOS App
**Tags:** swift, swiftui, ios, mobile, navigation, state-management

Several SwiftUI state management pitfalls in the codebase:

1. **Non-`@Published` stored properties that views depend on** (e.g., `replyingToId`) — causes silent UI non-updates because SwiftUI's observation system doesn't detect changes to plain stored properties on `ObservableObject` classes.

2. **`navigationDestination(isPresented:)` with computed `Binding`** — causes race conditions and blank pages. Computed bindings can produce stale or inconsistent state during SwiftUI's navigation transitions.

3. **Not checking HTTP status codes on `URLSession.bytes()` responses** — causes silent SSE failures. `URLSession` does not throw on non-2xx responses when using the bytes stream API; the status code must be validated manually from the `URLResponse`.

These suggest areas for deeper understanding of:
- SwiftUI's observation/reactivity model (when and how views re-render)
- `URLSession` response validation patterns (especially for streaming APIs)

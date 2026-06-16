# Design Document: Cat Clicker

## Overview

The Cat Clicker is a zero-dependency, single-file web app (`index.html`) that delivers a playful and satisfying "pet a cat" interaction. The user taps or clicks a cute cat character to accumulate a Pet_Counter, triggering random CSS animations and speech bubble messages. Special milestone celebrations fire at 10, 50, 100, and 500 pets. The entire UI is styled with Tailwind CSS loaded via CDN — no build tools required.

### Design Goals

- Keep everything in one `index.html` file (HTML + inline `<style>` + inline `<script>`)
- Pure vanilla JavaScript — no frameworks, no bundlers
- Deterministic, testable core logic (counter, message selection, milestone detection) separated from DOM side effects
- Responsive across 320 px – 2560 px viewports with no horizontal scroll
- All animations complete within 800 ms; milestone speech bubble visible for ≥ 2500 ms

---

## Architecture

The app uses a **single-file, layered architecture** with a clear separation between:

1. **Data / Logic Layer** — pure functions managing state, message pools, milestone thresholds, and animation selection
2. **Rendering Layer** — DOM manipulation functions that read state and update the UI
3. **Event Layer** — thin event listeners that call logic functions then trigger rendering

```
┌──────────────────────────────────┐
│           index.html             │
│                                  │
│  ┌────────────────────────────┐  │
│  │  <style>                   │  │
│  │  Tailwind CDN + custom CSS │  │
│  │  animation keyframes       │  │
│  └────────────────────────────┘  │
│                                  │
│  ┌────────────────────────────┐  │
│  │  <body> / HTML structure   │  │
│  │  #cat-container            │  │
│  │  #speech-bubble            │  │
│  │  #counter-display          │  │
│  └────────────────────────────┘  │
│                                  │
│  ┌────────────────────────────┐  │
│  │  <script>                  │  │
│  │  ┌────────────────────┐    │  │
│  │  │  State (AppState)  │    │  │
│  │  └────────────────────┘    │  │
│  │  ┌────────────────────┐    │  │
│  │  │  Logic Functions   │    │  │
│  │  │  - pet()           │    │  │
│  │  │  - selectMsg()     │    │  │
│  │  │  - selectAnim()    │    │  │
│  │  │  - isMilestone()   │    │  │
│  │  └────────────────────┘    │  │
│  │  ┌────────────────────┐    │  │
│  │  │  Render Functions  │    │  │
│  │  │  - updateCounter() │    │  │
│  │  │  - showBubble()    │    │  │
│  │  │  - playAnimation() │    │  │
│  │  └────────────────────┘    │  │
│  │  ┌────────────────────┐    │  │
│  │  │  Event Listeners   │    │  │
│  │  │  click / touchend  │    │  │
│  │  └────────────────────┘    │  │
│  └────────────────────────────┘  │
└──────────────────────────────────┘
```

---

## Components and Interfaces

### 1. Cat Element (`#cat`)

- Rendered as a CSS/emoji-art cat inside a clickable container
- Receives CSS animation classes on each pet
- Emits `click` events consumed by the event layer

**DOM structure:**
```html
<div id="cat-container" class="relative flex items-center justify-center">
  <div id="cat" class="cursor-pointer select-none text-8xl">🐱</div>
  <div id="sparkles" class="absolute inset-0 pointer-events-none"></div>
  <div id="speech-bubble" class="absolute ...hidden..."></div>
</div>
```

### 2. Speech Bubble (`#speech-bubble`)

- Positioned above the cat using absolute/relative CSS
- Shown by adding a visible class; hidden by removing it
- Auto-hidden after 1500 ms (or 2500 ms for milestones) via `setTimeout`
- Any pending hide timer is cancelled and restarted on each new pet

### 3. Counter Display (`#counter-display`)

- A `<span>` whose `textContent` is set directly from `AppState.petCount`
- Updates synchronously in the same tick as the pet event

### 4. Sparkle System (`#sparkles`)

- A transparent overlay `<div>` that contains dynamically created `<span>` elements
- Sparkle `<span>` elements are injected by `playAnimation()` when the `sparkle` animation is selected
- Each sparkle `<span>` is positioned randomly within the overlay using inline `top`/`left` percentages
- Sparkle elements remove themselves after the animation completes (800 ms)

### 5. Logic Module (inline `<script>`)

All logic is expressed as pure or near-pure functions that operate on `AppState`:

| Function | Signature | Description |
|---|---|---|
| `pet(state)` | `(AppState) → AppState` | Returns new state with incremented count |
| `selectMessage(pool, random)` | `(string[], () → number) → string` | Returns a randomly picked message |
| `selectAnimation(pool, random)` | `(string[], () → number) → string` | Returns a randomly picked animation name |
| `isMilestone(count, milestones)` | `(number, number[]) → boolean` | Returns true if count is in milestones array |
| `getMilestoneMessage(count, map)` | `(number, Map<number,string>) → string` | Returns special message for milestone |
| `isValidPetCount(n)` | `(number) → boolean` | Returns true if n is a non-negative integer |

---

## Data Models

### AppState

```javascript
const AppState = {
  petCount: 0,           // number — total pets in session (non-negative integer)
  isAnimating: false,    // boolean — true while an animation is in progress
  bubbleTimer: null,     // TimeoutID | null — active speech bubble hide timer
};
```

### Reaction Message Pool

```javascript
const REACTION_MESSAGES = [
  "Purrrr...",
  "Meow!",
  "Nyaa~",
  "ฅ^•ﻌ•^ฅ",
  "headbutt!",
  "*kneads*",
  "content...",
  "so fluffy~",
  "brrrt!",
  "*slow blink*",
];
```

### Animation Pool

```javascript
const ANIMATIONS = ["bounce", "wiggle", "sparkle"];
```

**CSS keyframes (defined in `<style>`):**

```css
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  40%       { transform: translateY(-30px) scale(1.15); }
  70%       { transform: translateY(-12px) scale(1.08); }
}

@keyframes wiggle {
  0%, 100% { transform: rotate(0deg); }
  20%       { transform: rotate(-12deg) scale(1.1); }
  50%       { transform: rotate(14deg) scale(1.1); }
  80%       { transform: rotate(-8deg); }
}

@keyframes sparkle-pop {
  0%   { transform: scale(0) rotate(0deg);   opacity: 1; }
  60%  { transform: scale(1.4) rotate(180deg); opacity: 1; }
  100% { transform: scale(0) rotate(360deg); opacity: 0; }
}
```

Each animation class has `animation-duration: 0.7s` (≤ 800 ms), `animation-fill-mode: forwards`.

### Milestone Map

```javascript
const MILESTONES = [10, 50, 100, 500];

const MILESTONE_MESSAGES = {
  10:  "✨ First 10 pets! You're a natural!",
  50:  "🎉 50 pets! The cat is obsessed with you!",
  100: "🌟 100 pets! LEGENDARY cat petter!",
  500: "🏆 500 pets! You are the Chosen One!",
};
```

### Bubble Display Durations

```javascript
const BUBBLE_DURATION_NORMAL    = 1500; // ms
const BUBBLE_DURATION_MILESTONE = 2500; // ms
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Pet always increments counter by exactly 1

*For any* non-negative integer `petCount`, calling `pet({ petCount })` SHALL return a new state where `petCount` equals the original value plus exactly 1.

**Validates: Requirements 2.1**

---

### Property 2: Random selection always returns a pool member

*For any* non-empty array of strings (message pool or animation pool) and any random-number function returning values in [0, 1), both `selectMessage` and `selectAnimation` SHALL return a string that is an element of the input array.

> **Reflection note:** Requirements 2.2, 2.3, 3.2, and 4.2 all describe the same universal "selection from pool" behavior. They are consolidated into this single property.

**Validates: Requirements 2.2, 2.3, 3.2, 4.2**

---

### Property 3: Milestone detection is accurate and history-independent

*For any* integer `count` and milestone array `milestones`, `isMilestone(count, milestones)` SHALL return `true` if and only if `count` is an element of `milestones` — regardless of any prior interaction history.

> **Reflection note:** Requirements 6.2 and 6.4 both reduce to the same property: milestone detection is a pure function of `(count, milestones)` with no hidden state. Consolidated into one property.

**Validates: Requirements 6.2, 6.4**

---

### Property 4: Counter display always reflects current state

*For any* sequence of `pet()` calls, the value displayed in the counter element SHALL equal `AppState.petCount` after every update — the displayed integer is always consistent with the logical state.

**Validates: Requirements 5.2**

---

### Property 5: Milestone message lookup is total for all milestone values

*For any* count value that is an element of the `MILESTONES` array, `getMilestoneMessage(count, MILESTONE_MESSAGES)` SHALL return a non-empty string (never `undefined`, `null`, or `""`).

**Validates: Requirements 6.2**

---

## Error Handling

| Scenario | Handling Strategy |
|---|---|
| Click outside `#cat` | Event listener attached only to `#cat`; outside clicks are simply ignored |
| `selectMessage` called with empty pool | Guard: throw early with descriptive error (defensive; pool is a constant) |
| `selectAnimation` called with empty pool | Guard: throw early (same as above) |
| `getMilestoneMessage` called with unknown count | Return a generic fallback string rather than `undefined` |
| Rapid clicking mid-animation | New click restarts animation immediately (class swap), resets bubble timer |
| Tailwind CDN fails to load | Core functionality (counter, logic) still works; layout degrades gracefully — cat remains centered via fallback CSS |
| Very large pet counts (> Number.MAX_SAFE_INTEGER) | Not a realistic scenario; `Number.MAX_SAFE_INTEGER` is ~9 quadrillion clicks |

---

## Testing Strategy

### PBT Applicability Assessment

This feature has a pure, testable logic layer (`pet`, `selectMessage`, `selectAnimation`, `isMilestone`, `getMilestoneMessage`) that operates on simple data structures. Property-based testing is appropriate for this layer. The DOM / rendering layer is best covered by example-based tests.

### Property-Based Tests

Use a PBT library such as [fast-check](https://github.com/dubzzz/fast-check) (JavaScript) for the following properties:

| Property | Description | fast-check Arbitraries |
|---|---|---|
| Property 1 | `pet()` increments by exactly 1 | `fc.nat()` for initial petCount |
| Property 2 | `selectMessage` / `selectAnimation` return pool member | `fc.array(fc.string(), {minLength:1})`, `fc.double({min:0,max:1,noNaN:true})` |
| Property 3 | `isMilestone` is accurate and history-independent | `fc.integer()`, `fc.array(fc.integer())` |
| Property 4 | Counter display always reflects state | `fc.nat()` for call sequence length |
| Property 5 | `getMilestoneMessage` is total for milestone values | iterate over `MILESTONES` constant |

**Configuration:** Each property test MUST run a minimum of 100 iterations.

**Tag format:** `// Feature: cat-clicker, Property N: <property_text>`

### Unit / Example-Based Tests

- Verify all 8+ reaction messages are in the pool (static check)
- Verify all 3 animation names are in the pool
- Verify milestone thresholds [10, 50, 100, 500] are defined
- Verify `isMilestone(10, MILESTONES)` → `true`
- Verify `isMilestone(11, MILESTONES)` → `false`
- Verify `getMilestoneMessage` returns fallback for unknown count
- Verify `pet()` called on `{ petCount: 0 }` returns `{ petCount: 1 }`

### Integration / Manual Tests

- Open `index.html` in Chrome, Firefox, Safari — verify cat renders, counter increments, animations play
- Simulate viewport at 320 px width — verify no horizontal scroll
- Click 10 times — verify milestone reaction fires and persists ≥ 2500 ms
- Rapid clicking — verify animation restarts cleanly each time
- Verify page load < 3 s on simulated fast 3G (DevTools throttle)
- Verify touch events work on a physical or simulated iOS/Android device

# Implementation Plan: Cat Clicker

## Overview

Build a single `index.html` file containing the full cat clicker app — HTML structure, Tailwind CDN link, custom CSS keyframes, and inline JavaScript organized in three layers (Logic → Render → Event). Pure logic functions are implemented and tested with fast-check property tests before DOM wiring is added.

## Tasks

- [x] 1. Scaffold the HTML file and static structure
  - Create `index.html` at the workspace root
  - Add `<html>`, `<head>` with Tailwind CDN `<script>` tag, and `<body>`
  - Add the four main DOM elements: `#cat-container`, `#cat`, `#sparkles`, `#speech-bubble`
  - Add `#counter-display` with a label (e.g., "pets given")
  - Apply pastel Tailwind utility classes for layout: `min-h-screen`, `flex`, `flex-col`, `items-center`, `justify-center`
  - _Requirements: 1.1, 1.2, 1.3, 5.1, 5.3, 7.1, 8.1, 8.2_

- [x] 2. Add custom CSS animations inside `<style>`
  - [x] 2.1 Write the three CSS keyframe blocks: `bounce`, `wiggle`, `sparkle-pop`
    - Each keyframe must match the exact transforms specified in the design
    - Add animation utility classes `.anim-bounce`, `.anim-wiggle`, `.anim-sparkle` with `animation-duration: 0.7s` and `animation-fill-mode: forwards`
    - Add fallback centering CSS in case Tailwind CDN fails to load
    - _Requirements: 3.1, 3.4, 8.3_

- [x] 3. Implement the Logic Layer inside `<script>`
  - [x] 3.1 Define `AppState`, constants, and data pools
    - Declare `AppState` object with `petCount: 0`, `isAnimating: false`, `bubbleTimer: null`
    - Declare `REACTION_MESSAGES` array (10 messages)
    - Declare `ANIMATIONS` array (`["bounce", "wiggle", "sparkle"]`)
    - Declare `MILESTONES` array (`[10, 50, 100, 500]`)
    - Declare `MILESTONE_MESSAGES` object with all four entries
    - Declare `BUBBLE_DURATION_NORMAL = 1500` and `BUBBLE_DURATION_MILESTONE = 2500`
    - _Requirements: 3.1, 4.1, 6.1_

  - [x] 3.2 Implement `pet(state)` pure function
    - Accept an `AppState`-shaped object, return a new object with `petCount` incremented by 1
    - Do not mutate the input object
    - _Requirements: 2.1_

  - [ ]* 3.3 Write property test for `pet()` — Property 1
    - **Property 1: Pet always increments counter by exactly 1**
    - **Validates: Requirements 2.1**
    - Use `fc.nat()` as the arbitrary for initial `petCount`
    - Assert `pet({ petCount: n }).petCount === n + 1`
    - Minimum 100 iterations
    - Tag: `// Feature: cat-clicker, Property 1: pet always increments counter by exactly 1`

  - [x] 3.4 Implement `selectMessage(pool, random)` and `selectAnimation(pool, random)`
    - Both accept a non-empty string array and a `() => number` RNG in [0, 1)
    - Return `pool[Math.floor(random() * pool.length)]`
    - Guard: throw a descriptive error if `pool` is empty
    - _Requirements: 2.2, 2.3, 3.2, 4.1, 4.2_

  - [ ]* 3.5 Write property test for `selectMessage` / `selectAnimation` — Property 2
    - **Property 2: Random selection always returns a pool member**
    - **Validates: Requirements 2.2, 2.3, 3.2, 4.2**
    - Use `fc.array(fc.string(), { minLength: 1 })` for the pool and `fc.double({ min: 0, max: 1, noNaN: true })` for the RNG seed
    - Assert the returned value is an element of the input array
    - Minimum 100 iterations
    - Tag: `// Feature: cat-clicker, Property 2: random selection always returns a pool member`

  - [x] 3.6 Implement `isMilestone(count, milestones)`
    - Return `true` if and only if `count` is in the `milestones` array (use `Array.prototype.includes`)
    - _Requirements: 6.2, 6.4_

  - [ ]* 3.7 Write property test for `isMilestone()` — Property 3
    - **Property 3: Milestone detection is accurate and history-independent**
    - **Validates: Requirements 6.2, 6.4**
    - Use `fc.integer()` for `count` and `fc.array(fc.integer())` for `milestones`
    - Assert `isMilestone(count, milestones) === milestones.includes(count)`
    - Minimum 100 iterations
    - Tag: `// Feature: cat-clicker, Property 3: milestone detection is accurate and history-independent`

  - [x] 3.8 Implement `getMilestoneMessage(count, map)`
    - Return the corresponding message from `map` if `count` is a known key
    - Return a non-empty generic fallback string (e.g., `"🎉 Amazing!"`) if `count` is not in `map`
    - _Requirements: 6.2_

  - [ ]* 3.9 Write property test for `getMilestoneMessage()` — Property 5
    - **Property 5: Milestone message lookup is total for all milestone values**
    - **Validates: Requirements 6.2**
    - Iterate over all values in `MILESTONES` and assert `getMilestoneMessage(n, MILESTONE_MESSAGES)` returns a non-empty string
    - Minimum 100 iterations (or one assertion per MILESTONES entry — all four must pass)
    - Tag: `// Feature: cat-clicker, Property 5: getMilestoneMessage is total for all milestone values`

- [~] 4. Checkpoint — logic layer complete
  - Ensure all property tests pass with a minimum of 100 iterations each. Ask the user if questions arise.

- [ ] 5. Implement the Render Layer
  - [~] 5.1 Implement `updateCounter(count)`
    - Select `#counter-display` and set its `textContent` to the new count synchronously
    - _Requirements: 5.2_

  - [ ]* 5.2 Write property test for counter display — Property 4
    - **Property 4: Counter display always reflects current state**
    - **Validates: Requirements 5.2**
    - Use `fc.nat()` for call sequence length; simulate N sequential `pet()` + `updateCounter()` calls against a real DOM node (jsdom or equivalent) and assert the displayed integer equals `AppState.petCount` after each call
    - Minimum 100 iterations
    - Tag: `// Feature: cat-clicker, Property 4: counter display always reflects current state`

  - [~] 5.3 Implement `showBubble(message, isMilestoneReaction)`
    - Select `#speech-bubble`, set its `textContent` to `message`, make it visible (remove hidden class / add visible class)
    - Clear any existing `AppState.bubbleTimer` before setting a new one
    - Set a `setTimeout` to hide the bubble after `BUBBLE_DURATION_MILESTONE` if `isMilestoneReaction` is true, else `BUBBLE_DURATION_NORMAL`
    - Store the timer ID in `AppState.bubbleTimer`
    - _Requirements: 4.2, 4.3, 4.4, 6.3_

  - [~] 5.4 Implement `playAnimation(animName)`
    - Remove any existing animation classes from `#cat` (force a reflow to allow restart)
    - Add the corresponding `.anim-{animName}` class to `#cat`
    - If `animName === "sparkle"`, inject 6–8 randomly positioned `<span>` elements into `#sparkles` and remove them after 800 ms
    - _Requirements: 2.2, 2.4, 3.2, 3.3, 3.4_

- [ ] 6. Implement the Event Layer and wire everything together
  - [~] 6.1 Attach the `click` event listener to `#cat`
    - On click: call `pet(AppState)` and update `AppState.petCount`
    - Call `selectAnimation(ANIMATIONS, Math.random)` and pass result to `playAnimation()`
    - Check `isMilestone(AppState.petCount, MILESTONES)`: if true, call `showBubble(getMilestoneMessage(...), true)`, else call `showBubble(selectMessage(REACTION_MESSAGES, Math.random), false)`
    - Call `updateCounter(AppState.petCount)`
    - Ensure the listener is on `#cat` only so clicks outside the cat do not trigger a reaction
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 4.4, 5.2, 6.2, 6.3_

  - [~] 6.2 Add responsive layout and viewport polish
    - Verify the layout has no horizontal scroll at 320 px (add `overflow-x: hidden` to `body` if needed)
    - Ensure `#cat` text size is large enough to tap on mobile (`text-8xl` or equivalent)
    - Verify touch events fire correctly by confirming `click` events propagate on touchscreen (browsers fire `click` on touchend by default — no extra handler needed unless behavior is inconsistent)
    - _Requirements: 1.3, 7.2, 7.3, 7.4_

- [~] 7. Final checkpoint — full integration
  - Ensure all property tests and unit tests pass. Open `index.html` in a browser, click the cat 10 times, and verify the milestone reaction fires and persists. Ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- fast-check (`fc`) is used for all property-based tests; load via CDN script tag in the test file or use a minimal Node.js test runner
- Each property test tag matches the format `// Feature: cat-clicker, Property N: <text>` for traceability
- Checkpoints at tasks 4 and 7 ensure incremental validation at natural boundaries
- The entire deliverable is a single `index.html` — no build step, no dependencies beyond Tailwind CDN

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1", "3.1"] },
    { "id": 1, "tasks": ["3.2", "3.4", "3.6", "3.8"] },
    { "id": 2, "tasks": ["3.3", "3.5", "3.7", "3.9"] },
    { "id": 3, "tasks": ["5.1", "5.3", "5.4"] },
    { "id": 4, "tasks": ["5.2"] },
    { "id": 5, "tasks": ["6.1"] },
    { "id": 6, "tasks": ["6.2"] }
  ]
}
```

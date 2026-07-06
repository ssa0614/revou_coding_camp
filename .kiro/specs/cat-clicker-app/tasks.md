# Implementation Plan: Cat Clicker App

## Overview

Build a single self-contained `index.html` file that delivers a high-engagement cat clicker experience. All CSS (Tailwind via CDN + custom keyframes) and JavaScript are inlined in one file. The implementation proceeds in layers: HTML skeleton → state & logic → animations → accessibility & polish → testing.

---

## Tasks

- [ ] 1. Create HTML skeleton and base styles
  - Create `index.html` with `<!DOCTYPE html>` boilerplate, Tailwind CDN `<link>` tag with `onerror` fallback handler, and a `<style>` block for fallback inline styles
  - Add the `#app-container`, `#purr-counter` (with `#count-value` and `#count-label`), `#milestone-msg`, `#cat`, `#reaction-msg`, and `#emoji-layer` elements in the `<body>`
  - Include Tailwind utility classes on layout containers to centre everything on the viewport
  - Add fallback CSS rules under a `body.no-tailwind` selector inside the `<style>` block so layout stays coherent when the CDN fails
  - _Requirements: 1.1, 1.3, 5.1, 5.3, 8.1, 8.3_

- [ ] 2. Implement the CSS-art cat and idle/happy animations
  - [ ] 2.1 Render the cat element
    - Inside `#cat`, add the ASCII/emoji cat composition using `<pre>` or nested `<span>` elements with Tailwind typography classes
    - Set `tabindex="0"`, `role="button"`, and `aria-label="Pet the cat"` on `#cat`
    - _Requirements: 1.2, 9.1, 9.3_

  - [ ] 2.2 Define CSS keyframe animations
    - Add `@keyframes cat-idle` (gentle bob/breathe, cycle 2 s) and `@keyframes cat-happy` (quick wiggle/bounce, 600 ms) to the `<style>` block
    - Add `.cat-idle` and `.cat-happy` CSS classes that apply the respective animations
    - Define `@keyframes emoji-float` (translate upward ≥ 80 px, fade opacity 1→0, 1200 ms) and `.floating-emoji` class
    - Define `@keyframes milestone-appear` and `.milestone-appear` class for the banner fade-in
    - _Requirements: 4.2, 7.1, 7.2_

  - [ ] 2.3 Wire idle animation with timer
    - Inside the `<script>` tag, after declaring the `state` object, start the idle timer: `setTimeout` of 3000 ms that adds `.cat-idle` class to `#cat` when no pet action has occurred
    - Always `clearTimeout(state.idleTimerId)` before reassigning to prevent timer leaks
    - _Requirements: 4.1, 4.3_

- [ ] 3. Implement core state and data
  - [ ] 3.1 Declare the `state` object and data constants
    - Write the `state` object with fields: `purrCount`, `lastReactionIndex`, `isHappyActive`, `pendingPet`, `idleTimerId`
    - Write the `REACTIONS` array (minimum 12 entries) — each entry has `message` (string), `emojis` (string[]), and optional `special` (boolean)
    - Write the `MILESTONES` array `[10, 25, 50, 100]`
    - _Requirements: 3.1, 3.2_

  - [ ] 3.2 Implement pure logic helpers
    - `pickReaction(lastIndex)` — returns a random index from `REACTIONS` that is not equal to `lastIndex`
    - `isMilestone(count)` — returns `true` iff `count` is in `MILESTONES` or `(count > 100 && count % 100 === 0)`
    - `buildMilestoneMessage(count)` — returns a non-empty celebratory string containing `count`
    - _Requirements: 3.3, 6.1_

  - [ ]* 3.3 Write property test for `isMilestone` (Property 4)
    - **Property 4: Milestone trigger correctness**
    - Use fast-check to generate arbitrary positive integers; assert `isMilestone(n) === (MILESTONES.includes(n) || (n > 100 && n % 100 === 0))`
    - **Validates: Requirements 6.1**

  - [ ]* 3.4 Write property test for `pickReaction` (Property 2)
    - **Property 2: No consecutive duplicate reactions**
    - Use fast-check to generate a sequence of N ≥ 2 pet actions; for every adjacent pair assert `reactions[i].message !== reactions[i+1].message`
    - **Validates: Requirements 3.3**

  - [ ]* 3.5 Write property test for reaction pool invariant (Property 6)
    - **Property 6: Reaction pool size invariant**
    - Assert `REACTIONS.length >= 10`; assert every entry has a non-empty `message` string and non-empty `emojis` array
    - **Validates: Requirements 3.1, 3.2**

- [ ] 4. Implement DOM update helpers and pet action handler
  - [ ] 4.1 Implement DOM update helpers
    - `renderCounter()` — reads `state.purrCount` and sets `#count-value` `textContent`; schedule via `requestAnimationFrame`
    - `renderReaction(reaction)` — sets `#reaction-msg` `textContent` to `reaction.message`
    - _Requirements: 5.1, 5.2, 5.3_

  - [ ] 4.2 Implement `spawnEmoji(emoji, x, y)` helper
    - Creates a `<span>` with class `floating-emoji`, sets `textContent` to `emoji`, positions it absolutely at `(x, y)` inside `#emoji-layer`
    - Computes a random horizontal drift in `[−30, +30]` px and applies it as a CSS custom property or inline style used by `emoji-float`
    - Appends the span to `#emoji-layer`; removes it from the DOM on `animationend` (with a 1300 ms `setTimeout` fallback)
    - Returns the created element
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

  - [ ]* 4.3 Write property test for emoji horizontal drift (Property 8)
    - **Property 8: Floating emoji horizontal drift is bounded**
    - Use fast-check to generate 1–50 random `(x, y)` coordinates; assert every computed drift satisfies `Math.abs(drift) <= 30`
    - **Validates: Requirements 7.4**

  - [ ]* 4.4 Write property test for emoji DOM cleanup (Property 3)
    - **Property 3: Floating emoji DOM cleanup**
    - Spawn 1–20 emoji spans with jsdom; fire all `animationend` events; assert `document.querySelectorAll('.floating-emoji').length === 0`
    - **Validates: Requirements 7.3**

  - [ ] 4.5 Implement `triggerHappy()` animation helper
    - Removes `.cat-idle` from `#cat`; adds `.cat-happy`
    - Sets `state.isHappyActive = true`
    - After 600 ms: removes `.cat-happy`, re-applies `.cat-idle`, sets `state.isHappyActive = false`
    - If `state.pendingPet` is `true`, call `doPet()` and reset `state.pendingPet = false`
    - _Requirements: 2.3, 4.3_

  - [ ] 4.6 Implement `doPet()` — the core pet action
    - Increment `state.purrCount`; call `renderCounter()`
    - Reset idle timer (`clearTimeout` + new 3000 ms timeout)
    - If `state.isHappyActive` is `true`: set `state.pendingPet = true` and return early
    - Call `pickReaction(state.lastReactionIndex)`; update `state.lastReactionIndex`; call `renderReaction(reaction)`
    - Get the bounding rect of `#cat` to compute spawn coordinates
    - If `isMilestone(state.purrCount)`: call `showMilestone(state.purrCount)` and spawn 8 emojis from the reaction pool milestone emoji; else if `reaction.special`: spawn 5 emojis; else spawn 1 emoji using `spawnEmoji`
    - Call `triggerHappy()`
    - _Requirements: 2.1, 2.2, 2.3, 2.5, 3.4, 3.5, 6.2_

  - [ ]* 4.7 Write property test for purr counter monotonicity (Property 1)
    - **Property 1: Purr counter monotonically increases**
    - Use fast-check to generate N ∈ [1, 500]; call `doPet()` N times with mock happy-animation timer; assert `state.purrCount === N`
    - **Validates: Requirements 2.2, 5.1, 5.2**

  - [ ]* 4.8 Write property test for no lost clicks (Property 5)
    - **Property 5: Happy animation queue — no lost clicks**
    - Use fast-check + fake timers to simulate N rapid pet actions faster than 600 ms; assert final `state.purrCount === N`
    - **Validates: Requirements 2.5**

- [ ] 5. Implement milestone banner and emoji count invariant
  - [ ] 5.1 Implement `showMilestone(count)` helper
    - Sets `#milestone-msg` `textContent` to `buildMilestoneMessage(count)`
    - Removes `hidden` class and adds `milestone-appear` animation class
    - After 2000 ms: re-adds `hidden` and removes animation class
    - _Requirements: 6.3_

  - [ ]* 5.2 Write property test for emoji count per action (Property 7)
    - **Property 7: Floating emoji count per action**
    - Spy on `spawnEmoji`; for randomly classified normal / special / milestone pet actions assert spawn counts equal 1 / 5 / 8 respectively
    - **Validates: Requirements 3.4, 3.5, 6.2**

- [ ] 6. Wire up event listeners
  - [ ] 6.1 Attach click, touchstart, and keyboard event listeners
    - Add `click` listener on `#cat` → calls `doPet()`
    - Add `touchstart` listener on `#cat` with `event.preventDefault()` → calls `doPet()`
    - Add `keydown` listener on `#cat`: if `event.key === 'Enter' || event.key === ' '` → call `doPet()` (prevent default scroll on Space)
    - _Requirements: 2.1, 2.4, 9.1, 9.2_

- [ ] 7. Checkpoint — Ensure all tests pass
  - Set up Vitest + jsdom + fast-check (`npm init -y && npm install -D vitest jsdom fast-check`) in a `tests/` directory alongside `index.html`
  - Run `npx vitest --run` and confirm all unit and property tests pass
  - Open `index.html` in a browser; manually verify: cat is centred, clicking increments counter, reactions vary, emojis float, milestone banner appears at 10 pets, keyboard Tab + Enter fires a pet action
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 8. Accessibility and colour contrast polish
  - [ ] 8.1 Verify and fix keyboard focus styles
    - Ensure `#cat` has a visible `:focus` outline (add Tailwind `focus:ring` classes or custom CSS)
    - Confirm Tab order reaches the cat element correctly
    - _Requirements: 9.1, 9.2_

  - [ ] 8.2 Verify colour contrast
    - Inspect `#purr-counter`, `#reaction-msg`, and `#milestone-msg` text against their backgrounds
    - Adjust Tailwind colour classes as needed to achieve ≥ 4.5:1 contrast ratio (WCAG 2.1 AA)
    - _Requirements: 9.4_

- [ ] 9. CDN fallback and load-time verification
  - [ ] 9.1 Test CDN failure fallback
    - Confirm `<link onerror="document.body.classList.add('no-tailwind')">` is present on the Tailwind CDN link
    - In the `<style>` block, verify `body.no-tailwind` rules cover all critical layout (flex centering, font sizes, colours)
    - _Requirements: 8.3_

  - [ ] 9.2 Verify single-file deliverability
    - Confirm the final `index.html` has no local asset dependencies (no `<img src>` pointing to local files, no external JS bundles)
    - Confirm all JavaScript is in an inline `<script>` tag and all non-Tailwind styles are in the inline `<style>` block
    - _Requirements: 8.1, 8.2_

- [ ] 10. Final checkpoint — Ensure all tests pass
  - Run `npx vitest --run` one final time; confirm zero failing tests
  - Ensure all tests pass, ask the user if questions arise.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at natural breaks
- Property tests (via fast-check) validate universal correctness properties across many random inputs
- Unit tests validate specific examples and edge cases
- The Vitest + jsdom test setup lives in a `tests/` sibling directory and does **not** affect the single-file delivery of `index.html`

---

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1", "3.1"] },
    { "id": 1, "tasks": ["2.2", "3.2"] },
    { "id": 2, "tasks": ["2.3", "3.3", "3.4", "3.5", "4.1"] },
    { "id": 3, "tasks": ["4.2", "4.5"] },
    { "id": 4, "tasks": ["4.3", "4.4", "4.6", "5.1"] },
    { "id": 5, "tasks": ["4.7", "4.8", "5.2", "6.1"] },
    { "id": 6, "tasks": ["8.1", "8.2", "9.1", "9.2"] }
  ]
}
```

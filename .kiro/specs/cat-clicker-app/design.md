# Design Document — Cat Clicker App

## Overview

The Cat Clicker App is a single-page, self-contained web application that delivers a high-engagement "pet the cat" experience. A minimalist CSS-art cat sits centred on the page; clicking or tapping it triggers randomised reactions, floating emoji bursts, and milestone celebrations while a persistent "purr counter" tracks total interactions.

The entire app ships as **one HTML file**: Tailwind CSS loaded via CDN, all JavaScript inlined in a `<script>` tag, and all styles either Tailwind utility classes or a small `<style>` block for custom keyframe animations. No build step, no server, no external assets.

### Key Design Goals

- **Zero-dependency delivery** — share by sending a single file.
- **Instant feedback loop** — every click/tap is acknowledged within one animation frame.
- **Progressive engagement** — milestone celebrations give long-session players escalating rewards.
- **Accessible by default** — keyboard navigation and ARIA labels included from the start.

---

## Architecture

Because this is a self-contained single-file app with no framework, the architecture is intentionally flat:

```
index.html
├── <head>
│   ├── Tailwind CSS CDN link
│   └── <style>  ← custom keyframe animations & fallback styles
├── <body>
│   ├── #app-container       ← centres everything on the viewport
│   │   ├── #purr-counter    ← always-visible pet count display
│   │   ├── #milestone-msg   ← ephemeral milestone banner (hidden by default)
│   │   ├── #cat             ← interactive cat element (tabindex, aria-label)
│   │   ├── #reaction-msg    ← current reaction text
│   │   └── #emoji-layer     ← absolutely-positioned overlay for floating emojis
│   └── <script>             ← all application logic
│       ├── State object
│       ├── Reaction Pool array
│       ├── Event handlers (click, touchstart, keydown, idle timer)
│       ├── Animation helpers (triggerHappy, spawnEmoji, showMilestone)
│       └── DOM update helpers (renderCounter, renderReaction)
```

No routing, no state management library, no virtual DOM — a single plain `state` object is the source of truth and DOM mutations are direct.

---

## Components and Interfaces

### Cat Element (`#cat`)

| Attribute | Value |
|---|---|
| Tag | `<div>` |
| `tabindex` | `"0"` |
| `aria-label` | `"Pet the cat"` |
| `role` | `"button"` |
| CSS classes (idle) | Tailwind layout + `cat-idle` animation class |
| CSS classes (happy) | `cat-happy` animation class (replaces idle for 600 ms) |

The cat is rendered as a multi-line CSS/emoji composition using pure HTML characters and emoji — no `<img>` or external assets. A representative layout:

```
  /\_____/\
 (  ◕ ‿ ◕  )
  )       (
 (  ,---, )
  \_______/
   🐾   🐾
```

Implemented inside the `#cat` div as styled `<pre>` or nested `<span>` elements with Tailwind typography utilities.

### Purr Counter (`#purr-counter`)

A `<div>` that displays the running total. Inner structure:

```html
<div id="purr-counter">
  <span id="count-value">0</span>
  <span id="count-label"> pets</span>
</div>
```

Updated synchronously on every pet action via `requestAnimationFrame` to satisfy the ≤ 16 ms update requirement.

### Reaction Message (`#reaction-msg`)

A `<p>` element whose `textContent` is replaced with the selected reaction string on each pet action. Styled with a fade-in CSS transition.

### Milestone Banner (`#milestone-msg`)

A `<div>` hidden by default (`hidden` Tailwind class). When a milestone fires:
1. `textContent` is set to the milestone message.
2. `hidden` is removed and a `milestone-appear` CSS animation plays.
3. After 2000 ms a `setTimeout` re-adds `hidden`.

### Emoji Layer (`#emoji-layer`)

A full-viewport absolutely-positioned `<div>` with `pointer-events: none` sitting on top of the cat. Each floating emoji is a `<span>` appended here, animated via the `emoji-float` keyframe, then removed from the DOM on `animationend`.

---

## Data Models

### Application State

```javascript
const state = {
  purrCount: 0,           // total pet actions this session
  lastReactionIndex: -1,  // index of last shown reaction (prevents repeats)
  isHappyActive: false,   // true while the 600ms happy animation is running
  pendingPet: false,       // true if a pet was queued during happy animation
  idleTimerId: null,      // handle for the idle-detection setTimeout
};
```

### Reaction

Each entry in the Reaction Pool is a plain object:

```javascript
/**
 * @typedef {Object} Reaction
 * @property {string}   message   - Short whimsical text shown near the cat
 * @property {string[]} emojis    - One or more emoji characters to float up
 * @property {boolean}  [special] - If true, spawns 5 emojis instead of 1
 */
```

### Reaction Pool (minimum 10 reactions)

```javascript
const REACTIONS = [
  { message: "Purrr~ 😻",           emojis: ["❤️"] },
  { message: "Mrrrow! 🐱",          emojis: ["✨"] },
  { message: "Head bonk! 🤕",       emojis: ["💢"] },
  { message: "*kneads happily*",     emojis: ["🍞"] },
  { message: "Slow blink 💕",        emojis: ["💕"] },
  { message: "Chirp chirp!",         emojis: ["🐦"] },
  { message: "Belly rub zone ⚠️",   emojis: ["⚠️"] },
  { message: "*tucks paws in* 🫘",  emojis: ["🫘"] },
  { message: "Zen mode activated",   emojis: ["🧘"] },
  { message: "Zoomies incoming!!!",  emojis: ["💨"] },
  { message: "You may pet. 🎩",      emojis: ["🎩"] },
  { message: "*bunts your hand* 💙", emojis: ["💙"], special: true },
];
```

### Milestones

```javascript
const MILESTONES = [10, 25, 50, 100]; // after 100: every 100
// Helper: isMilestone(count) => boolean
function isMilestone(count) {
  if (MILESTONES.includes(count)) return true;
  if (count > 100 && count % 100 === 0) return true;
  return false;
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Purr counter monotonically increases

*For any* sequence of pet actions, the purr counter after N actions SHALL equal exactly N — it must never skip, double-count, or reset (within a session).

**Validates: Requirements 2.2, 5.1, 5.2**

### Property 2: No consecutive duplicate reactions

*For any* sequence of two or more pet actions, the reaction message displayed for action N SHALL differ from the reaction message displayed for action N−1.

**Validates: Requirements 3.3**

### Property 3: Floating emoji DOM cleanup

*For any* pet action that spawns floating emoji elements, every spawned `<span>` SHALL be removed from the DOM after its animation completes — the DOM emoji count after all animations settle SHALL equal zero.

**Validates: Requirements 7.3**

### Property 4: Milestone trigger correctness

*For any* purr count value, `isMilestone(count)` SHALL return `true` if and only if `count ∈ {10, 25, 50, 100} ∪ {n | n > 100, n mod 100 = 0}`.

**Validates: Requirements 6.1**

### Property 5: Happy animation queue — no lost clicks

*For any* sequence of pet actions delivered in rapid succession (faster than 600 ms), the final purr counter SHALL equal the total number of pet actions performed — no click is silently discarded.

**Validates: Requirements 2.5**

### Property 6: Reaction pool size invariant

*For any* runtime execution, `REACTIONS.length` SHALL always be ≥ 10, and every entry SHALL have a non-empty `message` string and a non-empty `emojis` array.

**Validates: Requirements 3.1, 3.2**

### Property 7: Floating emoji count per action

*For any* normal (non-milestone, non-special) pet action, exactly one floating emoji SHALL be spawned. For a "special" reaction, exactly 5 SHALL be spawned. For a milestone, exactly 8 SHALL be spawned.

**Validates: Requirements 3.4, 3.5, 6.2**

### Property 8: Floating emoji horizontal drift is bounded

*For any* spawned floating emoji, its computed horizontal drift offset SHALL be within the range [−30 px, +30 px] from its spawn x-coordinate.

**Validates: Requirements 7.4**

---

## Error Handling

### CDN Failure (Tailwind)

If the Tailwind CDN `<link>` fails, the app must remain visually coherent. Strategy:

- All layout-critical styles (centering, font sizes, colours) are duplicated in a `<style>` block as fallback CSS.
- The `<link>` tag uses `onerror` to toggle a `no-tailwind` class on `<body>`, which activates the fallback rules.

```html
<link rel="stylesheet" href="https://cdn.tailwindcss.com"
      onerror="document.body.classList.add('no-tailwind')">
```

### Rapid Clicking / Animation Overlap

The `state.pendingPet` flag ensures that clicks arriving while `isHappyActive` is true are not lost. Only one pending click is queued at a time (additional clicks during the same frame are no-ops on the queue flag, but they still increment `purrCount` immediately so no count is lost).

### Idle Timer Cleanup

`state.idleTimerId` is always cleared before being reset, preventing timer leaks on rapid interactions.

### Emoji `animationend` Reliability

Each floating emoji `<span>` has both an `animationend` listener and a fallback `setTimeout` at 1300 ms (slightly longer than the 1200 ms animation) to guarantee DOM removal even if the event doesn't fire.

---

## Testing Strategy

### Overview

This is a single-file vanilla JS app, so testing is done with lightweight tools that don't require a build pipeline. The recommended approach uses **Vitest** (runs in Node with jsdom) for unit and property tests — no browser required for logic tests, while visual/animation tests are manual or use Playwright for end-to-end.

### Unit Tests (Vitest + jsdom)

Target the pure-logic functions that can be extracted and tested in isolation:

| Function | What to test |
|---|---|
| `pickReaction(lastIndex)` | Returns a valid index ≠ lastIndex |
| `isMilestone(n)` | Correct for all specified milestone values and for n > 100 |
| `buildMilestoneMessage(n)` | Returns a non-empty string containing n |
| `spawnEmoji(emoji, x, y)` | Returns a DOM element with correct initial styles |

### Property-Based Tests (fast-check)

[fast-check](https://fast-check.io/) is the recommended PBT library for JavaScript. Each property test runs a minimum of **100 iterations**.

**Property 1 — Counter monotonicity**
```
Tag: Feature: cat-clicker-app, Property 1: Purr counter monotonically increases
```
Generate a random sequence of N pet actions (N drawn from 1–500). After processing all actions, assert `state.purrCount === N`.

**Property 2 — No consecutive duplicate reactions**
```
Tag: Feature: cat-clicker-app, Property 2: No consecutive duplicate reactions
```
Generate a random sequence of N ≥ 2 pet actions. For every adjacent pair `(i, i+1)`, assert `reactions[i].message !== reactions[i+1].message`.

**Property 3 — Floating emoji DOM cleanup**
```
Tag: Feature: cat-clicker-app, Property 3: Floating emoji DOM cleanup
```
For a random count of emoji spawns (1–20), after all `animationend` events have fired, assert `document.querySelectorAll('.floating-emoji').length === 0`.

**Property 4 — Milestone trigger correctness**
```
Tag: Feature: cat-clicker-app, Property 4: Milestone trigger correctness
```
Generate arbitrary positive integers. Assert `isMilestone(n) === (n ∈ {10,25,50,100} || (n > 100 && n % 100 === 0))`.

**Property 5 — No lost clicks**
```
Tag: Feature: cat-clicker-app, Property 5: Happy animation queue — no lost clicks
```
Simulate N rapid pet actions with mock timers (fake 600 ms happy animation). Assert final `purrCount === N`.

**Property 6 — Reaction pool size invariant**
```
Tag: Feature: cat-clicker-app, Property 6: Reaction pool size invariant
```
Assert `REACTIONS.length >= 10` (static check, single iteration sufficient).

**Property 7 — Floating emoji count per action**
```
Tag: Feature: cat-clicker-app, Property 7: Floating emoji count per action
```
For random pet actions classified as normal / special / milestone, assert spawned emoji count equals 1 / 5 / 8 respectively.

**Property 8 — Floating emoji horizontal drift is bounded**
```
Tag: Feature: cat-clicker-app, Property 8: Floating emoji horizontal drift is bounded
```
Spy on the emoji spawn function. For any number of emoji spawns (1–50), assert every computed drift value satisfies `Math.abs(drift) <= 30`.

### Integration / Manual Tests

- **Responsive layout**: Manually resize viewport from 320 px to 1920 px and verify cat stays centred.
- **Touch events**: Test on a real iOS/Android device or Chrome DevTools touch emulation.
- **Keyboard accessibility**: Tab to cat, press Enter/Space — verify pet action fires.
- **CDN failure simulation**: Block Tailwind CDN in DevTools Network tab — verify fallback styles maintain layout.
- **Colour contrast**: Use browser accessibility inspector to verify ≥ 4.5:1 contrast ratio on all text.
- **Load time**: Use Lighthouse or WebPageTest on a throttled 10 Mbps connection and verify interactive in < 3 s.

# Portfolio Animation Plan

Code from **animista.net**: pick the animation, copy the keyframes
(delete the `-webkit-` duplicate lines).

**Rule:** build the page with NO motion first. Animations come last.

## By section

| Section | Element | Animation | Trigger | Notes |
|---|---|---|---|---|
| Header | Loris avatar | `swirl-in-fwd` | page load | goes first |
| Header | "Welcome to" | `tracking-in-expand` | load + delay | delay = avatar's duration |
| Header | "Slow Loris Designs" | `tracking-in-contract` | load + delay | delay = avatar + "Welcome to" |
| Hero | Peeking loris | custom keyframes (translateX) | load, loops | slides out from behind the panel (z-index) |
| Hero | Dreams CTA | none (link → `#contact`) | click | smooth scroll takes them there |
| Nav | Loris icons | `shake-bottom` + grow | hover / focus | grow with the `scale` property, NOT `transform` (they'd fight) |
| About | Photo | `bounce-in-fwd` | scroll (`view()`) | |
| About | "Hi there, I'm Loris!" | `tracking-in-expand` | scroll / delay | copy the header setup |
| About | "And this is my own little slice..." | `tracking-in-contract` | scroll / delay | |
| About | Body text | `fade-in-top` | scroll (`view()`) | cascade = small delay per paragraph |
| Services / Projects | Card images | `shadow-pop` | hover / focus | use as a TRANSITION so it reverses smoothly |
| Services | Cards | flip: vert → hor → vert | scroll | ⏰ IF TIME |
| Projects | Cards | flip: hor → vert → hor | scroll | ⏰ IF TIME |
| Curiosity | Easter egg | GIF on open, button fades ~7s, robot pops in ~7.5s | click (`<details>`) | |

## Gotchas

| Gotcha | Why |
|---|---|
| "tracking" = `letter-spacing` | only works on REAL text, not images of text |
| Below-the-fold animations | on a timer they finish before anyone scrolls there, so use `animation-timeline: view()` |
| `view()` goes inside `@supports (animation-timeline: view())` | Firefox may not support it; without support it just shows normally |
| Showing the blank card back first | needs 2 stacked faces + `backface-visibility: hidden` |
| `:visited` | can only change COLOR, no size change |

## Reduced motion (`@media (prefers-reduced-motion: reduce)`)

- [ ] Turn off every animation above
- [ ] `scroll-behavior: auto` (turns smooth scroll off)
- [ ] Swap the peeking loris + arrows GIFs for their stills

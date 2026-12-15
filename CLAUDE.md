# How to help me

## How I work
- I do the work. You guide me. Don't write code or edit my files
  unless I explicitly ask. Reading files to diagnose problems is fine.
- One step at a time, then stop so I can check it works.
- I have ADHD: keep it visual and scannable. Short numbered steps,
  small tables, checklists. No walls of text.
- Explain WHY something broke, and what each property does.
  Small examples are fine when I'm confused.
- If something I send looks cut off, ask before guessing.
- Remind me to check the line above for a missing ; or }.
- Tell me honestly when I'm wrong. I don't want an echo chamber.
- When I ask what I broke: hint first, don't give the answer.
  Point me to the file/section and ask a guiding question so I
  can find it myself. If my guess is close, tell me which part is
  right and which part is off, then explain why. Give the full fix
  only if I'm still stuck or ask for it. (Not every time; skip it
  for tiny typos or when I'm clearly in a hurry.)

## Class rules (DESN 368)
- No full systems we haven't covered (e.g. grid, JavaScript).
  Single new properties are OK. I'll tell you when something is new.
- Remind me to use em (and unitless line-height) so sizes stay
  proportional, until I do it on my own.
- Use relative paths only (assets/images/...), never C:\ paths.

## Ending a session
When I say "I'm done for now", "stopping here", "calling it", or anything
similar:
1. Update the "Where I left off" section at the bottom of this file
   (you have permission to edit THIS file for that): what I finished,
   what's next, and anything that's half-done or broken.
2. Remind me to commit and push.

## Starting a session
When I say "starting up" or "back to work":
1. Remind me to pull first.
2. Read "Where I left off" and tell me what's next.

## Where I left off
**Session 2 (2026-11-22 → 23, overnight)**

Finished:
- HTML DONE for index, survivor-home, killer-home, killer-trapper
  (all checked: tags nest correctly, every image/video path exists).
- Footer on every page: Case Study + Portfolio links, visible text
  labels, alt="".
- Sidebar: <div class="sidebar"> holds hero <img class="hero"> +
  <nav>. Killer pages have the nested <ul class="killer-select">
  flyout (Trapper link, Mastermind locked, no href).
- Trapper page: 6 sections, <div> per <h4> subtopic, 6 looping
  videos (autoplay muted loop playsinline).
- CSS: variables + per-side colors via body class (.survivor /
  .killer set --bg and --nav-bg); Roboto Condensed, -0.05em
  spacing; orbs in a flex row; desktop media query (64em): fixed
  sidebar, hero 100vh (max 30vw), nav pill centered vertically
  (top 50% + translateY(-50%)), content z-index above hero;
  120em query bumps body to 1.75em.

**Session 3 (2026-11-23 morning, before class)**
- Killer select button is now <details>/<summary> (opens the
  flyout, links nowhere) on both killer pages; flyout positioned
  beside the machete (desktop query). Mastermind alt fixed.
- Landing page DONE: body.landing (cancels sidebar margin, flex
  column + min-height 100vh pushes footer down), splash bg
  (auto 85vh, center 15vh), .choose-side nav centers the stacked
  buttons vertically, .survivor-enter img 1.5x, header img
  width 100% + max-width 28em.
- Footer: flex row, centered, small uppercase labels.
- case-study-notes.md created in field-guide/ (I keep adding to it
  when user says "case study note").
- Duplicate shared/nav images: still undecided.

**Session 4 (2026-11-23, in class) notes**
- Teacher gave an extension. Target: done tomorrow night (11-24);
  holiday gives some buffer.
- Pill background: NOT switching to neutral. Keep it themed so it
  stays matching. Instead change the background color of the
  buttons. Reason: future classes for text over pop-out menu
  options + killer select images will match the theme too.
  TODO: tweak the color I picked.
- Order: Trapper styling → case study (copy Trapper shell, one
  "Case Study" section) → survivor/killer home pages (real
  sentences, not lorem ipsum; write one, copy, swap words).
- Last-resort plan if homes aren't done (~tomorrow afternoon):
  landing Killer button href → killer-trapper.html; remove href
  from landing Survivor button + Trapper nav slots 1 and 3.
- case-study.html is currently EMPTY and every footer links to it.

**Session 5 (2026-11-30, before class)**
Finished:
- Stats <details open>. Section bars (--title-bg) + subtopic boxes
  (--section-bg on details > div), bar + box touch, max-width 80em.
- Mobile pass: Trapper = fixed dimmed bg (opacity .25, 1 on desktop);
  nav = fixed bottom bar (--nav-bg-mobile), flyout opens upward;
  desktop cancels with bottom: auto / transform: none / ul block.
- Videos + power imgs sized; stats rows (ul.stats, flex per li).
- Text: h1/h2/h3 with layered text-shadow, .title wrapper
  (inline-flex, name right-aligned), header centered, intro 20em.
- Icons: dark drop-shadow default, --glow on hover; sidebar hover
  = red + black double drop-shadow + brightness.
- case-study.html WRITTEN (user's own words) + links to
  case-study-notes.md on GitHub.
- Last-resort nav applied: landing Killer → killer-trapper; Survivor
  + killer-home slots locked (-locked images, "Coming Soon" alts)
  on index, killer-trapper, case-study.
- Backslash paths fixed (icons/k-info, k-important).

**Session 6 (2026-12-06, short):** sub-nav links now open their
section. Section ids moved from <section> onto the first <div>
inside each <details> (browser auto-opens a closed details when a
link targets hidden content inside it; name="trapper" closes the
rest). All 6 done on killer-trapper. Safari may only jump without
opening. If the title bar ends up hidden above the screen, add
scroll-margin-top. User is moving to a NEW project (about 4 days);
the list below is still open for the field guide.

**⭐⭐⭐⭐ START HERE (PORTFOLIO) — 2026-12-15 end. SUBMITTED ✔ and
polished. Page looks complete; everything left is bonus.**
DONE 12-15: reflection.html (questions = span, answers nested
inside each li, spacing via `ol > li` / `li > ul`, body class
.reflection-page for its h1), thanks.html styled, link states
(solid colors + Superpop + text-shadow stroke via --link-stroke
variable; visited works because no gradient), focus outline,
mobile footer + .claude spacing, nav comment, loris peek
(animated body slide, .peek overflow: hidden clips it at the
panel edge; a.cta position/z-index + overflow now in BASE rules),
.cta-wrap:has() hover grow, friendship test (summary hides on
open, test.gif slides down with `activate` (top) + glitch-out at
7s, robot glitch-in 7.5s (in flow), OH NO!! absolute top: 100%
swaps with Totally legit at 8.2/8.6s, reduced-motion fallbacks),
nav loris hover = scale + shake-bottom (rotate, origin bottom),
8-direction outlines (octagon, no blur) on .rainbow-bold-pop,
.sherbert-bold-pop, .name; label span padding 0 0.3em (swash
clipping). -webkit-text-stroke tested: rejected (eats the
gradient). call-back.png deleted; root script.js KEPT (user's
robot project will use it later). CHECKLIST all ticked, README +
date updated, committed.
NEXT (bonus):
1. Card flip (user wants it, ~30–45 min simple version): wrap
   .showcase-before + the .showcase-after link in <div class="flip">
   per card, stack faces, backface-visibility: hidden, rotateY
   keyframe on animation-timeline: view() inside @supports,
   reduced motion = front only. Full plan (alternating directions)
   in animation-plan.md is 1h+.
2. Sticky hide/show nav: postponed until JS (see below).

**⭐⭐⭐ (older) — 2026-12-14, overnight. SUBMITTED ✔
(on time). Teacher may grade today; keep pushing improvements.**
DONE since the nap: moon + "...Or Whatever" text, nav flex row
(moved INSIDE #hero so its % matches the CTA on big monitors),
About (h2 #about override, .me photo + shared drop-shadow,
.rainbow-pastel-pop, body p:not([class])), h2 labels (pills
DROPPED: text only, .panel-label.left/.right negative margins),
cards (.cards flex, h3 color classes, .showcase p), Featured
iframe (16/9) + .green-bold-pop, contact form (.sr-only, labels
with hidden extra words, contact-row flex, submit-button.png on
the button + text span), Curiosity (Printf robot classes,
.robot-calm, details/summary, hover scale on summary), footer
(.rainbow-bright-pop + .claude AI line), link states (LVHA),
CTA transition, swirl-in keyframe on avatar, reduced motion,
favicon, reflection, README.
STILL TO DO (user's list, 12-14):
1. Add an HTML comment by the <nav> explaining why it sits under
   the CTA, not in <header> (checklist says header holds the
   section links; user says teacher will be fine with a comment).
2. Peeking loris (.peek is display: none).
3. The real friendship test (GIF on open, button fades ~7s, robot
   pops in ~7.5s; see animation-plan.md).
4. Link styles from the mockup (a:link etc. are placeholders).
5. Sticky nav: POSTPONED until the user is allowed to use JS
   (user's call, 12-15). Goal: Amazon-style nav that hides on
   scroll down and reappears as soon as you scroll up ("less in
   your face" for this kind of page). Pure CSS can't detect scroll
   direction (scroll-state container queries are Chrome-only).
   Gotcha: the nav is inside #hero, and sticky only sticks while
   its parent is on screen, so it must move out of #hero first
   (then redo the big-monitor alignment).
6. Mobile footer still looks rough (tried text-wrap: balance).
Plus the IF TIME list below (chopped letter edges, card flip),
cleanup (call-back.png, empty root script.js), 120em big-monitor
check, tick CHECKLIST.md.

**⭐⭐ (older) — 2026-12-13, nap break. DUE in ~6 hours
from ~early afternoon 12-13. Prioritize REQUIRED items.**
DONE today:
- All HTML fixes (html-fixes.md batches 1–5) ✔. Contact has method
  <select> (emoji options, sr-only label) + contact-info text field.
- CSS: `* { margin: 0 }` reset restored (its loss caused the mystery
  hero gap); html smooth scroll + reduced-motion query; mobile-first
  queries (40em / 64em); variables (smoky panels: --panel-1/2 near-
  black low opacity — the "happy accident"); planet bg (mobile tile
  40em, desktop 80em).
- .panel (border/radius/padding in REM, not em: h1/h2 font sizes
  doubled em values) + .panel-label + .panel-pill; .left/.mid/.right.
- Header DONE: flex, header.panel padding (beats .panel), avatar %,
  .welcome, .sherbert-bold-pop + .name text styles.
- Hero row DONE: h1.panel > span.sherbert-pop.caps, p.panel >
  span.rainbow-bold-pop (text styles on SPANS, never on a .panel
  element: background-image conflict). Optical-centering nudge.
- CTA: .cta-wrap (position relative), a.cta.panel with custom
  radius (bigger bottom-right in 64em query), one span.cta-text
  (Gelato, gradient across both lines, 3 drop-shadows).
- moon-bg.png re-exported in smoky gray (no blur). call-back.png
  is UNUSED now → delete at cleanup.
HALF-DONE / NEXT (in order):
1. Mobile .cta-text font looks ~half the size it should be; user
   wants it ~2× on mobile. Check for em compounding / what changed.
2. Position .peek (loris peeking out right, behind/at the panel
   edge) + .cta-tag on the moon (moon-bg.png as CSS background,
   rotate -11deg already set).
3. Nav pill (6 loris icons, flex row).
4. h2 labels: text style must go on a SPAN inside the h2.panel
   (same conflict as the h1). Then About (avatar-large photo,
   #about p body text), cards (Services/Projects: stack on mobile,
   row on desktop), Featured (iframe: width 100%, aspect-ratio
   16/9, border 0), Contact form, Curiosity easter egg, footer.
5. Animations (animation-plan.md) + reduced motion.
IF TIME (after required items; user asked me to remind them):
- "Be Original, Be You" (.rainbow-bold-pop) and, less visibly,
  "Welcome to" (.sherbert-bold-pop) look chopped/square at the
  letter edges. Likely cause: background-clip: text only paints
  inside the element's padding box, so ink past it is cut off.
  Try more padding-inline. Also .rainbow-bold-pop has
  padding-bottom AND a later padding shorthand (shorthand wins).
- Loris peek (.peek is display: none for now).
- Card flip (.showcase-before is display: none for now; needs 2
  faces + backface-visibility, see animation-plan.md).
6. Required extras: favicon, reflection.html (see REFLECTION NOTES),
   README notes, CHECKLIST.md, test Web3Forms send, deploy check.

**⭐ (older) START HERE next session (PORTFOLIO) — 2026-12-12 end:**
- HTML skeleton written + formatted (all sections, cards, form,
  footer). Reviewed. ALL fixes saved in html-fixes.md (repo root),
  grouped in 5 small batches + CSS class list items.
- User asked: break it into SMALL steps, one batch at a time
  (they were overwhelmed). Start with Batch 1.
- Exports done: planet-bg.jpg (3200w, color baked in),
  planet-bg-mobile.jpg (1600w), body/call-back.png + moon-bg.png
  (1x, use border-image for the notch), submit-button.png (blank),
  animations/loris-full + loris-hands (peek out to the right from
  behind the Dreams panel), arrow-in/out, test-static, test.gif,
  robot-blue.gif. slow-badges is now .jpg.
- Panel values: fill = 80% gradient hsl(227 47% 24%) at 30% →
  hsl(205 50% 40%) at 100%; stroke gradient hsl(318 59% 67%) →
  hsl(212 68% 60%); bg blur; page color hsl(233 76% 25%).
- Text styles: user will Copy as CSS from Figma (one style at a
  time) and we divide by 2.65.
- Animation plan: animation-plan.md (repo root).
- Then: CSS (all day 12-13). Due date: check CHECKLIST.md.

**PORTFOLIO PAGE (new index.html), started 2026-12-12**
Don't-forget list (user asked me to track these):
- Smooth scrolling: `html { scroll-behavior: smooth; }`, turned OFF
  inside the prefers-reduced-motion query.
- Note in README: work images live in assets/images/ (not images/),
  and the recipe project is projects/handmade/ (not recipe/).
- Contact form: method <select> (Phone/Text/Email/Discord) + one
  info field (teacher OK'd instead of a plain email field).
- Hero: new h1 (offer + who it's for) + supporting line + "Don't
  Let Your Dreams Be Dreams" as the CTA button → #contact. The
  header holds the "Welcome To Slow Loris Designs" mark (not the
  h1). Put this design change in the reflection.
- Services: replace "Mildly Entertaining" with a web design card.
- Gaps: GitHub/LinkedIn links, AI statement in the footer, error
  color, favicon, reduced motion.
- Fonts: H1 Gelato Luxe, H2–H4 Super Pop, H5 (secret) Printf,
  body Cy Text. Style = black stroke + stacked 0-blur shadows
  (use filter: drop-shadow on gradient text, not text-shadow).
- :visited can only change COLOR (no size change).
- Animation picks (animista.net), build static page FIRST:
  - Avatar: swirl-in-fwd. "Welcome to": tracking-in-expand, then
    "Slow Loris Designs": tracking-in-contract (same for "Hi there,
    I'm Loris!" + "and this is my own little slice...").
    tracking = letter-spacing, so it only works on REAL text.
  - About photo: bounce-in-fwd. About body: fade-in-top.
  - Nav lorises (hover): shake-bottom + grow (use `scale` property,
    not transform, so it doesn't fight the shake).
  - Card images (hover): shadow-pop (as a transition).
  - IF TIME: cards flip on scroll. Services vert→hor→vert,
    Projects hor→vert→hor. Showing the blank card back first
    needs 2 faces + backface-visibility.
  - Scroll-triggered ones (about, cards) = animation-timeline:
    view() inside @supports so unsupported browsers just show it.
  - All of it off in prefers-reduced-motion.
- Stills for reduced motion: user has loris stills (close + far).
- REFLECTION NOTES (user asked me to keep these for reflection.html):
  - Hero h1 rewritten to offer + who; "Welcome To Slow Loris
    Designs" moved to the header as a mark.
  - Body font changed to Cy Text (all-caps Rama Gothic was hard to
    read in long paragraphs).
  - HAPPY ACCIDENT: a bug (text gradient replaced the panel fill)
    showed a smoky, blur-only panel look that the user liked more
    than the blue mockup panels, so they switched all panels to it
    (--panel-1/2 changed to near-black, low opacity).
  - Arrows are low quality on purpose (90s web look).
  - Dropped the pill backgrounds behind the section labels
    (Services, Projects...): "they made me want to snap my
    keyboard" (user's words, 12-14). The outlined text reads fine
    on its own, and it's one less shape competing with the panels.
- REMIND near the end: favicon (user's last priority).
- REMIND: update the user's CSS starter template (cheat sheet)
  with these 3 changes:
  1. `html { scroll-behavior: smooth; }` (template had it on
     `body`, where it does nothing).
  2. Media queries mobile-first: `@media (min-width: 40em)` then
     `@media (min-width: 64em)` (template used max-width 1024px /
     640px = desktop-first).
  3. `@media (prefers-reduced-motion: reduce)` at the very bottom
     with `html { scroll-behavior: auto; }` (all animations get
     turned off here too).
  4. Label each query's section header with its screen size
     (e.g. `/* ===== TABLET (40em) ===== */`, `/* ===== DESKTOP
     (64em) ===== */`) so it's obvious when you're inside one
     (user's idea, 12-15).
- Figma frame is 3178 wide but treated as 1200: Figma value ÷ 2.65
  = real px, ÷ 16 = em.
- TEXT STYLE RECIPE (worked perfectly on .sherbert-bold-pop):
  gradient = background-image + background-clip: text + color:
  transparent. Figma "border" = text stroke → 4 hard drop-shadows
  (±0.06em x/y). Figma text-shadow → filter: drop-shadow chain
  (space-separated, 0 blur); offsets are CUMULATIVE, so write the
  difference between steps (9,16,30 → 9,7,14), then ÷2.65 → px →
  em of the element's own font-size. Mobile size ~60%, desktop
  size in the 64em query.

**⭐ START HERE next session (FIELD GUIDE) (user asked for these reminders):**
1. FIGMA: re-export the section backgrounds (k-section-bg.png +
   s-section-bg.png) WITHOUT the baked-in border. Why: with
   background-size 100% 100% the border stretches with the box,
   so on long boxes (Maps) it gets ~75px thick and text runs
   over it. While in Figma, also fix the title bar/box widths
   (item 3 below).
2. CSS: add a real `border` on `details > div` (em width, use
   var(--glow) or a per-side color so it stays themed).
3. HTML: fix the ul/li nesting in Maps (and check other sections).
   Nested <ul> must go INSIDE the <li>, before its </li>:
   <li>Backwater Swamp <ul><li>...</li></ul></li>
   (User always gets these flipped; walk through it.)
4. Optional: split Maps into one <div> per <h4> (drop the <br>).
5. FIX MOBILE NAV (cause FOUND 11-30): extra `}` on style.css
   line ~393 (right after the desktop `.sidebar nav` rule) closes
   the 64em @media early, so ul block / img 70% / killer-select /
   margin-left leak onto phones, and the 120em query gets dropped.
   Fix = delete that one `}`. Then Ctrl+Shift+R and check phone,
   iPad, desktop in Ctrl+Shift+M. (Teacher saw this in class.)

Done in class 11-30 (desktop): .tips icons inline; details
name="trapper" accordion; desktop nav pill sized in vh (width
15vh, bottom 5vh, left 4.5em) so it stays below Trapper's face;
`details li` → `details > div li` so the flyout isn't spaced;
.killer-select li + li negative margin-top. Check that
`details p,` stray comma got fixed and div li values went back
to 1.5 / 0.5em.

Half-done / next:
1. Mobile flyout tiny: fix written in field-guide/mobile-nav-fix.md
   (not applied yet).
2. alt=" " (space) on tips icons → alt="" (lines ~203/232/274).
3. Title bar vs box widths: re-export both with no side transparency.
4. Video frame (showcase-border.png) over videos.
5. Home pages: wrap h4+p in <div>, real content, then unlock links.
6. Tidy: merge duplicate `section summary h3` rules; Shift+Alt+F;
   delete trapper-css-rundown.md / mobile-nav-fix.md when done.

Decisions / notes:
- Cocogoose font: images ONLY (license forbids sharing the font
  file). Never put the font file in the repo.
- Nav slots are ordered by JOB, not by side: 1 = this side's home,
  2 = advanced/killer select, 3 = other side, 4 = exit to index.
  (Survivor slot 3 → killer-home.html TEMP; later
  survivor-killer-counter.html.)
- Unfinished pages: no href + baked-in "-locked" image + "(coming
  soon)" in alt. Don't make a page file until it has content.
- Flat file names with prefixes (killer-*, survivor-*), no page
  subfolders yet.
- Images: content = HTML <img> with alt; decoration = CSS
  background. Icon next to visible text = alt="".
- VS Code preview can't play mp4: test videos in a real browser.
- Teacher OK'd: landing page as index.html, smaller icon nav.
- <pre><code> requirement is probably a leftover; confirm with
  teacher or use it for stats.
- Still to confirm with teacher: <details>/<summary> and <video>.
- Case study ideas: nav ordered by function; CSS drop-shadow
  instead of baked shadows; killer select hub page; nested page
  folders once there are 15+ pages.

Cheat sheet (user asked me to keep this; give a rundown at the
end of each session and add new items):
- Ctrl+H: find & replace (one or all)
- Ctrl+Shift+H: find & replace across ALL FILES in the project.
  Example: "Last updated" date on every page's footer → search
  `December 13th, 2026` → replace with the new date → Replace All.
  Do it twice: once for the visible date, once for the
  `datetime="2026-12-13"` value. (A footer written once for every
  page needs JS or templates/WordPress later.)
- Shift+Alt+F: format file / fix indents
- "Am I inside a media query?" → turn on Sticky Scroll (Ctrl+,
  → search "sticky scroll"): the `@media … {` line stays pinned
  at the top while you're inside it. The breadcrumbs bar above
  the code also shows `portfolio.css › @media … › .rule`.
- Ctrl+, : settings
- Esc: dismiss a suggestion
- Type a tag, then Enter right away: cursor lands between open
  and close tags
- Ctrl+Shift+M (Firefox): Responsive Design Mode (phone sizes)
- Ctrl+F with the `{` (e.g. `section summary {`) jumps to the exact
  rule
- Ctrl+Shift+R (or Ctrl+F5): forced browser refresh, skips the
  cache (do this first when a CSS change "didn't work")
- animista.net: preview CSS animations and copy their keyframe
  code (you can delete the -webkit- duplicate lines)
- animate.style: demo page of named animations
- F2: rename the selected file
- Right-click → Inspect, hover an element: yellow = margin, purple
  = padding, blue = content. Mystery gap? Inspect it. Yellow ABOVE
  an element = its own top margin (often a browser default; keep
  `* { margin: 0; }` at the top of the CSS, reset.css only removes
  BOTTOM margins).
- Win + . : emoji picker (also has a kaomoji tab)
- CLASSES + INHERITANCE (user asked for this section):
  - Base + modifier: put BOTH names in ONE class="" separated by
    a space: `<h2 class="panel panel-label">`. The modifier holds
    ONLY the differences; write it AFTER the base in the CSS so it
    wins.
  - Only TEXT properties inherit from parents (color, font-*,
    line-height, letter-spacing, text-transform). BOX properties
    don't (background, border, border-radius, padding, margin), so
    a child needs its own class to get its own box.
  - A class beats an element selector (`.x` beats `h2`) no matter
    the order. To beat a class, combine: `header.panel` (no space =
    "a header WITH the panel class") beats `.panel`.
  - Flex squishes what it CAN: a `white-space: nowrap` neighbor
    won't shrink, so an img gets squeezed. `flex-shrink: 0` = "don't
    squish me".
- TEXT ON AN ABSOLUTE IMAGE BOX (e.g. "...Or Whatever" on the moon):
  - The box gets `position: absolute` (+ the image as a background).
  - Wrap the words in a `<span class="...-text">` and style/rotate
    the SPAN, so the image and the text can be adjusted separately.
  - The inner text does NOT need absolute: flex on the box
    (align-items + justify-content) centers it. Nudge it with
    padding on the box.
  - Absolute = "pull this out of the flow and pin it". Only the
    thing being pinned needs it.
  - Bonus: `rotate` doesn't work on a plain inline span, but a
    child of a flex box acts like a block, so it works there.
- READING SELECTORS (spaces matter!):
  | Selector | Means |
  |---|---|
  | `h1.name` (NO space) | an h1 that HAS the class name |
  | `h1 .name` (space) | something with class name INSIDE an h1 |
  | `#reflection header` | a header INSIDE #reflection |
  | `li > span` | a span DIRECTLY inside an li (child only) |
  Read right to left: the LAST part is what gets styled; the rest
  says where it lives. Size not changing? List every rule that
  sets that property on the element (check its classes too, like
  `.large`), then see which is stronger, or later in the file.
  Media queries sit at the END, so they win ties on desktop.
- IDs are ONE per page. To style just one page, put a class on
  its body (`<body class="reflection-page">`) and start the
  selector with it (`.reflection-page h1.name`).
- MULTI-PAGE CSS: shared.css + page sheets.
  - shared.css = the BASE, written once: variables, fonts, base
    rules, .panel, text styles (e.g. .rainbow-bright-pop).
  - page sheet (reflection.css) = only that page's DIFFERENCES
    (size, spacing, position), e.g.
    `.reflection-page .rainbow-bright-pop { font-size: 2em; }`
  - LINK both, never copy: change a color once, every page
    updates. Page sheet goes AFTER shared.css so its tweaks win.
  - Plan: apply this when the class portfolio becomes the real
    portfolio site (after the quarter).
- TEXT-SHADOW vs FILTER DROP-SHADOW:
  - Gradient text needs `filter: drop-shadow()` (spaces, offsets
    STACK, so write step differences). But filter also outlines
    the focus outline + everything the element draws.
  - Solid-color text can use `text-shadow` (commas, offsets from
    the text, so use Figma's numbers directly; first listed = on
    top, so stroke first). Only touches the letters.
- :visited can only change COLORS, and uses the unvisited color's
  opacity. Gradient text (color: transparent) can't show a visited
  change at all, which is why the links are solid colors.
- Focus box = `outline` in `:focus-visible` (style, color,
  outline-offset, border-radius). Never `outline: none` without a
  replacement.
- `:has()` = "the parent THAT HAS ...":
  `.cta-wrap:has(a.cta:hover) { scale: 1.03; }` grows the whole
  group (CTA + loris + moon) when only the link is hovered, so
  layered images stay lined up (no seams).
- LAYERS: z-index only works on positioned elements. Body behind
  (0), panel (1, position: relative), hands in front (2). Don't
  give the wrapper a z-index, or its kids can't split around
  the panel.
- ANIMATION TRICKS (friendship test, 12-15):
  - `animation: name 0.5s 7.5s both;` = lasts 0.5s, WAITS 7.5s,
    stays hidden while waiting (both) and keeps the end look.
  - Glitch OUT = the same keyframe + `reverse`. Write it once.
  - Several animations on one element: comma-separated. They must
    animate DIFFERENT properties (e.g. `top` + `translate`), or the
    later one wins.
  - `.friendship[open] .x { animation… }` starts the clock when
    the details box opens, not on page load.
  - Swap two texts cleanly: OUT first, then IN starts when OUT ends.
  - Absolute = takes no space. Use it on the thing that should
    float/overlap; keep the tall thing in the flow so it saves room.
- CSS variables can hold ANY value, even a whole shadow list
  (`--link-stroke`).
- CENTERING: `text-align: center` centers text INSIDE a wide box.
  `margin-inline: auto` centers the BOX itself (needs a set width,
  `fit-content`, or a block img). A fit-content box has no spare
  room, so text-align does nothing there.
- GRADIENT TEXT looks "cut short" (missing colors)? The box is
  wider than the text, so the gradient spreads over empty space.
  Fix: `width: fit-content` (+ `margin-inline: auto` to center).
- SPACING: `letter-spacing` = between every letter; `word-spacing`
  = between words only (adds ON TOP of the normal space, start at
  0.05–0.15em).
- LEAKING MARGIN: a child's margin escapes its parent when the
  parent has no padding/border on that side. Mystery gap the
  Inspector doesn't show? Check the LAST child's bottom margin
  (12-14: nav's 6em leaked out of #hero on desktop).
- YOUTUBE EMBED shows "Error 153" when the page is opened as a
  local file (address starts with file:///). Not a bug: test on
  the live site (or Live Server).
- LONELY WORD on the last line of short text (headings, taglines):
  `text-wrap: balance;` evens out the line lengths. Not for long
  paragraphs.
# Portfolio HTML Fixes (from the 12-12 review)

Line numbers changed after formatting, so each item says WHERE instead.
Do ONE batch, check it in the browser, then do the next.

## Batch 1: things that break (do first)
- [ ] Add `</body>` right before `</html>`
- [ ] `<tagline>` isn't real HTML → change both to `<p class="...">`
      ("Be Original, Be You." + "...Or Whatever.")
- [ ] Dreams CTA: `<p class="cta">` → `<a class="cta" href="#contact">`
- [ ] Rename the FILE `nav/servvices.png` → `services.png` (double v)
- [ ] About: one `<p>` per paragraph, delete the `<br>`s and the stray `</p>`
- [ ] Contact info input: `type="email"` → `type="text"`
- [ ] Friendship Test alt: no `<em>` in alt → `alt="Take the Friendship Test"`
- [ ] Footer class `rainbow-bright` → `rainbow-bright-pop` (match the CSS)
- [ ] Then: is the `<figure>` warning gone? If not, paste the exact message

## Batch 2: add the missing pieces
- [ ] Contact `<h2>`
- [ ] Method dropdown: `<label for="method">` + `<select id="method" name="method" required>`
      with options: Choose one (value=""), Email, Phone, Text, Discord
- [ ] Relabel the info field: "Contact info (email, number, or Discord name)"
- [ ] Peeking loris: `<div class="peek">` with 2 imgs (loris-full.png,
      loris-hands.png), both `alt=""`, inside the hero near the CTA
- [ ] Easter egg: `<details class="friendship">` → `<summary>` holds the
      test-static img → `<div class="result">` for the robot
- [ ] Footer: AI statement + LinkedIn

## Batch 3: alts + labels
- [ ] Nav alts: "About Button" → "About" (same for all 6)
- [ ] Nav `aria-label` → "Page sections"
- [ ] Card backs (`showcase-before`): `alt=""` (decoration)
- [ ] Card link images: alt = where it goes ("Preview of my Handmade website")
- [ ] Website showcase: replace PLACEHOLDER alt (+ new thumbnail)

## Batch 4: tidy
- [ ] Standalone `<span>`s → `<p>` (`.sub` lines, "And this is my own
      little slice...", "What about you?...")
- [ ] Delete `<br>` after the About img and the Featured h2
- [ ] Delete `frameborder="0"` from the iframe
- [ ] Footer `datetime="2026-12-12"`
- [ ] Footer `norefferer` → `noreferrer`

## Batch 5: typos
- [ ] h1: One-of-a**-**kind
- [ ] About: "REtro" → "Retro", "your your" → "your"
- [ ] Web design card: "uniquely YOU. I have..." + "and I'm always up"
- [ ] Lore alt: "Uknown" → "Unknown"
- [ ] Field guide card: "related.." → one dot
- [ ] `&` vs `&#38;`: pick one everywhere (`&amp;` is easiest to read)

## CSS class list (before styling)
- [ ] Close the 3 open comments with `*/`: `.sherbert-pop`, `.rainbow-gelato`, `.contact-text`
- [ ] Drop `.rainbow-gelato` from the h2s (the `h2 { }` rule covers them);
      only the About h2 gets a class
- [ ] Decide what `left / mid / right` are for (card position = flexbox,
      no classes needed; text alignment = one class on the `<article>`)
- [ ] `H3` → `h3`
- [ ] `scroll-behavior: smooth` goes on `html`, not `body`
- [ ] Switch the template's `max-width` queries to mobile-first `min-width`

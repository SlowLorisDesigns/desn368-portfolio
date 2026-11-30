# Mobile Nav Fix: killer flyout (machete) is tiny on phones

## Why it happens
- `.sidebar nav img { width: 2.5em; }` (the phone rule) also hits the flyout icons, because they
  are inside the nav too.
- The `.killer-select img { width: 100%; }` fix only exists in the DESKTOP query, so phones
  never get it.

## Fix

### 1. Base CSS (OUTSIDE the media queries): add to the phone `.killer-select` rule
```css
width: 10em;                              /* bigger buttons */
background-color: hsl(0 0% 0% / 0.85);    /* dark panel so it doesn't float over the text */
padding: 0.5em;                           /* room inside the panel */
border-radius: 0.5em;                     /* rounded corners */
```

### 2. Base CSS: add a new rule
```css
.killer-select img {
  width: 100%;   /* fill the panel, on phones too now */
}
```
(You can then delete the same rule from the desktop query, since the base one covers it.)

### 3. Desktop query: add to `.killer-select` if you DON'T want the panel on desktop
```css
background-color: transparent;
padding: 0;
```

## Check
- Ctrl+Shift+M (Firefox Responsive Design Mode) at an iPhone size, then tap the machete.
- The Trapper/Mastermind buttons should be readable on a dark panel above the machete.
- On desktop, the flyout should still open to the right of the pill.

## If something breaks
1. Check the line above for a missing `;` or `}`.
2. Check for a duplicate selector further down. The later rule wins.
3. A media query only overrides what you write again. Anything not rewritten carries over
   from the phone rule.

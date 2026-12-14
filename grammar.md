# The grammar

These rules hold on every site. A brief may choose the palette, the typeface and where the one bold element goes. It may not change what follows. Where a rule and a brief disagree, the brief says so explicitly and says why, or the rule wins.

## 1. Colour: one hue, used where it means something

- The page is white (or the palette's paper) and most of what is on it is ink and grey. Colour appearing is itself a signal.
- Each palette has **one hue** (for Chris, forest green). It marks interaction (links, buttons, focus, active state, selection) and the brand moment. It never tints body text and never becomes chrome.
- The hue may fill a large area **once per page**: a hero block, a footer band, or a feature panel. Not two of them.
- Greys carry hierarchy: ink for what matters, ink-2 for supporting text, ink-3 for metadata. Nothing below WCAG AA (4.5:1) for text, 3:1 for large text and UI edges. `faint` is for disabled and decorative only.
- Ink is a soft black with a cast toward the hue, never `#000` or `#111`. White is white, not a card colour.
- Red, amber and green mean danger, warning and success, muted and only on state. Nothing else is coloured.
- Light only. A dark scheme is a separate design, not an inversion. Do not add `prefers-color-scheme: dark` handling until a dark palette exists in this repo.

## 2. Type carries the personality

- Two families at most, clearly distinct in role: a text face for body and a display face for headings, or one superfamily with text and display cuts. Plus a mono for code and tabular data only.
- Scale (rem at a 16px root): `sm` 0.8125, `base` 1, `md` 1.0625 (body on screens 640px and up), `lg` 1.25, `xl` 1.5, `2xl` 1.875, `3xl` 2.5, `display` clamp(2.75rem, 7vw, 4.25rem). Line heights: body 1.6, headings 1.15, display 1.05.
- Heading weight is 600 or 500, never 700 and above. Tracking is normal below 30px; from 30px up it tightens to -0.01em; display to -0.02em. Never positive tracking.
- Sentence case everywhere. No uppercase anywhere except an acronym. No letter-spaced labels. No eyebrow above a heading.
- Measure: prose runs 60 to 72 characters. Set with `max-width` in `ch` or rem on the text block, not the page.
- A headline is a statement with a verb or a name, not a label. One colour per headline: no single accented word.
- Numbers in running text use the text face. Tabular data and code use the mono with `font-variant-numeric: tabular-nums`.

## 3. Space has a rhythm

- Base 4px. Steps: 4, 8, 12, 16, 24, 32, 48, 64, 96. Nothing in between.
- Within a component 8 to 24. Between components 24 to 32. Between sections 64 on phones, 96 on laptops.
- Gutter 16px on phones, 24px from 640px up. Content column 40rem for prose, 64rem for layouts. Never wider.
- Alignment is left. Centred text is for a single line of display or a short lede under it, never for paragraphs or lists.

## 4. Shape encodes hierarchy

Radius says what kind of thing it is. One radius on everything is the commonest tell.

| Thing | Radius |
|---|---|
| Buttons, inputs, selects, chips | 10px |
| Cards and panels | 16px |
| Sheets, dialogs, popovers | 20px |
| Images and video | 12px |
| Status pills, avatars | full |

Buttons are 40px tall by default, 44 large, 32 small, padded 16px to 20px horizontally. Inputs match the default button.

## 5. Edges say what they mean

- A **border** (1px, `line`) is a boundary at rest: a table cell, a card that is an object. A field or any control whose edge must be perceived uses `line-input`, which reaches 3:1 on paper.
- A **shadow** is height. Only things that float get one: menus, dialogs, toasts, a dragged item. Two layers, soft, tinted with ink not black.
- A **fill** (`surface-2`) is a quiet grouping with no boundary: a code block, an aside, a form section.
- Never a border and a shadow on the same element. Never a shadow on a card at rest. Never a hover shadow.
- A **card** holds a discrete, repeated, comparable object: a project, a product, a screen. Prose is never put in a card. Sections are never cards. Three features in a row are not cards unless they are three objects someone would compare.

## 6. One moment of motion

- One orchestrated entrance per page, on the hero only, 300 to 400ms, ease-out. Everything below the fold is static at load. No scroll-triggered reveals.
- Interaction feedback is 120 to 200ms: colour, border, a 1px press. No lift on hover, no scale, no rotating icons.
- Motion that shows a change the person caused (open, expand, confirm, move) is welcome and should show what changed.
- `prefers-reduced-motion: reduce` turns all of it off.

## 7. Copy is part of the design

- Irish English, plain, first person where Chris speaks, second person to the reader. Short sentences.
- No marketing verbs (elevate, seamlessly, unlock, empower, supercharge). No triplets for rhythm's sake.
- Links say where they go. No arrows, chevrons or "Learn more". No `→` on anything.
- Metadata is a sentence or a short list, not fragments joined with middle dots or dashes.
- Icons only where they carry information a word cannot (a status, a file type). Never an icon beside every heading.

## 8. Floor, not ceiling

Every page, without being asked: works at 390px with no horizontal scroll; visible keyboard focus (2px ring in the hue, 3px offset); AA contrast; `lang="en-IE"`; reduced motion honoured; real `<h1>` to `<h3>` order; images with alt text; print does not break.

## 9. Spend the boldness once

Pick one element to be memorable and let the brief name it: the headline treatment, a single green block, a photograph, the game, a type specimen. Everything around it stays quiet. Before shipping, remove one thing.

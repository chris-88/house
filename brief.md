# Design brief: <project>

Copy this to `docs/design-brief.md` in the project before any UI code is written, and fill in every line. A redesign gets a new brief. The plan is reviewed against the brief before building (step 6), and the shipped page is graded against `tells.md`.

## 1. Subject

- **What it is:** one sentence, concrete (not "a platform").
- **Who reads it, and in what state of mind:** one or two sentences.
- **Its one job:** the thing a reader should be able to do or know after the first screen.
- **The subject's world:** materials, places, vernacular, objects. Where the distinctive choices will come from.

## 2. Identity

- **Whose identity is this?** Chris's own (use `palettes/chris.css`) or the client's (make a palette in `palettes/<client>.css` per `palettes/README.md`).
- **Three words it should feel like, and one it must not.**
- **A real reference that is not a website** (a shopfront, a book, a tool, a material) and what we take from it.

## 3. Palette

Four to six named hex values with roles, and the hue's job on this site. Contrast checked (write the ratios).

| Role | Hex | Ratio on paper |
|---|---|---|
| paper | | |
| ink | | |
| ink-2 | | |
| hue | | |
| hue-deep | | |
| hue-tint | | |

## 4. Type

- **Text face:** and why it fits the subject.
- **Display face (or cut):** and why.
- **Mono (if any data or code):**
- Anything that departs from the grammar's scale or weights, with the reason.

## 5. Layout

- One-sentence layout concept.
- An ASCII wireframe of the first screen at phone width and at laptop width.
- Alignment: left (default) or the exception and why.
- **The one bold element:** what it is, where it sits, what makes it memorable.
- **What stays quiet** so the bold element can work.

## 6. Review against the brief

Before writing code, read the plan above and answer honestly:

- Working from a similar prompt with no brief, would I have landed somewhere like this? If yes, what part is a default and what replaces it?
- Which items of `tells.md` is this plan closest to, and what keeps it clear of them?
- Which grammar rule, if any, this brief bends, and why the subject needs it.

Write what changed as a result.

## 7. Before shipping

- Screenshots at 390 and 1280 graded against the rubric: scores here.
- **Removed before shipping:** the one thing taken away, and why.

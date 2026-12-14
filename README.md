# house

The house design system for Chris Quinn's web surfaces. It is a **grammar**, not a theme: a fixed set of rules for type, space, shape, edges, colour use, motion and copy that every site follows, plus one palette per identity that sits inside those rules.

Version: **1.0.1** (see `CHANGELOG.md`). Consumers copy the files they need and write the version into the header comment of the copy, so drift is visible.

## What is in here

| File | What it is |
|---|---|
| `grammar.md` | The rules. Read this first. Every design decision a site makes that is not in a brief comes from here |
| `tells.md` | The list of generated-page tells we refuse, and the grading rubric used on every screenshot before a page ships |
| `brief.md` | The design brief template. Every new site, and every redesign, fills one in before any code |
| `fonts.md` | The typefaces and how to self-host them |
| `css/house.css` | The grammar as CSS custom properties: type scale, spacing, radii, edges, motion. Palette-agnostic |
| `css/house-shadcn.css` | Maps house tokens onto shadcn/ui's variables for a Tailwind v4 project, overriding its defaults |
| `palettes/chris.css` | The personal palette: white, forest green, soft black and greys. For chrisquinn.ie and Chris's own surfaces |
| `palettes/README.md` | How to make a palette for a client within the grammar |

## Who uses which palette

- **Chris's own surfaces** (chrisquinn.ie, the project pages at `/projects/`, and over time Reeve and Saoi's own pages) share `palettes/chris.css`. They should be recognisable as one person's work.
- **Client sites** (Q3 Interiors, 62 Lower, Phibsboro FC) keep the grammar and get their own palette and typeface, chosen in the brief from the client's subject matter. They should look like the client, not like Chris.

## Adopting it in a repo

The `/house-style` skill does this; by hand:

1. Fill in `brief.md` as `docs/design-brief.md` in the project. Review the plan against the brief before writing code (the brief has the checklist).
2. Copy `css/house.css` into `src/styles/house.css`, and the palette into `src/styles/palette.css`. Write the house version into the header.
3. shadcn projects: copy `css/house-shadcn.css` into `src/styles/` and import the three files from `src/index.css` after `@import "tailwindcss"`, in the order palette, house, shadcn. Remove the oklch neutrals shadcn wrote and its `@fontsource-variable/geist` import.
4. Install the fonts named in `fonts.md` (or the client's) from `@fontsource-variable/*` and import them in `index.css`.
5. Before shipping a page, take screenshots at 390 and 1280 and grade them with `tells.md`. A page ships at zero tells.

## Principles in one breath

Light, white, calm. One hue, used where it means something. Type carries the personality. Edges say what they mean: a border is a boundary, a shadow is height, a fill is a quiet grouping, never two at once. Cards hold objects, not paragraphs. One moment of motion per page. Sentence case, plain Irish English, no decoration that does not carry information. Spend the boldness in one place and keep everything else quiet.

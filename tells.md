# Tells and the rubric

A tell is a default that appears whatever the subject. Each one is legitimate somewhere; together they say "generated". A page ships at **zero tells**. Grade every screenshot (390px and 1280px) against both lists before a PR merges, and write the score in the PR.

## Tells we refuse

Colour and surface

1. Near-black page with one acid green, lime or vermilion accent (chrisquinn.ie before 2026-12-14).
2. Cream page (`#F4F1EA` and friends) with a high-contrast serif and a terracotta or clay accent.
3. Indigo, violet or purple as the primary (the Tailwind and shadcn default).
4. Tinted near-black standing in for black: `#0B0B0B`, `#111`, `#0f172a`.
5. Gradient text, gradient washes, blurred colour blobs, glass panels, grain overlays.
6. Broadsheet layout: hairline rules everywhere, zero radius, dense columns.

Shape and layout

7. The SaaS card kit: content chopped into identical rounded cards, one radius on everything, the same grey shadow under each.
8. Three or four cards in a row, each with an icon, a short title and a blurb.
9. A hero made of a big number, a small label and supporting stats.
10. Bento grids of unequal cards.
11. A border and a shadow on the same element, or a shadow that appears on hover.

Type and labels

12. Inter, Geist, Roboto or system sans by default, with no choice made.
13. A tracked-out ALL CAPS eyebrow label above headings.
14. A single word in a headline given a different colour, weight or italic.
15. Labels built as `WORD — fragment` with a spaced dash, or meta strings joined with `·`.
16. A monospace face used decoratively for small labels, timestamps and "system" chrome.
17. Numbered markers (01, 02, 03) on content that is not a sequence.
18. A muted grey label sitting above every value.

Motion and interaction

19. Fade-and-slide-up on every section as it scrolls into view.
20. Hover lift, hover scale, hover glow, rotating icons.
21. A typing cursor or blinking caret as decoration.

Copy

22. `→` appended to links and buttons.
23. "Learn more", "Get started", "Explore", "Discover".
24. Marketing verbs and triplets ("Build. Break. Ship." is the house's own example).
25. An icon beside every heading or list item.

## The rubric

Score each line 0 (fails), 1 (partly), 2 (yes). A page needs 2 on every line in the first block and at least 1 on every line in the second to ship.

Must

- Zero tells from the list above.
- Palette is the brief's palette and nothing else; the hue appears only where it means something; at most one large filled area.
- Type is the brief's faces, at the grammar's scale and weights; sentence case throughout.
- Radii follow the shape table; edges follow the edge rules; no prose in cards.
- At most one entrance animation; nothing animates on scroll; reduced motion honoured.
- 390px: no horizontal scroll, 16px gutters, tap targets 40px and above.
- Contrast AA on all text; focus ring visible on every interactive element by keyboard.

Should

- Identity: shown the page with the logo hidden, you would know whose it is (Chris's, or the client's).
- One memorable element, named in the brief, and it is the thing you look at first.
- Hierarchy is carried by type and space, not by boxes.
- Copy reads as one person speaking plainly; nothing you would cut on a second read.
- Something was removed before shipping (the brief's "removed" line is filled in).

## How to grade

1. Screenshots at 390 and 1280, full page, in the built app (not a mock).
2. Walk the tells list with the screenshots side by side. Each hit is named in the PR with a fix or an explicit, reasoned exception in the brief.
3. Score the rubric. Write the two scores and any exception into the PR description.
4. The grader is not the builder. The orchestrator grades; the builder fixes.

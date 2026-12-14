# Palettes

A palette is a set of CSS custom properties with fixed names. The grammar (`css/house.css`) and the shadcn mapping (`css/house-shadcn.css`) read only these names, so a site changes identity by swapping the palette file and nothing else.

## The names

| Token | Role |
|---|---|
| `--house-paper` | the page |
| `--house-surface` | a raised panel (dialogs, menus); usually the same as paper |
| `--house-surface-2` | a quiet grouping fill (code, aside, form section) |
| `--house-surface-3` | hover on a surface-2 row, table stripe |
| `--house-ink` | primary text, a soft black cast toward the hue |
| `--house-ink-2` | supporting text |
| `--house-ink-3` | metadata; still AA on paper |
| `--house-faint` | disabled and decorative only (not for text that must be read) |
| `--house-line` | hairline boundary |
| `--house-line-strong` | a boundary that is emphasised but decorative (table head, hover) |
| `--house-line-input` | the border of a field or any control whose edge must be perceived: at least 3:1 on paper and on surface-2 (WCAG 1.4.11) |
| `--house-hue` | the one hue: links, buttons, active, the brand moment |
| `--house-hue-hover` | one step deeper for hover and pressed |
| `--house-hue-deep` | the darkest step: text on tint, filled block background |
| `--house-hue-tint` | a pale wash: selection, active row, the filled block's quiet sibling |
| `--house-hue-tint-2` | a paler wash: the hover of a tint |
| `--house-on-hue` | text on the hue (usually paper) |
| `--house-focus` | the focus ring (usually the hue) |
| `--house-danger`, `--house-warning`, `--house-success` | state only, muted |
| `--house-danger-tint`, `--house-warning-tint`, `--house-success-tint` | the washes behind state text |
| `--house-shadow-ink` | the rgb triplet shadows are tinted with (the ink) |

## Making one for a client

1. Start from the client's subject matter, not from a colour you like. Name the material, place or object the hue comes from in the brief.
2. One hue. Build its five steps (`hue-tint-2`, `hue-tint`, `hue`, `hue-hover`, `hue-deep`). The hue on paper must reach 4.5:1; `hue-deep` on `hue-tint` must reach 7:1.
3. Cast the greys toward the hue by a few units of chroma, so the greys belong to the palette instead of being Tailwind's.
4. `line-input` must reach 3:1 on paper and on surface-2; `line` and `line-strong` are decorative and may sit below it.
5. Ink is never `#000` or neutral `#111`. Check ink on paper (aim for 14:1 or above), ink-2 (7:1), ink-3 (4.5:1 on paper and on surface-2).
6. State colours stay muted and stay out of the brand's hue family (if the hue is red, danger becomes a deep brick and warning carries more of the weight).
7. Run the contrast script in the brief's step 3 and write the ratios in.
8. Save as `palettes/<client>.css` with the same header shape as `chris.css`, and record the choice in the brief and the project's decision card.

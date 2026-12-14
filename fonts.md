# Fonts

## Chris's own surfaces

| Role | Face | Why |
|---|---|---|
| Text | **Red Hat Text** (variable) | A humanist sans with softly rounded terminals. Friendly without being childish, reads well at 15 to 18px, and is not one of the faces every generated page reaches for |
| Display | **Red Hat Display** (variable), weights 500 and 600 | Same voice at headline sizes, slightly tighter and rounder. One superfamily, two cuts, so the identity is consistent and the display still reads as a choice |
| Mono | **JetBrains Mono** (variable) | Already the machine's mono (the ash palette); code and tabular data on the web match the terminal |

Install:

```bash
npm install @fontsource-variable/red-hat-text @fontsource-variable/red-hat-display @fontsource-variable/jetbrains-mono
```

```css
@import '@fontsource-variable/red-hat-text';
@import '@fontsource-variable/red-hat-display';
@import '@fontsource-variable/jetbrains-mono';
```

Then `--house-font-text`, `--house-font-display` and `--house-font-mono` in `house.css` already name them. Set `font-display: swap` is the fontsource default; keep it. Self-host only: no Google Fonts request, no CDN.

Static HTML pages (the `/projects/` chrome, specimen pages) copy the three `woff2` files from `node_modules/@fontsource-variable/*/files/` (the `latin-wght-normal` files) into `public/fonts/` and declare them with `@font-face` in their stylesheet.

## Client sites

Chosen in the brief from the client's subject matter. Rules that hold: two families at most, self-hosted, variable where available, and not Inter, Geist, Roboto, Poppins, Montserrat, Plus Jakarta Sans, DM Sans, Manrope, Instrument Serif or Playfair Display, which read as defaults. Record the choice and its reason in the brief; add the `@font-face` or fontsource imports the same way as above.

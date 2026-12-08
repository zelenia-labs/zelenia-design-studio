# Curated Google Fonts (OFL) Pairing Catalog

All fonts below are available on **Google Fonts under the SIL Open Font License (OFL)**—free for commercial use, self-hosting (WOFF2), public repositories, and client handoff. Zero banned AI defaults (`Inter`, `Roboto`, `Poppins`, `Montserrat`, `Open Sans`, `Lato`, `Space Grotesk`, `DM Sans/Serif`, `Playfair Display`, `Cormorant Garamond`, `Fraunces`, `Archivo`, `IBM Plex`).

> Always pair every selected font with `font-size-adjust: from-font`, metric-calibrated `@font-face` fallbacks (`size-adjust`, `ascent-override`, `descent-override`, `font-display: swap`), and a final generic family (`sans-serif`, `serif`, or `monospace`).

## Mood Index

| Project Feeling | Recommended Pairings |
| :--- | :--- |
| Warm, handmade, editorial, human | `01`, `02`, `11` |
| Calm, refined, quiet luxury | `03`, `08`, `15` |
| Grounded, natural, established | `04`, `08`, `14` |
| Bold, loud, direct, energetic | `05`, `06` |
| Playful, friendly, colorful | `07`, `12` |
| Trusted, classic, institutional | `08`, `04`, `15` |
| Clean, modern, sharp, minimal (incl. Web Apps / PWAs) | `09`, `13`, `14`, `15` |
| Moody, dramatic, romantic, night-time | `10`, `03` |
| Retro, vintage, characterful | `11`, `12`, `02` |
| Maximum legibility (low vision, health, dense UI) | `13`, `14` |

---

## Pairings

### 01. Young Serif + Karla
- **Mood**: Warm, earthy, editorial, craft.
- **Weights**: `Young Serif` 400 (headings), `Karla` 400 / 700 (body & UI).
- **Watch out**: Single weight, no italic. Oldstyle numerals bob up/down—set prices and data in `Karla` with `lining-nums tabular-nums`.

### 02. Corben + Albert Sans
- **Mood**: Warm, approachable, slightly retro.
- **Weights**: `Corben` 700 (headings; 400 for pull quotes), `Albert Sans` 400 / 600 (body).
- **Watch out**: `Corben` 700 is wide—keep headlines to ~6 words to avoid awkward mobile wraps.

### 03. Bodoni Moda + Jost
- **Mood**: Calm, high-contrast luxury, editorial.
- **Weights**: `Bodoni Moda` 500 (`>= 2.5rem` display only), `Jost` 400 / 500 (body).
- **Watch out**: Hairline strokes break below `2rem` or over busy photos. Use flat/clean backgrounds.

### 04. Gloock + Schibsted Grotesk
- **Mood**: Grounded, natural, authoritative.
- **Weights**: `Gloock` 400 (headings), `Schibsted Grotesk` 400 / 600 (body & UI).
- **Watch out**: Single weight. Avoid pairing with pale cream + terracotta (too close to AI default)—use cool, deep, or crisp neutral surfaces.

### 05. Big Shoulders + Libre Franklin
- **Mood**: Bold, athletic, structural, high-impact.
- **Weights**: `Big Shoulders` 800 (`>= 2.25rem` headings only), `Libre Franklin` 400 / 600 (body).
- **Watch out**: Very condensed at small sizes; reserve strictly for display headlines.

### 06. Dela Gothic One + Work Sans
- **Mood**: Loud, expressive, poster-like, street/event.
- **Weights**: `Dela Gothic One` 400 (very short headings, max ~4 words/line), `Work Sans` 400 / 600 (body).
- **Watch out**: Single heavy weight with huge visual footprint.

### 07. DynaPuff + Figtree
- **Mood**: Playful, friendly, consumer/kids/creative.
- **Weights**: `DynaPuff` 500 (headings), `Figtree` 400 / 600 (body).
- **Watch out**: Very informal; unsuitable for finance, legal, or medical UIs. (Alternative extra-bold playful display: `Bagel Fat One` + `Familjen Grotesk`, max 1–2 display words per layout.)

### 08. Libre Caslon Display + Source Sans 3
- **Mood**: Classic, trustworthy, publishing, advisory.
- **Weights**: `Libre Caslon Display` 400 (`>= 2.5rem`), `Source Sans 3` 400 / 600 (body & dense UI).
- **Watch out**: Thin display strokes—never for body copy or low-contrast photo overlays.

### 09. Syne + Rethink Sans
- **Mood**: Modern, avant-garde, design studio, gallery, creative tech.
- **Weights**: `Syne` 700 (headings), `Rethink Sans` 400 / 600 (body).
- **Watch out**: `Syne` changes width drastically across weights (400 narrow vs. 800 wide); lock to a single heading weight.

### 10. Rozha One + Libre Franklin
- **Mood**: Romantic, dramatic, theatrical, after-dark.
- **Weights**: `Rozha One` 400 (`>= 2.25rem`), `Libre Franklin` 400 / 600 (body).
- **Watch out**: High contrast single weight—place on flat color, not textured photography.

### 11. Caprasimo + Rubik
- **Mood**: Retro, warm, friendly character.
- **Weights**: `Caprasimo` 400 (headings), `Rubik` 400 / 600 (body).
- **Watch out**: Cooper-style display is trending—differentiate through unexpected color and layout rhythm.

### 12. Shrikhand + Work Sans
- **Mood**: Vintage, loud, music/culture.
- **Weights**: `Shrikhand` 400 (short phrases only), `Work Sans` 400 / 600 (body).
- **Watch out**: Permanently slanted single weight; limit to a few words per heading.

### 13. Bricolage Grotesque + Atkinson Hyperlegible Next
- **Mood**: Modern, sharp, accessible web apps, PWAs, health, civic, product UI.
- **Weights**: `Bricolage Grotesque` 600 / 700 (headings with distinctive personality), `Atkinson Hyperlegible Next` 400 / 600 (ultra-legible body).
- **Watch out**: `Atkinson` slashes its `0`—set large display prices in `Bricolage Grotesque` if a clean zero is desired.

### 14. Schibsted Grotesk + Public Sans
- **Mood**: Clean, corporate-without-slop, dashboards, SaaS, ops tools, documentation.
- **Weights**: `Schibsted Grotesk` 600 / 700 (headings), `Public Sans` 400 / 500 / 600 (body & dense controls).
- **Watch out**: Neutral by design—pair with deliberate color hierarchy, strong spacing rhythm, and crisp layout structure so it never feels generic.

### 15. Instrument Serif + Hanken Grotesk
- **Mood**: Editorial modern, refined product/portfolio, quiet confidence.
- **Weights**: `Instrument Serif` 400 (regular + italic for selective emphasis), `Hanken Grotesk` 400 / 500 / 600 (body & UI).
- **Watch out**: Use `Instrument Serif` at display sizes (`>= 2rem`) and keep italic emphasis sparse.

---

## Deliberate Monospace Options (Google Fonts OFL)

Use **only** for genuine code blocks, terminal output, financial tickers, hashes, or technical tabular data—never as decorative tiny uppercase badges over headings:
- **`JetBrains Mono`**: Crisp ligatures and tall x-height for code/developer tools.
- **`Azeret Mono`**: Distinctive geometric character for modern technical dashboards and data tables.
- **`Fira Code`**: Clean readability for code snippets and documentation.
- **`Martian Mono`**: Compact neo-grotesque monospace for high-density technical tables (`font-size-adjust: ch-width from-font`).

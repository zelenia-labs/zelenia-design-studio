# Brand Book Preview & 3-Surface Cohesion Smoke Test

Use this optional verification step at the end of `brand-discovery` when launching a new brand or major redesign.

## 1. Single-Page HTML Brand Book (Optional Artifact)

When requested, generate a self-contained static HTML page (previewable locally in a browser) organized by the structural sections agreed in Phase 1:
- **Brand Overview**: 3 feeling words, "What we are NOT", inferred product archetype.
- **Logo & Misuse** (only if a user-approved logo exists): light/dark placement, clearspace, and explicit don'ts.
- **Color Palette**: Swatches with exact HEX, semantic CSS token name, role, and verified WCAG contrast pairings.
- **Typography Specimen**: Real Google Fonts loaded, live scale (`clamp()` sizes, line-heights), numeral specimen (`lining-nums tabular-nums`), and gotchas.
- **Art Direction & Iconography**: Visual mood rules + SVG icon stroke/style examples (zero autonomous emojis).
- **Voice & Do's / Don'ts**: Real copy examples side by side with rejected AI-cliché phrasing.

## 2. 3-Surface Cohesion Smoke Test

To verify that `DESIGN-SYSTEM.md` is complete and unambiguous (no hidden assumptions in chat history):
1. Using **only** the written `DESIGN-SYSTEM.md` + `DESIGN-SYSTEM.core.md`, draft 3 distinct representative surfaces side by side (adapted to the project archetype):
   - **Editorial / Marketing**: Hero section, feature/editorial block, social or presentation slide.
   - **Web App / PWA / Tool**: Primary workspace header + nav, data/action view, empty state or modal dialog.
2. Inspect all 3 side by side and ask:
   - Do all 3 unmistakably belong to the same brand?
   - Did the builder have to guess any color, spacing rhythm, border radius, shadow, or typographic rule?
3. Patch any missing or ambiguous rule directly into `DESIGN-SYSTEM.md` so future agents produce cohesive output on the first pass.

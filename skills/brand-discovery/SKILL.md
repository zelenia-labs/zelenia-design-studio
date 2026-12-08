---
name: brand-discovery
description: >-
  Run multimodal brand discovery, greenfield UI visual identity setup, or redesign
  workshops. Use when starting a new project's visual identity, creating or overhauling
  DESIGN-SYSTEM.md, analyzing mood boards/Figma/reference sites, selecting Google Fonts
  (OFL) pairings, or running a brand cohesion stress test.
---

# Brand Discovery & Redesign Workflow

Turn any combination of designer inputs into a concrete, anti-slop `DESIGN-SYSTEM.md` (single source of truth) without duplicating `brand.md`.

## Rules

- **Infer Archetype Automatically**: Inspect the repository (`package.json`, routes, components, existing `DESIGN-SYSTEM.md`) to infer whether the project is an editorial/portfolio site, marketing site, web app/PWA, or operational tool.
- **Google Fonts (OFL) Only**: Recommend only verified Google Fonts (OFL license) for custom/personalized typography. Never default to banned AI/system fonts (`Inter`, `Roboto`, `Poppins`, `Montserrat`, `Open Sans`, `Lato`, `Arial`, `Helvetica`, `Space Grotesk`, `DM Sans/Serif`, `Playfair Display`, `Cormorant Garamond`, `Fraunces`, `Archivo`, `IBM Plex`, `system-ui`) as primary faces—even in PWAs/apps. For genuine code/tabular blocks, pick a deliberate Google Font monospace.
- **Emojis & Logos**: Never autonomously insert emojis (as UI icons/decor) or invent/place brand logos. Ask the user before introducing either.
- **Existing Repos (Discrepancy Protocol)**: If `DESIGN-SYSTEM.md` or existing styles already exist and conflict with anti-slop guardrails, never overwrite silently. Present each discrepancy to the developer with explicit options: `(A) Register as Approved Exception`, `(B) Migrate to on-brand alternative`, or `(C) Keep as-is`.

## Multimodal Inputs Accepted

Accept whatever direction the user or designer provides—no rigid prerequisite:
- Mood board images (6–10 visuals)
- Reference URLs or screenshots (structural inspiration)
- Figma links, exported frames, or tokens
- Existing brand docs or quick directional comments

## Workflow Phases

Run only the phases needed (full sequence for greenfield; targeted phases for redesigns):

### Phase 1: Context, Structure & Anti-Slop Anchor
1. Inspect the repo to understand product purpose, target users, stack, and existing design files.
2. Confirm (or propose from provided context):
   - **3 personality words** (how it should feel)
   - **What it is NOT** (3 anti-attributes)
3. If the user shared a structural reference ("steal structure, not look"), map out only the **information architecture, section order, and content density**—zero copied colors, fonts, logos, or copy. Confirm outline before visual decisions.

### Phase 2: Visual & Mood Board Extraction
If images, Figma frames, or visual references are provided, analyze:
- Color temperature, saturation, and count
- Contrast ratio and whitespace rhythm
- Texture, surfaces, and shape language (sharp vs. rounded)
- Type character and photography/lighting/cropping style
Deliver:
1. **5 visual commonalities** (signature moves to keep)
2. **3 look-breakers** (what would ruin the aesthetic)
3. **5-role color palette** (HEX + `light-dark()` equivalents): Background, Text, Main Brand, Accent, Supporting. Verify WCAG 2.2 AA contrast (`>= 4.5:1` body, `>= 3:1` headings/UI).

### Phase 3: Typography Selection (Google Fonts OFL)
1. Read [references/google-fonts-catalog.md](./references/google-fonts-catalog.md) for curated Google Fonts (OFL) pairings matched to the project's 3 feeling words (and intentional Google Font monospace options if code/data is present).
2. Propose **3 distinct pairings** (heading with character + legible body font, zero banned defaults). For each, include:
   - Exact Google Fonts names + OFL confirmation + weights to load
   - Why it fits the 3 feeling words and inferred archetype
   - Sample headline + body copy (ban AI clichés: `Elevate`, `Unlock`, `Transform`, `Empower`, `Discover`, `Welcome to`, `Seamless`, `Curated`, `Journey`, `Solutions`, `Game-changing`)
   - Technical notes: `font-size-adjust: from-font` fallback calibration, `lining-nums tabular-nums` needs, and glyph/weight gotchas.
3. Let the user/designer pick one (or provide their own Google Font).

### Phase 4: Visual Assets Direction (Optional)
If imagery or logo exploration is requested:
- Define art direction rules (lighting, cropping, palette HEX alignment, zero baked-in text in generated images, zero generic smiling-at-laptop stock).
- For logos, ask user confirmation before generating or placing any mark; if exploring concepts, present 3–9 distinct directions for review before committing.

### Phase 5: Write `DESIGN-SYSTEM.md` + Optional Brand Book & Cohesion Test
1. Write or update the repository's root `DESIGN-SYSTEM.md` covering: Visual Direction, Typography (Google Fonts OFL + fallback calibration + gotchas), Color Palette Tokens (`light-dark()`), Art Direction & SVG Iconography, Voice & Copy Rules, Component Patterns, and Approved Core Exceptions.
2. If requested (or on major greenfield/redesigns), follow [references/brand-book-template.md](./references/brand-book-template.md) to produce a single-page HTML brand book preview and run the **3-Surface Cohesion Smoke Test** (e.g., website hero, key app/UI screen or card, and social/slide header using only `DESIGN-SYSTEM.md`). If any surface feels off-brand, identify the missing rule and add it to `DESIGN-SYSTEM.md`.
3. Hand off to the `design-critic` skill to audit the resulting system or initial UI implementation.

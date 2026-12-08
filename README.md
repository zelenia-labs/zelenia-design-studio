# Zelenia Design Studio

Reusable, on-demand design workflows for greenfield brand discovery, redesigns, Google Fonts (OFL) typography pairing, and isolated visual design critique. Built to pair with `alejandrocuba/repo-scaffolding-sync` without bloating per-repo always-on context.

## What's Included

- **`skills/brand-discovery/`**: Multimodal onboarding and redesign workflow (accepts mood boards, Figma exports/links, reference screenshots/URLs, or brief notes) that outputs a structured `DESIGN-SYSTEM.md`, optional HTML brand book preview, and 3-surface cohesion smoke test.
  - Includes `references/google-fonts-catalog.md` (100% Google Fonts OFL curated pairings + typographic gotchas) and `references/brand-book-template.md`.
- **`skills/design-critic/`**: Iterative visual QA loop (max 3 rounds) delegating to an isolated critic subagent to catch AI slop and brand drift before handoff.
- **`agents/design-critic.md`**: Read-only visual critic persona (`tools: [read_file]`) that evaluates UI code and visual artifacts without modifying files.

## Cross-Tool Reuse

- **Antigravity**: Place or clone in `~/.gemini/config/plugins/zelenia-design-studio/` (global) or `<repo>/.agents/plugins/zelenia-design-studio/`.
- **Claude Code / Cursor / Codex / Copilot**: Symlink `skills/*` into `~/.agents/skills/` or `.agents/skills/` (follows the open Agent Skills `SKILL.md` standard).

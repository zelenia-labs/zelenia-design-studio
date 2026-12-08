---
name: design-critic
description: >-
  Run an isolated Visual Design Critic Loop on new UI pages, major components,
  landing sections, or redesigns. Spawns the read-only design-critic subagent to
  audit implementation against DESIGN-SYSTEM.md, core anti-slop guardrails, and
  references before handoff. Do NOT use for trivial bugfixes or non-UI changes.
---

# Design Critic Loop

Verify substantial UI work through an **independent, read-only critic** before presenting it to the user or designer.

## When to Trigger

- **Run**: New pages/views, landing heroes, design-system refactors, major new UI components, or redesign passes.
- **Skip**: Minor bugfixes, copy typos, backend/API logic, unit tests, or single-token tweaks.

## Loop Protocol (Max 3 Rounds)

1. **Gather Inputs**:
   - Root `DESIGN-SYSTEM.md` (and `DESIGN-SYSTEM.core.md` if present).
   - Target implementation files (HTML/JSX/Angular templates + CSS/tokens) and any user-provided reference (Figma capture, mood board, screenshot).
   - If the user explicitly asked for a visual capture or provided screenshots, include those paths (do not launch the browser subagent without explicit user consent).
2. **Invoke Isolated Critic**:
   - Delegate to the `design-critic` subagent (`invoke_subagent` with `TypeName: "design-critic"`, `Role: "Visual Design Critic"`), passing the exact file paths and references.
   - The critic **never** edits files; it returns `Verdict`, `AI-Generated Feel Check`, `Must-Fix Issues`, `Discrepancies for Developer`, and `Strengths to Preserve`.
3. **Evaluate & Iterate**:
   - **`PASS`**: Stop loop and report summary to the user.
   - **`NEEDS_DEVELOPER_DECISION`** (existing-repo discrepancy): Pause and present the discrepancy + concrete resolution options (`register approved exception` | `migrate to on-brand alternative` | `keep as-is`) to the developer. Never silently alter established project brand tokens.
   - **`NEEDS_REVISION`**: Apply targeted fixes addressing every item on `Must-Fix Issues` (preserving `Strengths to Preserve`), then re-run the critic.
4. **Hard Stop (Max 3 Rounds)**:
   - After at most **3 rounds**, stop iterating even if items remain. Present the final implementation together with the concise list of unresolved items for human/designer judgment.

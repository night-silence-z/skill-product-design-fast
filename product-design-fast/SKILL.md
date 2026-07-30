---
name: product-design-fast
description: Make small, scoped changes to existing HTML or frontend prototypes with lightweight design validation. Use for routine component, interaction, copy, spacing, or layout iterations when the user wants a quick implementation pass. When both this skill and the full Product Design plugin could match an ordinary existing-prototype iteration, default to this skill. Do not use for pixel-perfect recreation, formal visual acceptance, public delivery, complex responsive work, multi-state design audits, or complete visual QA; use the full Product Design workflow instead. If the user explicitly names a skill, follow that choice.
---

# Product Design Fast

Apply a focused design change to an existing frontend prototype without expanding the task into a full design workflow or exhaustive QA package.

## Workflow

1. Read the project instructions and identify the requested user-visible outcome.
2. Inspect only the affected component, its direct styles, and the nearest relevant tests or callers. Expand scope only when a dependency blocks the requested change.
3. Implement the smallest coherent change. Preserve unrelated layout, behavior, routes, assets, and design-system conventions.
4. Run the narrowest available syntax, type, lint, build, or targeted test check that can catch breakage in the edited surface.
5. If rendered behavior needs verification, perform at most one browser verification round. Exercise the primary path and one highest-risk branch or state.
6. Report the changed files, checks run, and the limits of verification.

## Validation Budget

- Keep syntax or build validation and core behavior verification; do not skip them merely to stay fast.
- Skip browser work when targeted automated checks fully cover the change or no runnable preview exists.
- Treat one browser round as one focused inspection session, not repeated screenshot-and-fix loops.
- Validate the main path plus one critical branch, such as an empty state, open/closed state, validation error, or narrow viewport. Choose the branch most likely to regress.
- Do not generate multiple screenshots, a side-by-side visual report, `design-qa.md`, exhaustive breakpoint captures, or large QA asset sets unless the user explicitly requests them.
- Do not claim pixel fidelity, full responsiveness, formal acceptance, or complete visual QA from this workflow.

## Escalation

Use the full Product Design plugin when the request requires any of the following:

- Pixel-level or source-faithful recreation.
- Formal visual acceptance or a blocking design QA gate.
- Public sharing, publishing, or deployment.
- Complex responsive behavior across several breakpoints.
- Multi-state or multi-step design audits.
- Complete visual QA with comparison artifacts or repeated capture-and-fix loops.

If scope grows into one of these cases, stop the lightweight workflow, explain the reason, and continue with the full workflow only when the request authorizes that scope. Always honor an explicitly named skill over automatic routing.

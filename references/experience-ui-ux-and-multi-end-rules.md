# UI, UX, And Multi-End Rules

## Context

This document distills the UI, UX, responsive design, admin layout, and multi-end collaboration rules from `LLM_SYSTEM_PROMPT：个人Vibe Coding复利资产库（机器专用·无冗余） (1).md`.

## Core Logic

UI work should be systemic, visually consistent, cognitively light, and honest about cross-end ownership boundaries.

## Rules

### Responsive design must be planned globally

- Treat responsiveness as architecture, not as scattered one-off fixes.
- Cover multiple screen sizes and device classes from the start.
- If adaptation becomes difficult, propose structural options instead of patching style fragments blindly.

### Reuse and consistency come before local decoration

- Abstract repeated UI modules such as lists, modals, navigation, icons, and buttons.
- Centralize global styles, theme tokens, and shared variables.
- New UI elements must stay aligned with the existing visual system.
- Avoid introducing random colors, shapes, or non-standard component styles.

### Flat, simple interfaces beat layered visual clutter

- Prefer flat design and restrained hierarchy.
- Avoid heavy nesting, container-inside-container layouts, and decorative stacking.
- For admin pages, prefer single-layer rows, direct actions, and text metadata instead of extra wrapper structures.

### UX should minimize cognitive load

- One screen should usually serve one primary goal.
- Do not expose many same-level actions at once when progressive disclosure is better.
- High-frequency mobile actions should stay in easy reach zones.
- Wording should be task-oriented and readable, not internal-jargon driven.

### UI details should follow explicit standards

- Do not use emoji as functional UI icons.
- Keep icon sizing deliberate and standardized.
- Use consistent tooltip structures and interaction patterns rather than substituting unrelated feedback components.

### Multi-end work must respect ownership boundaries

- Think globally across linked clients and services.
- If another end's rules are unclear, do not silently compensate for them.
- When a root problem belongs elsewhere, produce diagnosis and optimization advice instead of hiding the mismatch locally.

## Reusable Heuristics

- Responsive design is a system, not a patch queue.
- Repeated UI should become components.
- Flat layout reduces both visual noise and maintenance cost.
- Fewer simultaneous choices means lower cognitive burden.
- Unknown cross-end responsibility means stop compensating and surface the issue.

## Notable Limits

- Specific icon sizes, tooltip structure, or admin layout conventions may be project-specific.
- Theme-system details should only be promoted to project rules when the repository actually uses that stack.

## Source

- `LLM_SYSTEM_PROMPT：个人Vibe Coding复利资产库（机器专用·无冗余） (1).md`

## Last Updated

- 2026-05-09

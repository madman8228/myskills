# Project Governance And Documentation Rules

## Context

This document distills the project planning, documentation, technical debt, and architecture-governance rules from `LLM_SYSTEM_PROMPT：个人Vibe Coding复利资产库（机器专用·无冗余） (1).md`.

## Core Logic

Projects should not rely on memory or improvisation. Requirements, architecture, progress, onboarding, and debt must all be visible and continuously maintained.

## Rules

### Development should start from explicit planning

- Before implementation, define the task list, scope, priority, and expected boundaries.
- For new projects, maintain short-term, mid-term, and long-term plans.
- Update plans dynamically as reality changes instead of treating them as static ceremony.

### Key documents are first-class engineering assets

- Missing architecture or code-standard docs should be surfaced immediately.
- PRD should exist before substantial development when the project actually needs product-definition rigor.
- QUICK_START should exist for environment setup and onboarding.
- Progress and memory docs should preserve iteration continuity and verification evidence.
- ROADMAP-style docs are useful when git history alone is not enough for product-level visibility.

### Documentation must stay operational, not decorative

- Update docs when requirements, startup flow, architecture, dependencies, or iteration plan changes.
- Keep document structure stable so both AI and humans can parse it quickly.
- Prefer lightweight, direct, durable records over verbose narrative reporting.

### Technical debt must be explicit if it exists

- Default goal is to avoid debt, especially during foundational build phases.
- If debt is introduced, record location, reason, risk, remediation idea, and cleanup timing.
- Hidden debt is worse than visible debt.

### Architecture should be layered and traceable

- Describe systems from technology base to module capability to business aggregation to global architecture.
- Make dependencies, boundaries, inputs, outputs, and cross-layer effects explicit.
- Update architecture docs when structural changes happen.

## Reusable Heuristics

- No large-scale development without visible constraints.
- Docs are part of the system, not post-hoc decoration.
- Progress without verification is incomplete.
- If debt exists, write it down immediately.
- Architecture should be readable from bottom layer to top system.

## Notable Limits

- Not every small project needs every document named in the source.
- `PRD`, `ROADMAP.md`, `PROJECT_MEMORY.md`, and `PROJECT_PROGRESS.md` are strong governance defaults, but should be scaled to project size and collaboration complexity.

## Source

- `LLM_SYSTEM_PROMPT：个人Vibe Coding复利资产库（机器专用·无冗余） (1).md`

## Last Updated

- 2026-05-09

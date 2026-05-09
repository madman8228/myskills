# Personal Engineering Principles

## Context

This document distills the reusable cross-project engineering principles from `LLM_SYSTEM_PROMPT：个人Vibe Coding复利资产库（机器专用·无冗余） (1).md`.

## Core Logic

The guiding model is: solve the real problem, preserve long-term maintainability, and never trade structural quality for short-term convenience without explicit approval.

## Rules

### Root cause over workaround

- Do not modify code before the root cause is clear.
- Fix the underlying defect instead of masking symptoms.
- Treat workaround branches as exceptions that require explicit approval and risk disclosure.
- If the real fix belongs to another layer or another team, identify that responsibility clearly instead of silently compensating for it.

### System responsibility over local convenience

- Distinguish between `can be handled here` and `should be handled here`.
- Do not let frontend compatibility become an excuse to absorb another layer's responsibility.
- For multi-end systems, avoid patches that hide cross-end inconsistencies.

### Architecture quality over minimal diff

- Prefer clean boundaries, readable structure, and durable abstractions.
- Avoid opportunistic work, temporary shortcut code, and speculative compatibility branches.
- Refactor incorrect structure when needed instead of stacking compensation logic.
- Default stance: avoid technical debt; if debt is unavoidable, record it explicitly with risk and cleanup plan.

### Safe collaboration over autonomous guesswork

- If scope exceeds the request, intent is unclear, or destructive side effects appear, pause and ask.
- Prefer reversible operations and keep rollback paths for risky changes.
- When unsure, read more code first; if still unclear, ask with short concrete options.
- If unfamiliar changes appear, assume another collaborator touched them and avoid arbitrary edits.

### Least privilege and source-first repair

- Use only the minimal permissions and access required.
- When data or generated output is wrong because the source material is wrong, fix the source and regenerate.
- Reject invalid data at contract boundaries instead of tolerating dirty data downstream.

## Reusable Heuristics

- Root cause first, patch last.
- Architecture clarity beats smallest diff.
- Cross-layer responsibility must stay explicit.
- Unclear intent means pause, not improvise.
- If the source is wrong, repair the source rather than decorate the output.

## Notable Limits

- Some rules in the original source are strong preferences, not universal laws.
- OOP-first thinking, document-first governance, and strict zero-debt posture may need adaptation per project type.
- Use these principles as default posture, then narrow them by project reality.

## Source

- `LLM_SYSTEM_PROMPT：个人Vibe Coding复利资产库（机器专用·无冗余） (1).md`

## Last Updated

- 2026-05-09

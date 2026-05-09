# Personal Rules Placement Guide

## Purpose

Use this guide to decide where rules from the personal AI system prompt should live: constitution, project `AGENTS.md`, or global knowledge base.

## Constitution

Put only rules that are:

- stable across almost every project
- short enough to remain high-signal
- behavioral rather than stack-specific
- safe to enforce by default

Typical candidates:

- root cause first
- no hidden workaround without approval
- pause on unclear or destructive actions
- prefer reversible operations
- read more code before guessing
- surface conflicts and choose the safer path
- respect unknown external changes
- least privilege

Recommended file:

- `constitution-personal-core-rules.md`
- `constitution-personal-core-rules-compact.md`

## Project AGENTS.md

Put rules here when they are:

- tied to one repository or one team workflow
- dependent on local file structure or stack
- describing project-specific responsibilities or constraints
- needed constantly while working in that codebase

Typical candidates:

- where styles must live
- whether a backend is read-only
- what docs are mandatory for this repo
- local naming, theme, or component conventions
- cross-end ownership boundaries for this project

## Global Knowledge Base

Put content here when it is:

- valuable across multiple projects
- too long or too detailed for constitution text
- useful as reference, playbook, or reusable experience
- something AI should recall selectively rather than carry constantly

Typical candidates:

- UI and UX heuristics
- project governance practices
- architecture documentation patterns
- technical debt management guidance
- multi-end collaboration lessons
- stack-specific guidance that applies repeatedly but not universally

## Practical Workflow

1. Keep the original source document.
2. Distill reusable material into topic-based `experience-*` documents.
3. Extract the shortest universal rules into a personal constitution.
4. Copy only relevant project-specific slices into each repository's `AGENTS.md`.
5. Revisit the knowledge base when patterns repeat across projects.

## Anti-Patterns

- Do not paste a huge mixed document into constitution text.
- Do not put stack-specific rules into every project by default.
- Do not force heavyweight governance docs on tiny throwaway work unless the project actually benefits.
- Do not let project `AGENTS.md` become a second copy of the whole personal knowledge base.

## Recommended Split For This Source

- Constitution: collaboration safety, root-cause discipline, reversible actions, ambiguity handling.
- Knowledge base: engineering principles, UI/UX rules, multi-end rules, governance and documentation patterns.
- Project `AGENTS.md`: repo-specific style, architecture, backend-boundary, and document requirements.

## Last Updated

- 2026-05-09

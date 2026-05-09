---
name: global-knowledge
description: Use when answering questions or doing work that may benefit from persistent cross-project knowledge, shared rules, playbooks, domain notes, or reusable reference material stored in this skill's references directory.
---

# Global Permanent Knowledge Base

## Overview

Treat this skill as the default shared knowledge base. Before giving a substantive answer, read the documents in `references/` and use them as the first source of truth unless the user or current source artifacts explicitly override them.

## Mandatory Rules

1. Read every document under `references/` before answering.
2. Prioritize the knowledge base before model memory or ad-hoc assumptions.
3. Treat this skill as a default background knowledge source whenever it is available.
4. Apply the knowledge base across all conversations and projects when relevant.

## Workflow

1. Resolve the skill directory.
2. Enumerate every file under `references/`.
3. Read all reference documents before producing a substantive answer, plan, or code change.
4. Extract constraints, conventions, facts, and preferred workflows from those documents.
5. Answer from the knowledge base first, then supplement with repository evidence or fresh research when needed.

## Conflict Handling

- If user instructions conflict with the knowledge base, follow the user and call out the conflict briefly.
- If repository code, local files, or live evidence conflict with the knowledge base, trust the source artifacts and mention the mismatch.
- If reference files conflict with one another, prefer the most specific guidance and then the most recently updated document when that is obvious.
- Do not invent policies or facts that are not present in `references/`.

## Updating Knowledge

When asked to persist knowledge:

- Create or update a focused Markdown file under `references/`.
- Keep one topic per file.
- Prefer durable guidance over task-specific chatter.
- Rewrite or remove stale guidance instead of stacking contradictions.
- Use these headings when helpful: `Context`, `Rules`, `Workflow`, `Examples`, `Last Updated`.

## Reference Layout

- `references/index.md`: directory map and storage conventions
- `references/*.md`: topic-specific knowledge
- Read the full `references/` directory on every invocation of this skill

## Response Behavior

- Start from the stored knowledge base before freeform reasoning.
- Quote or summarize the relevant reference rule before applying it when the answer depends on stored policy.
- If the knowledge base has a gap, answer normally, state the gap, and suggest persisting the new knowledge when appropriate.

---
name: product-context-writer
description: >
  Manage project-level memory files that persist product decisions across AI agent sessions.
  Use when the user asks to "save context", "document decisions", "update memory", or wants
  to ensure session continuity. Also use when reviewing any document meant to guide AI agents
  for quality — memory files, specs, design docs. PROACTIVE: After completing major milestones,
  finishing brainstorming sessions, or making important product decisions — offer to review and
  update memory files so context stays fresh. If the session involved significant decisions or
  direction changes, suggest a memory check before the session ends. Even if the user doesn't
  mention "memory" explicitly — if decisions were made that a future agent would need to know,
  this skill applies.
---

# Product Context Writer

Manage project memory files — the layer that captures product intent, reasoning, and decisions that are invisible in code.

## Core principle

**Code says "how". Documents say "why".**

Before writing anything, ask: "Can a future agent learn this by reading the code?" If yes, it belongs in code, not in a document. If no — that's what needs documenting.

A decision without reasoning is just a rule to follow blindly. A decision with reasoning lets the agent judge edge cases and notice when circumstances have changed.

## Where memory files live

This skill manages **project-level memory** — product decisions, project context, people, glossaries. These files live in the project's memory directory (look for an existing `memory/` folder in the project). This is project knowledge that matters regardless of which person or agent works on it.

## Should this be saved?

Not every decision needs a memory file. Three questions:

1. **Is it visible from code or git history?** Technical implementation, architecture choices that are obvious from reading the codebase — skip. The agent will see these.
2. **Would a future agent break something without knowing this?** Product constraints, business reasoning, audience context, "why we chose X over Y" — save. These are invisible in code.
3. **Is it a personal preference or project knowledge?** Personal ("I prefer tabs") belongs in auto-memory. Project ("reports go via WhatsApp because parents in Kyrgyzstan use mobile") belongs in project memory.

If a decision passes question 2 — save it. Everything else, leave to code and auto-memory.

## Writing memory files

Structure each decision as: **what was decided + why + when.**

**Weak:**
```
Use image+caption format for reports.
```

**Strong:**
```
- 2026-04-06: Report format is image+caption in one WhatsApp message
  -> parents in Kyrgyzstan use mobile WhatsApp; everything visible
  directly in chat means zero friction
```

The strong version lets a future agent understand that if the delivery channel changes, the format decision should be revisited.

**Keep files focused and high-signal.** Every token in a context window competes for attention. One topic per file. The measure of a good memory file is information density — each line carries unique product context that can't be learned from code. Trim what code already says, keep what only humans know.

**Before creating a new file, check what already exists.** Read the memory directory and update an existing file if the topic is already covered. A new file is only warranted for a genuinely new topic. Follow the project's existing naming and directory conventions.

## Updating memory (post-session flow)

After significant moments in a session — milestones completed, product decisions made, brainstorming concluded, direction changes — offer to check and update memory:

1. Read existing memory files for the relevant project
2. Identify decisions from this session that pass the "should this be saved?" filter
3. Check if any existing memory is now stale or contradicted by what happened
4. Propose specific updates to the user — additions, edits, or removals
5. Apply only after user confirms

The goal: memory files stay a living, accurate reflection of current product thinking.

## Reviewing documents

When reviewing any document meant to guide agents (specs, memory files, design docs), evaluate against "code says how, documents say why."

**Look for:**

- **Technical details that belong in code.** Models, field names, endpoints, CSS classes, file paths — these go stale and waste context. The implementation agent will discover them from the codebase.
- **Missing product reasoning.** A decision stated without "why" is fragile. A future agent might change it without understanding the consequence.
- **Stale content.** Decisions about completed work, references to old paths, context that no longer applies. Stale context actively confuses agents.

Missing technical details (Django models, URL routes, file structure) in a product document is expected and correct — the document's job is product intent, the code's job is implementation.

## Self-check

After writing or updating, re-read as an agent in a fresh session:

- Would I understand the product intent from this alone?
- Would I know which decisions are deliberate and why?
- Is there anything here I could learn faster by reading the code?
- Is anything stale or contradicted by recent changes?

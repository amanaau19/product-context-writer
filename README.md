# Product Context Writer

A Claude Code plugin that helps manage project-level memory files — capturing product decisions, reasoning, and context that are invisible in code.

## What it does

**Code says "how". Documents say "why".**

When you make product decisions during a session (audience, pricing, delivery channel, MVP scope), this skill helps persist them in project memory files with proper reasoning. It also reviews existing memory files and other agent-facing documents for quality.

**Key features:**
- Decision filter: saves product decisions, skips technical details visible in code
- Post-session memory updates: checks what decisions should be persisted
- Document review: flags technical details that belong in code, missing reasoning, stale content

## Install

```bash
claude plugin install product-context-writer@<marketplace>
```

Or test locally:

```bash
claude --plugin-dir ./product-context-writer-plugin
```

## Usage

The skill triggers automatically when you:
- Ask to save decisions or update memory
- Finish a brainstorm or meeting and want to capture outcomes
- Ask to review a memory file or spec for quality

You can also invoke it directly:

```
/product-context-writer
```

## How it works

The skill applies three questions before saving anything:

1. **Is it visible from code?** Skip — the agent will see it.
2. **Would a future agent break something without knowing this?** Save it.
3. **Personal preference or project knowledge?** Personal goes to auto-memory, project goes to memory files.

Each saved decision includes: **what was decided + why + when.**

## License

MIT

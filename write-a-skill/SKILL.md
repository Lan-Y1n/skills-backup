---
name: write-a-skill
description: Create new agent skills with proper structure, progressive disclosure, and bundled resources. Use when user wants to create, write, or build a new skill.
---

# Writing Skills

## Process

1. **Gather requirements**: domain/task, concrete use cases, whether deterministic scripts are needed, and any reference materials.
2. **Draft the skill**: concise `SKILL.md` (target `< 100` lines), separate reference files if content exceeds ~100 lines, and utility scripts for deterministic operations.
3. **Review with user**: confirm use-case coverage, gaps, and level of detail.

## Structure

```text
skill-name/
├── SKILL.md           # Main instructions (required, < 100 lines)
├── REFERENCE.md       # Detailed docs (if needed)
├── EXAMPLES.md        # Usage examples (if needed)
└── scripts/           # Deterministic helper scripts (if needed)
```

## `SKILL.md` Template

```md
---
name: skill-name
description: Brief capability summary. Use when [specific triggers].
---

# Skill Name

## Quick start
[Minimal working example]

## Workflows
[Step-by-step checklists]

## Advanced features
See [REFERENCE.md](REFERENCE.md)
```

## Description Requirements

`description` is the **only field surfaced before loading** — it determines whether the agent triggers the skill.

- Max 1024 chars, written in third person.
- Sentence 1: what it does. Sentence 2: `Use when [specific keywords, contexts, file types].`
- **Good**: `Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.`
- **Bad**: `Helps with documents.` (too vague to route)

## Scripts & File Splitting

- **Add scripts** when operations are deterministic (validation, formatting), repeated identically, or need explicit error handling.
- **Split files** (one level deep) when `SKILL.md` exceeds ~100 lines, covers distinct domains, or holds rarely needed advanced detail.

## Review Checklist

- [ ] Description uses third person, max 1024 chars, includes `"Use when..."` triggers
- [ ] `SKILL.md` under 100 lines, references at most one level deep
- [ ] No time-sensitive info; consistent terminology
- [ ] Concrete examples included

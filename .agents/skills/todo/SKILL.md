---
name: todo
description: Add a todo item to TODO.md. Use when user says "todo", "add todo", "/todo", or asks to append a task to TODO.md.
---

# Todo

## Steps

1. Run `grill-me` skill on the requested task. Stop when scope, deliverable, and complexity are clear.
2. Assess complexity:
   - **Low** → 1 checkbox
   - **Medium/High** → 2 levels (parent + subtasks)
   - **Highest** → ask permission before using 3 levels
3. Append to the correct phase section in `TODO.md`. Match existing format exactly.

## Format

Low:
```
- [ ] **<slug>. <Title>** — <one-line scope>
```

2 levels:
```
- [ ] **<slug>. <Title>**
  - [ ] <subtask>
  - [ ] <subtask>
```

3 levels (requires permission):
```
- [ ] **<slug>. <Title>**
  - [ ] <subtask>
    - [ ] <sub-subtask>
```

## Rules

- Slug: one or two short words, kebab-case (e.g. `apo-install`, `chain-order`).
- Every checklist line uses `- [ ] `, including nested levels.
- Bold the `slug. Title` segment. Use em dash for inline scope on low-complexity items.
- Never invent scope. If unclear after grilling, stop and ask.

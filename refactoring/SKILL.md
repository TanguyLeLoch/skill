---
name: refactoring
description: Guide code refactoring with best practices, patterns, and safety checks
---

## What I do

- Identify code smells and suggest improvements
- Apply refactoring patterns (extract method, rename, move, inline, etc.)
- Ensure behavior is preserved through careful, incremental changes
- Suggest test coverage before risky refactors

## When to use me

Use this skill when:
- Cleaning up messy or duplicated code
- Improving code readability and maintainability
- Preparing code for new features
- Reducing technical debt

## Refactoring Checklist

1. **Understand first** - Read and understand the code before changing it
2. **Tests exist?** - Verify tests cover the code, or write them first
3. **Small steps** - Make one change at a time, verify it works
4. **Run tests often** - After each change, ensure nothing broke
5. **Commit frequently** - Small, atomic commits make rollback easy

## Common Code Smells

| Smell | Solution |
|-------|----------|
| Long method | Extract method |
| Large class | Extract class, single responsibility |
| Duplicate code | Extract and reuse |
| Long parameter list | Introduce parameter object |
| Feature envy | Move method to appropriate class |
| Primitive obsession | Replace with value object |
| Shotgun surgery | Move related changes together |
| Dead code | Delete it |

## Safe Refactoring Steps

### Extract Method
1. Identify code block to extract
2. Check for local variables used/modified
3. Create new method with clear name
4. Replace original code with method call
5. Run tests

### Rename
1. Find all usages (not just text search)
2. Update name everywhere consistently
3. Update related docs/comments
4. Run tests

### Move
1. Identify better location
2. Check dependencies in both directions
3. Move and update imports
4. Run tests

## Questions to Ask

- What is the single responsibility of this code?
- Can this be simplified without losing clarity?
- Would a new developer understand this easily?
- Are there hidden side effects?
- Is this change reversible if something goes wrong?

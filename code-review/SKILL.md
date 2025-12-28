---
name: code-review
description: Code review checklist and analysis guidelines
---

## Review Focus Areas

### 1. Standards Compliance
- Does code follow project's AGENTS.md or coding standards?
- Consistent naming conventions?
- Proper error handling?

### 2. Architecture (DDD)
- Is business logic in the right layer?
- Domain logic in entities, not services?
- Proper separation of concerns?

### 3. Performance
- N+1 query problems?
- Missing batch operations (loops vs `findByXxxIn()`)?
- Missing projections for read-only queries?
- Unnecessary data loading?

### 4. Security
- Input validation present?
- Authorization checks on endpoints?
- Sensitive data exposure?
- SQL/NoSQL injection risks?

### 5. Testing
- Tests verify via API, not repositories?
- Edge cases covered?
- Error scenarios tested?

## Output Format

For each issue found, use this format:

```
[SEVERITY] file:line - Issue description
  -> Suggested fix
```

### Severity Levels

| Severity | When to Use |
|----------|-------------|
| CRITICAL | Security issues, data loss risk, production bugs |
| WARNING | Performance issues, maintainability concerns, missing validations |
| SUGGESTION | Style improvements, minor optimizations, nice-to-haves |

## Review Checklist

### Controllers
- [ ] `@RateLimit` on all endpoints?
- [ ] Input validation (`@Valid`, `@NotNull`, etc.)?
- [ ] Proper HTTP status codes?
- [ ] No business logic (delegate to service)?

### Services
- [ ] Orchestration only (no business logic)?
- [ ] Transaction boundaries correct?
- [ ] Batch operations used?

### Domain Entities
- [ ] Business logic encapsulated?
- [ ] Invariants protected?
- [ ] No anemic domain model?

### Repositories
- [ ] `fromDomain()` / `toDomain()` in documents?
- [ ] Batch query methods available?
- [ ] Projections for read-heavy queries?

### Tests
- [ ] Testing via API endpoints?
- [ ] Not directly querying repositories in assertions?
- [ ] Testcontainers for integration tests?

## Questions to Ask

1. Does this follow Rich Domain Model? (logic in entities, not services)
2. Are there batch operations where loops exist?
3. Is `@RateLimit` present on all endpoints?
4. Are tests verifying via API, not repositories?
5. Could this change break existing functionality?
6. Is the change easy to rollback if needed?

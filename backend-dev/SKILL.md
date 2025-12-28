---
name: backend-dev
description: Java/Spring Boot backend development with MongoDB and DDD
---

## Stack

- **Java 21**: records, pattern matching, modern features
- **Spring Boot 3.x**: Spring Data MongoDB, Lombok
- **Testing**: Testcontainers, RestAssured, AssertJ

## Architecture - DDD Layers

```
feature/
├── api/
│   └── FeatureController.java
├── domain/
│   ├── Feature.java (entity with business logic)
│   └── FeatureId.java (value object)
├── service/
│   └── FeatureService.java (orchestration only)
└── repository/
    ├── FeatureRepository.java
    └── FeatureDocument.java
```

## Rich Domain Model

Business logic belongs in entities, NOT services:

```java
// GOOD - logic in entity
public class Order {
    public void cancel() {
        if (this.status == Status.SHIPPED) {
            throw new FunctionalException("Cannot cancel shipped order");
        }
        this.status = Status.CANCELLED;
        this.cancelledAt = Instant.now();
    }
}

// BAD - logic in service
public class OrderService {
    public void cancel(Order order) {
        if (order.getStatus() == Status.SHIPPED) { // Don't do this
            throw new FunctionalException("...");
        }
    }
}
```

## Exception Hierarchy

| Exception | HTTP Status | Use Case |
|-----------|-------------|----------|
| `FunctionalException` | 400 | Business rule violation |
| `NotFoundException` | 404 | Entity not found |
| `TechnicalException` | 500 | System/infra errors |

## Repository Patterns

### Document Mapping
```java
@Document("features")
public class FeatureDocument {
    public static FeatureDocument fromDomain(Feature feature) { ... }
    public Feature toDomain() { ... }
}
```

### Batch Operations (CRITICAL)
```java
// GOOD - batch query
List<User> users = userRepository.findByIdIn(userIds);
userRepository.saveAll(users);

// BAD - N+1 queries
for (String id : userIds) {
    User user = userRepository.findById(id); // N queries!
}
```

## Controller Patterns

```java
@RestController
@RequestMapping("/api/features")
@RequiredArgsConstructor
public class FeatureController {

    @GetMapping("/{id}")
    @RateLimit  // Always add rate limiting
    public FeatureResponse getById(@PathVariable String id) {
        return service.getById(id);
    }
}
```

## Testing Patterns

```java
@SpringBootTest
@Testcontainers
class FeatureIT {
    
    @Test
    void shouldCreateFeature() {
        // Test via API, not repository
        given()
            .body(request)
        .when()
            .post("/api/features")
        .then()
            .statusCode(201)
            .body("name", equalTo("expected"));
        
        // Verify state via API, not repository.findById()
    }
}
```

## Before Finishing Checklist

- [ ] Run `intellij_get_file_problems` with `errorsOnly: false` on changed files
- [ ] Fix all warnings (unused imports, parameters, etc.)
- [ ] Ensure all endpoints have `@RateLimit`
- [ ] Verify batch operations instead of loops
- [ ] Documents have `fromDomain()` / `toDomain()`

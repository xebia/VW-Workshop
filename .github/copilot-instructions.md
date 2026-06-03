This is a Java 21 Vaadin Web App called PersonalFinanceApp.

Include these instructions for Copilot:
- This is a simple local-first Vaadin Web App using Java 21, Spring Boot 3, Spring Data JPA (Hibernate), and SQLite
- Keep all code simple and readable
- Do not add authentication, charts, GitHub Actions, cloud deployment, or advanced reporting
- Use Spring Data JPA directly through a small application service, no custom repository abstraction layer
- Do not add CQRS, event sourcing, Clean Architecture, DDD layers, or mediator patterns
- Use JUnit 5 for tests
- Place models in a `model` package
- Place data access in a `data` package
- Place services in a `service` package
- Use BigDecimal for money amounts
- Prefer async operations using CompletableFuture or Spring @Async where appropriate

---
name: java-best-practices
description: 'Ensure Java/Spring Boot code meets best practices for the solution/project.'
---

# Java / Spring Boot Best Practices

Your task is to ensure Java code in ${selection} meets the best practices specific to this solution/project. This includes:

## Documentation & Structure

- Create comprehensive Javadoc comments for all public classes, interfaces, methods, and fields
- Include `@param`, `@return`, and `@throws` tags in Javadoc
- Follow the established package structure: `{model|data|service|web}.{feature}`
- Keep class files focused on a single responsibility

## Design Patterns & Architecture

- Use constructor injection for all Spring-managed dependencies (avoid field injection with `@Autowired`)
- Prefer `final` fields for injected dependencies to ensure immutability after construction
- Use interface segregation with clear naming conventions; name interfaces after capabilities (e.g., `TransactionRepository`, `BudgetService`)
- Follow the Factory pattern for complex object creation
- Use `record` types (Java 16+) for immutable data carriers and DTOs where appropriate

## Dependency Injection & Services

- Use constructor-based dependency injection — Spring auto-detects single constructors without `@Autowired`
- Register services with appropriate Spring scopes (`@Singleton` default, `@RequestScope`, `@SessionScope`)
- Use Spring's `@Service`, `@Repository`, and `@Component` stereotypes correctly
- Implement service interfaces for testability

## Spring Data JPA

- Use Spring Data JPA repositories directly — do not add custom repository abstraction layers
- Keep query logic in repositories or JPQL `@Query` annotations; keep business logic in services
- Use `Optional<T>` return types for single-entity lookups
- Use `@Transactional` at the service layer for write operations
- Avoid N+1 queries — use `JOIN FETCH` or `@EntityGraph` for eager loading when needed

## Async / Await Patterns

- Use `CompletableFuture<T>` or Spring `@Async` for I/O-bound and long-running operations
- Configure a named `ThreadPoolTaskExecutor` bean; do not rely on `SimpleAsyncTaskExecutor`
- Return `CompletableFuture<T>` from `@Async` methods to enable caller-side composition and error handling
- Use Java 21 virtual threads (`Executors.newVirtualThreadPerTaskExecutor()`) for high-throughput I/O

## Testing Standards

- Use JUnit 5 (`@Test`, `@BeforeEach`, `@AfterEach`, `@ExtendWith`)
- Use Mockito for mocking dependencies (`@Mock`, `@InjectMocks`, `@ExtendWith(MockitoExtension.class)`)
- Use AssertJ for fluent assertions (`assertThat(result).isEqualTo(expected)`)
- Follow the AAA pattern (Arrange, Act, Assert)
- Test both success and failure scenarios
- Use `@SpringBootTest` for integration tests; use plain JUnit + Mockito for unit tests
- Include null and boundary value tests for public methods

## Configuration & Settings

- Use `@ConfigurationProperties` with a record or POJO for strongly-typed configuration
- Bind settings from `application.properties` or `application.yml`
- Validate configuration with Bean Validation annotations (`@NotNull`, `@NotBlank`, `@Min`, etc.) on `@ConfigurationProperties` classes
- Use `@Profile` to separate environment-specific beans

## Money & Financial Values

- Always use `BigDecimal` for monetary amounts — never `double` or `float`
- Set explicit scale and rounding mode: `amount.setScale(2, RoundingMode.HALF_UP)`
- Use `BigDecimal.ZERO`, `BigDecimal.ONE`, etc. instead of `new BigDecimal(0)`
- Store monetary values as `DECIMAL(19,4)` in the database schema

## Error Handling & Logging

- Use SLF4J with Logback (the Spring Boot default) — inject via `LoggerFactory.getLogger(MyClass.class)` or Lombok `@Slf4j`
- Use parameterized log messages: `log.info("Processing order {}", id)` — never string concatenation
- Throw specific, descriptive exceptions; define custom application exceptions extending `RuntimeException`
- Use `@ControllerAdvice` / `@ExceptionHandler` to handle exceptions at the web layer
- Include meaningful context in exception messages

## Performance & Security

- Use Java 21 features where applicable: records, sealed classes, pattern matching, virtual threads
- Validate all external input at system boundaries — use Bean Validation (`@Valid`) on controller method parameters
- Use parameterized JPA queries or Spring Data methods — never concatenate user input into JPQL or SQL strings
- Avoid eager loading of large associations by default — prefer lazy loading and explicit fetch joins
- Close resources with try-with-resources

## Code Quality

- Follow SOLID principles
- Avoid code duplication through base classes, utility classes, and default interface methods
- Use meaningful names that reflect domain concepts
- Keep methods short and focused — a method should do one thing
- Prefer `Optional<T>` over returning `null` from methods
- Use `var` (Java 10+) for local variable type inference when the type is obvious from context

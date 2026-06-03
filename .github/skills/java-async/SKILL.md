---
name: java-async
description: 'Get best practices for Java async programming'
---

# Java Async Programming Best Practices

Your goal is to help me follow best practices for asynchronous programming in Java 21.

## Naming Conventions

- Use descriptive method names that reflect the operation, optionally suffixed with `Async` for clarity when both sync and async variants exist (e.g., `fetchDataAsync()` alongside `fetchData()`)
- Spring `@Async` methods follow the same naming conventions as regular methods

## Return Types

- Return `CompletableFuture<T>` when the method returns a value asynchronously
- Return `CompletableFuture<Void>` when the method performs an action without returning a value
- Use `CompletableFuture<Void>` with Spring `@Async` when no return value is needed
- Avoid returning raw `Future<T>` — prefer `CompletableFuture<T>` for its composition API
- Consider `void` return type only for Spring `@Async` fire-and-forget methods

## Exception Handling

- Use `.exceptionally(ex -> ...)` to handle errors and provide fallback values
- Use `.handle((result, ex) -> ...)` when you need to handle both success and failure in one stage
- Use `.whenComplete((result, ex) -> ...)` for side-effects (e.g., logging) without altering the result
- Avoid swallowing exceptions silently — always log or rethrow
- Wrap checked exceptions inside `CompletionException` or use `CompletableFuture.failedFuture(ex)` when propagating

## Performance

- Use `CompletableFuture.allOf(futures)` for parallel execution of multiple independent tasks (analog of `Task.WhenAll()`)
- Use `CompletableFuture.anyOf(futures)` when only the first completed result matters (analog of `Task.WhenAny()`)
- Provide a custom `Executor` (e.g., a bounded `ThreadPoolExecutor` or Spring's `TaskExecutor`) to `supplyAsync` / `runAsync` instead of relying on the default `ForkJoinPool`
- Use `CancellationToken`-equivalent patterns via `CompletableFuture.cancel(true)` or cooperative checks in long-running tasks
- Prefer Java 21 virtual threads (`Thread.ofVirtual()` or `Executors.newVirtualThreadPerTaskExecutor()`) for I/O-bound work to reduce thread overhead

## Common Pitfalls

- Never call `.get()` or `.join()` on a `CompletableFuture` inside an async pipeline — this blocks the thread and defeats the purpose
- Avoid mixing blocking I/O calls inside `CompletableFuture` chains without an explicit blocking-aware executor
- Do not ignore the returned `CompletableFuture` from an `@Async` method — unhandled exceptions will be silently swallowed
- Always configure a `ThreadPoolTaskExecutor` bean for Spring `@Async` rather than relying on `SimpleAsyncTaskExecutor`
- Avoid `@Async` on `private` methods or calls within the same bean — Spring AOP proxy will not intercept them

## Implementation Patterns

### CompletableFuture Composition

```java
CompletableFuture<Order> future = CompletableFuture
    .supplyAsync(() -> fetchOrder(id), executor)
    .thenApply(order -> enrich(order))
    .thenCompose(order -> saveAsync(order))
    .exceptionally(ex -> {
        log.error("Failed to process order", ex);
        return fallbackOrder();
    });
```

### Running Multiple Tasks in Parallel

```java
CompletableFuture<Account> accountFuture = CompletableFuture.supplyAsync(() -> fetchAccount(id), executor);
CompletableFuture<List<Transaction>> txFuture = CompletableFuture.supplyAsync(() -> fetchTransactions(id), executor);

CompletableFuture.allOf(accountFuture, txFuture).join();

Account account = accountFuture.join();
List<Transaction> transactions = txFuture.join();
```

### Spring @Async

```java
@Service
public class ReportService {

    @Async("taskExecutor")
    public CompletableFuture<Report> generateReportAsync(Long id) {
        Report report = buildReport(id);
        return CompletableFuture.completedFuture(report);
    }
}
```

### Virtual Threads (Java 21)

```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // I/O-bound work runs efficiently on a virtual thread
    return callExternalApi();
}, executor);
```

### Spring @Async Executor Configuration

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.initialize();
        return executor;
    }
}
```

When reviewing Java code, identify these issues and suggest improvements that follow these best practices.

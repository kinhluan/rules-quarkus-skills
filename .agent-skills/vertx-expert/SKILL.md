---
name: vertx-expert
description: Expert knowledge for Eclipse Vert.x, the reactive engine behind Quarkus. Use for deep reactive programming, Event Loop, and non-blocking I/O questions.
version: 1.2.0
keywords: [vertx, reactive, event-loop, non-blocking, java, async]
---

# vertx-expert

> Keyword: vertx | Platforms: gemini,claude,codex

Reactive Foundation Expert Skill - Specialized in the Eclipse Vert.x event-driven ecosystem.

## Core Mandates

- **Don't Block the Event Loop:** Never perform blocking operations (I/O, heavy computation) in an Event Loop thread. Offload with `executeBlocking(Callable)` (Vert.x 5) or, in Quarkus, `@Blocking` / `@RunOnVirtualThread`.
- **Polyglot Design:** Verticles communicate via **Event Bus**, making components decoupled and language-agnostic.
- **Async First:** Use `Future` and `Promise` (composition with `compose`, `map`, `recover`). Vert.x 5 removed the callback (`Handler<AsyncResult<T>>`) variants of async methods; `Handler` remains only for events/streams.
- **Concurrency:** Understand **Verticle** instances and single-threaded concurrency model.

## Vert.x 4 → 5 (Quarkus 3.x LTS uses Vert.x 4.5.x, Quarkus 4.x uses Vert.x 5.x)

| Topic | Vert.x 4 | Vert.x 5 |
|---|---|---|
| Async API | Callback + Future overloads | **Future only**: `client.get(...).onSuccess(...)`, no `(…, ar -> {})` overloads |
| Blocking code | `executeBlocking(Handler<Promise<T>>)` | `executeBlocking(Callable<T>)` returning `Future<T>` |
| Verticles | `AbstractVerticle` with `start(Promise<Void>)` | `VerticleBase` with `Future<?> start()` (`AbstractVerticle` still works); `Deployable` for lambdas |
| Futures | `CompositeFuture.all(...)` | `Future.all(...)`, `Future.any(...)`, `Future.join(...)` |
| Gone | `vertx-rx-java2`, Vert.x Sync, Service Factories, some legacy clients | use Mutiny bindings (`io.smallrye.reactive:smallrye-mutiny-vertx-*`) or RxJava 3 |

```java
// Vert.x 5 style
vertx.executeBlocking(() -> legacyDao.load(id))        // Callable, returns Future<T>
     .compose(entity -> webClient.post(8080, "svc", "/x").sendJson(entity))
     .onSuccess(resp -> log.info("status {}", resp.statusCode()))
     .onFailure(err -> log.error("failed", err));

public class MyVerticle extends VerticleBase {
    @Override
    public Future<?> start() {
        return vertx.createHttpServer().requestHandler(req -> req.response().end("ok")).listen(8080);
    }
}
```

In Quarkus, keep the Vert.x version from the Quarkus BOM. Pinning Vert.x 4 artifacts under Quarkus 4 (or 5 under 3.x) breaks augmentation and runtime.

## Reactive Vert.x Components

- **Vert.x Web:** Building high-performance, non-blocking HTTP APIs.
- **Event Bus:** Distributed messaging system for horizontal scaling.
- **Reactive Clients:** Using MySQL, PostgreSQL, Redis, and Kafka clients without blocking threads.
- **Context API:** Managing and propagating thread-local storage in an asynchronous environment.

## Vert.x + Quarkus Integration

- **Reactive Engine:** Understanding how Quarkus uses Vert.x as its underlying I/O engine.
- **Custom Verticles in Quarkus:** Registering and deploying Verticles within the Quarkus lifecycle.
- **Vert.x Mutiny:** Leveraging SmallRye Mutiny (`Uni`, `Multi`) over standard Vert.x Futures.

## Advanced Patterns

- **Circuit Breaker:** Handling service failures gracefully in a distributed system.
- **Service Discovery:** Finding and consuming services in a reactive manner.
- **Clustering:** Using Hazelcast or Infinispan to cluster the Event Bus.

## Expert Tips

- Monitor the Event Loop using `BlockedThreadChecker` log warnings.
- Prefer `Vert.x Web Client` over legacy `RestTemplate` or blocking clients.
- Upgrading to Vert.x 5: grep for `AsyncResult` lambdas and `executeBlocking(promise ->` first; they are the bulk of the migration.
- Use `Vertx.currentContext()` for low-level async state management.

## 🌐 Reactive Knowledge Sources

> **Directive:** If you encounter blocked thread warnings or need to implement complex event-driven flows, use `web_fetch` on these official guides.

- **Don't Block!:** [Blocking Code in Vert.x Guide](https://vertx.io/docs/guide-for-java-devs/#_blocking_code) - Essential reading for performance.
- **Event Bus Patterns:** [Vert.x Distributed Event Bus](https://vertx.io/docs/vertx-core/java/#_the_event_bus) - Messaging and scaling.
- **Reactive SQL:** [Vert.x Reactive SQL Clients](https://vertx.io/docs/vertx-mysql-client/java/) - Non-blocking database access.
- **Vert.x + Mutiny:** [SmallRye Mutiny for Vert.x](https://smallrye.io/smallrye-mutiny/latest/guides/vertx/) - Reactive patterns for Quarkus.

## References

- [Vert.x 5 Migration Guide](https://vertx.io/docs/guides/vertx-5-migration-guide/)

- [Eclipse Vert.x Official Website](https://vertx.io/)
- [Vert.x Web Documentation](https://vertx.io/docs/vertx-web/java/)
- [SmallRye Mutiny Documentation](https://smallrye.io/smallrye-mutiny/)

## Skill Interoperability

The **vertx-expert** 🌀 skill serves as the reactive engine for:
- **quarkus-expert** ⚡: Quarkus is built on top of Vert.x for non-blocking I/O and high performance.
It depends on **java-expert** ☕ for language-level reactive features.

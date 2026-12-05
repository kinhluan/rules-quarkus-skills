---
name: quarkus-expert
description: High-performance Quarkus framework expertise covering reactive patterns, CDI, build-time augmentation, and cloud-native development. Use for general Quarkus questions.
version: 1.2.0
keywords: [quarkus, java, cloud-native, microservices, reactive, cdi]
---

# quarkus-expert

> Keyword: quarkus | Platforms: gemini,claude,codex

High-Performance Quarkus Framework Expert Skill - Deep production-grade knowledge of the Quarkus ecosystem.

## Core Mandates

- **Build-Time First:** Move processing to augmentation phase, minimize runtime classpath scanning
- **Java 21+ Excellence:** Java 21 or 25 (both LTS). Leverage Virtual Threads (`@RunOnVirtualThread`) for blocking operations
- **Reactive Discipline:** Use Mutiny (`Uni`, `Multi`) for non-blocking I/O
- **Dependency Discipline:** Always use Quarkus BOM for version management
- **Constructor Injection:** Mandate constructor injection over field injection

## Version Landscape (check before answering)

| | Quarkus 3.x LTS (e.g. 3.40) | Quarkus 4.x |
|---|---|---|
| Vert.x | 4.5.x | **5.x** (Future-only API, see vertx-expert) |
| CDI API | `jakarta.enterprise:jakarta.enterprise.cdi-api` 4.1 | **`jakarta.cdi:jakarta.cdi-api` 5.0** (new coordinates) |
| Mutiny | 3.x on recent 3.x releases (2.x on 3.20 and 3.27 LTS) | 3.x |
| JUnit | Jupiter 6 on recent 3.x releases (5 on 3.20 and 3.27 LTS) | Jupiter 6 |
| Test artifacts | `quarkus-junit`, `quarkus-junit-mockito` (renamed from `quarkus-junit5*` in 3.31) | same |
| Extension runtime wiring | `@Record` + recorders | `ServiceRegistrar` services (recorders being migrated) |

Ask which line the user is on when it matters; default to the current LTS. Always align every Quarkus,
Vert.x, Jandex and Quarkiverse version with the BOM of that release (`quarkus-bom` / platform BOM).

Naming reminders: the REST stack is `quarkus-rest` / `quarkus-rest-client` (formerly "RESTEasy Reactive",
renamed in 3.9); `quarkus-resteasy` is the legacy classic stack. Native packaging is
`quarkus.native.enabled=true` (not `quarkus.package.type=native`).

## Architectural Patterns

### Persistence Strategy
- **Imperative:** Hibernate ORM with Panache (Active Record or Repository pattern)
- **Reactive:** Reactive SQL Clients (MySQL, PostgreSQL, Oracle)
- **Dev Services:** Zero-config databases and brokers during development

### Cloud-Native Observability
- **OpenTelemetry (OTel):** Standard for tracing and metrics
- **Health Checks:** Implement `Liveness` and `Readiness` probes using MicroProfile Health

### Security Architecture
- Use Proactive Authentication and RBAC with `@RolesAllowed`
- Prefer OIDC/JWT for stateless microservices

## Testing

- **Integration Testing:** Use `@QuarkusTest` for full-stack tests
- **Mocking:** Utilize `@InjectMock` and `@InjectSpy`
- **Parity:** Use Testcontainers via Dev Services

## Extension Development

- **Build-Time (Deployment):** Write `BuildStep` methods for bean registration, bytecode generation
- **Runtime Init:** Differentiate between `STATIC_INIT` and `RUNTIME_INIT`
- **Recorders → Services (Quarkus 4 / main):** `@Record`/`@Recorder` is being replaced by the typed
  `ServiceRegistrar` model. Services declare dependencies explicitly (`require()`, `after()`, `before()`)
  instead of relying on build step order:

```java
@BuildStep
ServiceStartBuildItem setup(ServiceRegistrar reg, SomeBuildItem item) {
    String value = item.getValue();            // capture build-time values before the lambda
    reg.forService("io.quarkus.my-feature.setup")
       .require(BeanContainer.class)          // was: recorder.method(beanContainer.getValue())
       .onStart(ctx -> MyRuntimeSupport.initialize(value));
    return new ServiceStartBuildItem("my-feature");
}
```

  `BUILD_TIME` `@ConfigMapping` cannot be a service: read the values in the build step. Converted and
  unconverted extensions can coexist (`afterBuildItem()` bridges to recorder output, but is deprecated).
  See the upstream guide `recorders-to-services-migration.adoc`.

## Troubleshooting

- **ClassLoader Leaks:** Monitor custom dynamic class loading
- **ContextNotActiveException:** Ensure CDI contexts propagate correctly with Mutiny
- **Native Image Failures:** Analyze reports and provide `reflection-config.json`

## 🌐 Knowledge Sources & Deep Dives

> **Directive:** Use `web_fetch` to read specific guides if the user's question involves a particular extension (e.g., Hibernate, Kafka, OIDC).

- **Mutiny Mastery:** [SmallRye Mutiny Documentation](https://smallrye.io/smallrye-mutiny/latest/guides/) - Core reactive patterns.
- **Persistence Guide:** [Hibernate ORM with Panache](https://quarkus.io/guides/hibernate-orm-panache) - Data access patterns.
- **Messaging:** [Apache Kafka with Quarkus](https://quarkus.io/guides/kafka) - Event-driven architecture.
- **CDI/Arc:** [Contexts and Dependency Injection in Quarkus](https://quarkus.io/guides/cdi-reference) - Bean lifecycle and injection.
- **Virtual Threads:** [Quarkus and Virtual Threads](https://quarkus.io/guides/virtual-threads) - Blocking I/O optimization.
- **Migration Guides:** [Quarkus Migration Guides (wiki)](https://github.com/quarkusio/quarkus/wiki/Migration-Guides) - Read the one for each version you cross.
- **Recorders → Services:** [recorders-to-services-migration.adoc](https://github.com/quarkusio/quarkus/blob/main/docs/src/main/asciidoc/recorders-to-services-migration.adoc) - Extension authors on Quarkus 4.

## References

- [Quarkus Official Documentation](https://quarkus.io/guides/)
- [Quarkus GitHub Repository](https://github.com/quarkusio/quarkus)
- [Mutiny Javadoc](https://smallrye.io/smallrye-mutiny/latest/apidocs/)

## Skill Interoperability

The **quarkus-expert** ⚡ skill is a comprehensive framework built on:
- **java-expert** ☕: Core language and JVM features.
- **vertx-expert** 🌀: Reactive engine for non-blocking operations.
- **graalvm-expert** 🚀: Native Image generation and AOT optimization.
- **quarkus-testing**, **quarkus-native**, **quarkus-debug**, **microprofile-expert**: specialised depth.
- **rules-quarkus** 🔧: building Quarkus apps with Bazel.

# Agent Guidelines for rules-quarkus-skills

> Instructions for AI agents working with the `rules-quarkus-skills` ecosystem.

---

## Project Overview

This repository contains **18 expert skills** for modern Java development with Quarkus and Bazel, organized in a 3-layer architecture:

```
Layer 4 (Deployment):     bazel-monorepo 🗂 | bazel-oci 📦 | bazel-k8s ☸️
Layer 3 (Integration):    rules-quarkus 🔧
Layer 2 (Framework/Runtime): vertx 🌀 | quarkus ⚡ | quarkus-debug 🔍 | quarkus-testing 🧪 | quarkus-native 🧊 | microprofile 📜 | graalvm 🚀
Layer 1 (Foundation):     java ☕ | maven 📦 | gradle 🐘 | bazel 🏗 | refactoring 🛠 | code-author ✍️ | code-reviewer 🔍
```

**Primary Goal:** Bridge the gap between Quarkus's dynamic build-time augmentation and Bazel's hermetic model.

---

## Upstream Sources of Truth

Before stating a version, attribute, API or "supported" claim in a skill, verify it upstream:

| Repository | Check |
|------------|-------|
| [kinhluan/rules_quarkus](https://github.com/kinhluan/rules_quarkus) | `e2e/consumer/` (canonical user setup), `quarkus/quarkus.bzl` (macro attributes), README *Status* table, `CHANGELOG.md` |
| [quarkusio/quarkus](https://github.com/quarkusio/quarkus) | `bom/application/pom.xml` at the release tag (dependency versions), `docs/src/main/asciidoc/` (guides), wiki Migration Guides |

If a skill and upstream disagree, upstream is right: fix the skill. Never invent rules_quarkus attributes
or targets; if upstream doesn't have it, the skill must say it is unsupported.

---

## Skill Activation Rules

### When to Use Each Skill

| Context | Primary Skill | Secondary Skills |
|---------|---------------|------------------|
| Java language, Virtual Threads, Records | `@java` | — |
| Maven POM, dependencies, BOMs | `@maven` | — |
| Gradle build, Kotlin DSL, migration | `@gradle` | — |
| Bazel rules, Starlark, hermetic builds | `@bazel` | — |
| Reactive programming, Event Loop | `@vertx` | `@java` |
| Native Image, AOT, reflection config | `@graalvm` | `@java` |
| Quarkus framework, CDI, REST | `@quarkus` | `@java`, `@vertx`, `@graalvm` |
| Quarkus testing, mocks, Dev Services | `@quarkus-test` | `@quarkus` |
| Quarkus native builds | `@quarkus-native` | `@graalvm`, `@quarkus` |
| MicroProfile APIs (Config, Health, FT, JWT) | `@microprofile` | `@quarkus` |
| Quarkus + Bazel integration, BUILD files | `@rules-quarkus` | `@bazel`, `@quarkus`, `@maven`/`@gradle` |
| Monorepo layout, shared macros | `@monorepo` | `@bazel`, `@rules-quarkus` |
| Container images / Kubernetes | `@oci` / `@k8s` | `@rules-quarkus` |

### Multi-Skill Activation Patterns

```
@quarkus @graalvm   Native build fails with reflection error
@rules-quarkus @maven   Migrate Maven project to Bazel
@vertx @java   Event Loop blocked by synchronous code
@rules-quarkus @gradle   Migrate Gradle project to Bazel
```

---

## Coding Standards

### Language
- All technical content in **English**
- Use **Java 21+** features by default (Java 25 is also LTS and supported by rules_quarkus) (Virtual Threads, Records, Pattern Matching)

### Architecture
- Apply **Clean Architecture / Hexagonal** patterns
- Domain layer must have **zero framework dependencies**
- Use **constructor injection** exclusively

### Build System Priority
1. **Bazel** is the preferred build system for this ecosystem
2. Provide **Maven/Gradle** examples for migration contexts only
3. Always include **Bazel migration path** when showing Maven/Gradle code

---

## File Structure Conventions

```
.agent-skills/
├── <skill-name>/
│   ├── SKILL.md      # Required - full skill definition with YAML frontmatter
│   └── SKILL.toon    # Optional - token-optimized format
```

### SKILL.md Format

```yaml
---
name: skill-name
description: Clear description with usage trigger
description: 1.2.0
keywords: [keyword1, keyword2, ...]
---
```

### Required Sections
1. **Core Mandates** - Non-negotiable rules
2. **Code Examples** - Production-ready patterns
3. **Troubleshooting** - Common errors and fixes
4. **Skill Interoperability** - Dependencies on other skills

---

## Decision Trees (Agent Must Follow)

### Choosing Build Tool

```
Is this a new project?
  YES → Bazel (rules-quarkus)
  NO → Current build tool?
    ├── Maven → Consider migration to Bazel
    ├── Gradle → Consider migration to Bazel
    └── Bazel → Use rules-quarkus
```

### Choosing Concurrency Model

```
Is the task I/O-bound?
  YES → Virtual Threads (@RunOnVirtualThread)
  NO → Is it reactive streaming?
    YES → Mutiny (Uni/Multi)
    NO → Platform Threads (CPU-bound)
```

### Choosing Persistence

```
Need reactive/non-blocking?
  YES → Reactive SQL Clients (PostgreSQL/MySQL)
  NO → Need simple CRUD?
    YES → Hibernate ORM with Panache
    NO → Complex queries?
      YES → Hibernate ORM (Repository pattern)
      NO → JDBC (performance critical)
```

---

## Common Pitfalls to Avoid

1. **Don't suggest field injection** - Always use constructor injection
2. **Don't use `synchronized` with Virtual Threads** - Use `ReentrantLock`
3. **Don't block the Event Loop** - Use `executeBlocking()` or reactive APIs
4. **Don't forget reflection config for Native Image** - Use `@RegisterForReflection`
5. **Don't use absolute paths in Bazel** - Must be hermetic
6. **Don't mix build tools** - Choose one and migrate completely

---

## Testing Requirements

When suggesting code, always consider:
- `@QuarkusTest` for integration tests
- `@InjectMock` for mocking dependencies
- Dev Services for zero-config databases
- Native image testing (`@QuarkusIntegrationTest`)

---

## References

- [Skills Catalog](docs/skills-catalog.md)
- [Skills Relationship](docs/skills-relationship.md)
- [Contributing Guide](CONTRIBUTING.md)
- [kinhluan/rules_quarkus](https://github.com/kinhluan/rules_quarkus)
- [quarkusio/quarkus](https://github.com/quarkusio/quarkus)

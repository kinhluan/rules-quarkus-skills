# rules-quarkus-skills

[![Release](https://img.shields.io/github/v/release/kinhluan/rules-quarkus-skills)](https://github.com/kinhluan/rules-quarkus-skills/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Validate Skills](https://github.com/kinhluan/rules-quarkus-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/kinhluan/rules-quarkus-skills/actions/workflows/validate.yml)
[![rules_quarkus](https://img.shields.io/github/v/release/kinhluan/rules_quarkus?label=rules_quarkus)](https://github.com/kinhluan/rules_quarkus)
[![Quarkus](https://img.shields.io/github/v/release/quarkusio/quarkus?label=quarkus)](https://github.com/quarkusio/quarkus)

> **Expert AI skills for Modern Java development with Quarkus and Bazel**
>
> 18 comprehensive skills covering Java, Quarkus, Bazel (build + deploy), and Google Engineering Practices.
>
> Companion knowledge for **[kinhluan/rules_quarkus](https://github.com/kinhluan/rules_quarkus)** (Bazel rules for Quarkus),
> kept in step with **[quarkusio/quarkus](https://github.com/quarkusio/quarkus)** upstream.

---

## 🚀 Quick Start

```bash
npx skills add kinhluan/rules-quarkus-skills
```

This installs all 18 skills to your AI agent (Gemini CLI, Qwen Code, Claude Code, Cursor, etc.).

Install a single skill:

```bash
npx skills add kinhluan/rules-quarkus-skills --skill rules-quarkus
```

### Versions Covered

| Component | Versions |
|-----------|----------|
| Java | 21, 25 (LTS) |
| [Quarkus](https://github.com/quarkusio/quarkus/releases) | 3.40 LTS, 4.x |
| Vert.x | 4.5 (Quarkus 3), 5 (Quarkus 4) |
| Bazel | 7.7.1+, 8.6+, 9 (Bzlmod) |
| [rules_quarkus](https://github.com/kinhluan/rules_quarkus) | [v0.5.0](https://github.com/kinhluan/rules_quarkus/releases/tag/v0.5.0) |

---

## 📦 Available Skills

| Skill | Keyword | Description |
|-------|---------|-------------|
| **java-expert** ☕ | `java` | Modern Java 21+, Virtual Threads, JVM tuning |
| **maven-expert** 📦 | `maven` | Dependency management, BOMs, migration |
| **gradle-expert** 🐘 | `gradle` | Build DSL, optimization, migration |
| **bazel-expert** 🏗 | `bazel` | Starlark rules, hermetic builds |
| **refactoring-expert** 🛠 | `refactoring` | Clean Code, Design Patterns (Guru) |
| **code-author** ✍️ | `author` | Google PR authoring, Small CLs |
| **code-reviewer** 🔍 | `reviewer` | Google code review, LGTM standards |
| **vertx-expert** 🌀 | `vertx` | Reactive programming, Event Loop |
| **graalvm-expert** 🚀 | `graalvm` | Native Image AOT, polyglot |
| **quarkus-expert** ⚡ | `quarkus` | Quarkus framework, CDI, Mutiny |
| **quarkus-debug** 🔍 | `quarkus-debug` | Deep troubleshooting, Mutiny, Native diagnostics |
| **quarkus-testing** 🧪 | `quarkus-test` | @QuarkusTest, component tests, mocks, Dev Services |
| **quarkus-native** 🧊 | `quarkus-native` | Native Image builds, reflection config, Mandrel |
| **microprofile-expert** 📜 | `microprofile` | Config, Health, Fault Tolerance, OpenAPI, JWT |
| **bazel-monorepo-expert** 🗂 | `monorepo` | Monorepo layout, visibility, shared macros |
| **bazel-oci-expert** 📦 | `oci` | Container images with rules_oci |
| **bazel-k8s-expert** ☸️ | `k8s` | Kubernetes deploys: Helm, Kustomize, probes |
| **rules-quarkus** 🔧 | `rules-quarkus` | Quarkus + Bazel integration (rules_quarkus v0.5) |

👉 **See [docs/skills-catalog.md](docs/skills-catalog.md) for full details and examples.**

---

## 📚 Documentation

| Doc | Description |
|-----|-------------|
| **[📋 Skills Catalog](docs/skills-catalog.md)** | Complete catalog with details for all 18 skills |
| **[🔗 Skills Relationship](docs/skills-relationship.md)** | Architecture, dependencies, and activation guide |

---

## 🧭 Upstream Sources of Truth

The skills summarize two upstream repositories. When a skill and upstream disagree, **upstream wins**,
and the skill is out of date: please open an issue or PR here.

| Repository | Source of truth for | Read first |
|------------|---------------------|------------|
| [**kinhluan/rules_quarkus**](https://github.com/kinhluan/rules_quarkus) | Bazel setup, `quarkus_application` / `quarkus_library` API, supported Bazel/Java/Quarkus versions, what is and isn't supported | [`e2e/consumer/`](https://github.com/kinhluan/rules_quarkus/tree/main/e2e/consumer) (CI-tested user setup), [`CHANGELOG.md`](https://github.com/kinhluan/rules_quarkus/blob/main/CHANGELOG.md), [`quarkus/quarkus.bzl`](https://github.com/kinhluan/rules_quarkus/blob/main/quarkus/quarkus.bzl), [`AGENTS.md`](https://github.com/kinhluan/rules_quarkus/blob/main/AGENTS.md), [issues](https://github.com/kinhluan/rules_quarkus/issues) |
| [**quarkusio/quarkus**](https://github.com/quarkusio/quarkus) | Framework behaviour, extension APIs, dependency versions (Vert.x, Mutiny, CDI, JUnit), migrations | [`bom/application/pom.xml`](https://github.com/quarkusio/quarkus/blob/main/bom/application/pom.xml), [guides source](https://github.com/quarkusio/quarkus/tree/main/docs/src/main/asciidoc), [Migration Guides](https://github.com/quarkusio/quarkus/wiki/Migration-Guides), [releases](https://github.com/quarkusio/quarkus/releases), [#11305](https://github.com/quarkusio/quarkus/issues/11305) |

The skills tell AI agents to fetch these files before guessing. See [CONTRIBUTING.md](CONTRIBUTING.md#keeping-skills-in-sync-with-upstream)
for how skills are updated when either repository releases.

---

## 🎯 About this Skills Ecosystem

This is not just a collection of rules, but a **Multi-Layered Expert Assistant** for modern enterprise Java development. It bridges the gap between the speed of **Quarkus**, the scalability of **Bazel**, and the robustness of **Modern Java**.

### The Problem We Solve
[Quarkus Issue #11305](https://github.com/quarkusio/quarkus/issues/11305) identified a fundamental conflict between Quarkus's dynamic build-time "Augmentation" and Bazel's strictly hermetic model. Our ecosystem provides the **deep knowledge** needed to orchestrate this integration across every layer:

1.  **Language Layer:** Java 21/25, Virtual Threads, clean code, Google review practices.
2.  **Foundation Layer:** Reactive engine (Vert.x) and build tool (Maven/Gradle) transition.
3.  **Infrastructure Layer:** Hermetic Bazel rules and GraalVM Native Image optimization.
4.  **Application Layer:** Quarkus development, testing, debugging and MicroProfile APIs.
5.  **Deployment Layer:** Bazel monorepos, OCI images and Kubernetes delivery.

**Learn more about the architecture in [docs/skills-relationship.md](docs/skills-relationship.md).**

---

## 💡 Usage Examples

```
@author Draft a clear CL description for this bug fix
@reviewer Review this PR for logic errors and maintainability
@refactoring What code smells do you see in this class?
@rules-quarkus CDIProvider error during augmentation
@quarkus-debug Why is my Mutiny context not propagating?
@quarkus When to use Virtual Threads vs Mutiny?
@bazel Optimize this Starlark rule for remote execution
@graalvm Reflection error in native build
@java How do Virtual Threads improve I/O performance?
@quarkus-test Mock a CDI bean with @InjectMock
@quarkus-native ClassNotFoundException only in native mode
@microprofile Add a circuit breaker to this REST client
@monorepo Design a shared quarkus_service macro
@oci Build a container image for my rules_quarkus app
@k8s Wire Quarkus health endpoints into probes
```

---

## 📁 Project Structure

```
rules-quarkus-skills/
├── .agent-skills/          # Agent-agnostic skills (published)
│   ├── java-expert/
│   ├── maven-expert/
│   ├── gradle-expert/
│   ├── bazel-expert/
│   ├── vertx-expert/
│   ├── graalvm-expert/
│   ├── quarkus-expert/
│   ├── quarkus-debug/ quarkus-testing/ quarkus-native/ microprofile-expert/
│   ├── refactoring-expert/ code-author/ code-reviewer/
│   ├── bazel-monorepo-expert/ bazel-oci-expert/ bazel-k8s-expert/
│   └── rules-quarkus/      # each skill: SKILL.md (+ optional SKILL.toon, token-optimized)
├── docs/                   # Detailed documentation
│   ├── skills-catalog.md   # Complete skills catalog
│   └── skills-relationship.md  # Architecture & dependencies
├── .github/                # GitHub Actions
├── AGENTS.md               # Guidelines for AI agents working in this repo
├── CLAUDE_INSTRUCTIONS.md  # Paste-in custom instructions for Claude
├── GEMINI.md               # Gemini extension metadata
├── QWEN.md                 # Qwen Code context
├── CONTRIBUTING.md         # How to add or update a skill
├── skills-lock.json        # Generated by `npx skills` (do not edit by hand)
├── README.md               # This file
└── LICENSE
```

> [!NOTE]
> Agent-specific directories (`.qwen/`, `.claude/`, etc.) are gitignored and only exist for local development.

---

## 🔗 Related Projects

| Project | Description |
|---------|-------------|
| [**kinhluan/rules_quarkus**](https://github.com/kinhluan/rules_quarkus) | Bazel rules for Quarkus (augmentation as a Bazel action). Install with `git_override`: the `rules_quarkus` module on the BCR is a different project |
| [**quarkusio/quarkus**](https://github.com/quarkusio/quarkus) ([quarkus.io](https://quarkus.io)) | Supersonic Subatomic Java Framework |
| [Bazel](https://bazel.build) | Fast, scalable build system |
| [skills.sh](https://skills.sh) | AI skills marketplace |

---

## 📝 License

[MIT](LICENSE) © 2026 Bùi Huỳnh Kinh Luân

---

**Fast, Correct, and Scalable.**
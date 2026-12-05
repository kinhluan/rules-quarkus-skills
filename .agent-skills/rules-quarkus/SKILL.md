---
name: rules-quarkus
description: Expert knowledge for building Quarkus applications with Bazel using kinhluan/rules_quarkus (v0.5.x). Use when user asks about Quarkus+Bazel builds, MODULE.bazel setup, augmentation, the persistent worker, or troubleshooting.
version: 2.0.0
keywords: [rules-quarkus, bazel, quarkus, build, integration, starlark, bzlmod]
---

# rules-quarkus

> Keyword: rules-quarkus | Platforms: gemini,claude,codex

Expert AI Agent Skill for **rules_quarkus** - Bazel rules that build Quarkus applications as fast-jar apps, with Quarkus "Augmentation" run as a hermetic, cacheable Bazel action (in a persistent worker).

**Solves:** [Quarkus Issue #11305](https://github.com/quarkusio/quarkus/issues/11305) (open since early 2020)

## Repository

- **Source:** https://github.com/kinhluan/rules_quarkus
- **Maintainers:** @kinhluan, @tructxn, @Nhannguyenus24
- **This skill tracks:** rules_quarkus **v0.5.0**

> ⚠️ **Not the BCR `rules_quarkus`.** The module named `rules_quarkus` on the Bazel Central Registry is
> [quarkusio/quarkus-bazel-rules](https://github.com/quarkusio/quarkus-bazel-rules), a different project.
> kinhluan/rules_quarkus installs with `git_override`. Never use both in one workspace: they share the module name.

## Requirements

| Component | Version |
|-----------|---------|
| Bazel | **7.7.1+, 8.6+ or 9**, Bzlmod only (no WORKSPACE). Floor set by rules_jvm_external 7 |
| rules_jvm_external | **7.2** (6.x breaks on Bazel 9: it pulls rules_android 0.6, which uses the removed native `CcInfo`) |
| rules_java | 9.9.0 (provides `remotejdk_25`) |
| Java | **21 or 25** |
| Quarkus | **3.40.1.2 LTS** (tested default) or **4.0.0** (experimental) |

## Status (what exists vs. what does NOT)

| Feature | Status |
|---|---|
| Compile, augment, run a Quarkus app (fast-jar layout) | ✅ |
| Augmentation in a persistent worker (JSON protocol) | ✅ |
| `quarkus_library` shared between apps, CDI beans discovered | ✅ |
| Remote debugging (`--debug`, JDWP) | ✅ |
| `bazel coverage` (Jacoco on the augmentation classpath) | ✅ |
| No Maven artifacts added to the user's `@maven`; augmentation never downloads | ✅ |
| `@QuarkusTest` as a Bazel test target | ❌ planned |
| Choosing the Quarkus line from a consumer's `MODULE.bazel` | ❌ planned (pin your own versions) |
| Dev mode (live reload) | ❌ not planned. Use `ibazel run` |
| **Native image, uber-jar** | ❌ **not planned.** There is no `native = True` attribute and no `//native` target |

**Never invent attributes or targets.** If the user asks for native image, `@QuarkusTest` targets or dev mode, say they are not supported and offer the workaround (Maven/Gradle for native and `@QuarkusTest`, `ibazel` for reload).

---

## Agent Behavior Directives

> **These directives tell the AI agent HOW to act, not just WHAT to know.**

### 1. Source of Truth: Always Consult the Repository

When a question is not covered here, read the repository before guessing.

| File | What you'll learn |
|------|-------------------|
| `e2e/consumer/MODULE.bazel`, `e2e/consumer/BUILD.bazel` | **The canonical user setup.** CI builds and runs it. When the README and `e2e/consumer` disagree, `e2e/consumer` is right |
| `quarkus/defs.bzl` | Public API (re-exports `quarkus_application`, `quarkus_library`). Always load from here |
| `quarkus/quarkus.bzl` | Macro signatures, attributes, generated targets |
| `quarkus/quarkus_bootstrap.bzl` | Augmentation rule: param file, worker execution, output tree artifact |
| `quarkus/quarkus_runner.bzl` | Launcher: runfiles resolution, JDK from runfiles, `--debug` handling |
| `tools/src/main/java/io/quarkus/bazel/bootstrap/` | Augmentor (`BootstrapAugmentor`, `WorkerLoop`) |
| `MODULE.bazel` (`_PROFILES`) | Versions pinned per Quarkus line (Vert.x, Jandex, ASM, CDI API, Quarkiverse), plus exclusions used by the examples |
| `examples/hello-world`, `examples/demo-extensions` | Working BUILD files; demo-extensions is the list of extensions augmented in CI |
| `CHANGELOG.md` | Breaking changes between versions (read before any upgrade) |

**How to access:**
```bash
# WebFetch: https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/e2e/consumer/MODULE.bazel
# WebFetch: https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/quarkus/quarkus.bzl
git clone https://github.com/kinhluan/rules_quarkus.git /tmp/rules_quarkus
```

### 2. Troubleshooting Strategy: Read Source → Check Issues → File Issue

```
Build failed?
│
├── Step 1: Fix with the "Troubleshooting Workflows" section below.
│   Most errors are: missing -deployment module, missing augmentor deps
│   (quarkus-bootstrap-core / -app-model / jboss-logging), version mismatch
│   between bootstrap and core-deployment, or wrong artifact label.
│
├── Step 2: Read rules_quarkus source (quarkus_bootstrap.bzl, quarkus_runner.bzl,
│   the augmentor Java code) and compare with e2e/consumer.
│
├── Step 3: Search https://github.com/kinhluan/rules_quarkus/issues
│
├── Step 4 (optional): Prove it is Bazel-specific: `mvn clean package` with the same
│   extensions. Maven fails too → Quarkus/user issue (use quarkus-expert).
│
└── Step 5: Recommend filing an issue (template below).
```

### 3. When to File an Issue

**Issue URL:** https://github.com/kinhluan/rules_quarkus/issues/new

**File when:** an extension works with Maven/Gradle but fails in augmentation under rules_quarkus; a new Quarkus release breaks the rules; ClassLoader/classpath issues specific to the Bazel integration; non-deterministic augmentation output (cache misses).

**Do NOT file when:** a `-deployment` module or an augmentor dependency is missing, the Maven repo is not named `maven`, artifacts were not re-pinned, or the label name is wrong. Also not for native image / `@QuarkusTest` targets / dev mode: they are known, planned or out of scope.

```markdown
## Description
[What you're trying to do]

## Environment
- rules_quarkus version: [e.g., 0.5.0 or commit sha]
- Bazel version: [e.g., 8.8.2]
- Quarkus version: [e.g., 3.40.1.2]
- Java version (--java_runtime_version): [e.g., remotejdk_21]
- OS: [e.g., macOS 15, Ubuntu 24.04]

## Steps to Reproduce
1. MODULE.bazel maven.install artifacts: [list]
2. BUILD.bazel: [paste]
3. Command: `bazel build //app`

## Expected / Actual Behavior
[...]

## Maven Comparison (if applicable)
[Does the same setup work with `mvn package`?]
```

---

## Quick Start: New Project from Scratch

### Step 1: Project Structure

```
my-quarkus-app/
├── MODULE.bazel
├── .bazelversion            # e.g. 8.8.2
├── .bazelrc
├── maven_install.json       # lock file (optional but recommended)
├── BUILD.bazel
└── src/main/
    ├── java/com/example/GreetingResource.java
    └── resources/application.properties
```

### Step 2: .bazelrc

```bash
# Java 21 (use 25 + remotejdk_25 to run on Java 25)
build --java_language_version=21
build --tool_java_language_version=21
build --java_runtime_version=remotejdk_21
build --tool_java_runtime_version=remotejdk_21

build --reuse_sandbox_directories   # was --experimental_reuse_sandbox_directories
build --verbose_failures
```

### Step 3: MODULE.bazel (mirrors `e2e/consumer`)

```python
module(name = "my-quarkus-app")

bazel_dep(name = "rules_quarkus", version = "0.5.0")
git_override(
    module_name = "rules_quarkus",
    remote = "https://github.com/kinhluan/rules_quarkus.git",
    tag = "v0.5.0",  # or: commit = "<sha>"
)

bazel_dep(name = "rules_java", version = "9.9.0")
bazel_dep(name = "rules_jvm_external", version = "7.2")

QUARKUS_VERSION = "3.40.1.2"

maven = use_extension("@rules_jvm_external//:extensions.bzl", "maven")
maven.install(
    name = "maven",  # MUST be "maven": the augmentor reads its deps from @maven
    artifacts = [
        "io.quarkus:quarkus-core:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-arc:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-arc-deployment:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-rest:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-rest-deployment:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-vertx-http:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-vertx-http-deployment:%s" % QUARKUS_VERSION,
        "jakarta.ws.rs:jakarta.ws.rs-api:4.0.0",
        # Required by the rules_quarkus augmentor, at the SAME Quarkus version:
        "io.quarkus:quarkus-bootstrap-core:%s" % QUARKUS_VERSION,
        "io.quarkus:quarkus-bootstrap-app-model:%s" % QUARKUS_VERSION,
        "org.jboss.logging:jboss-logging:3.6.3.Final",
    ],
    repositories = ["https://repo1.maven.org/maven2"],
    version_conflict_policy = "pinned",
)
use_repo(maven, "maven")
```

**Since v0.5.0 rules_quarkus adds nothing to your `@maven`.** Every artifact in the workspace is one you declared (your lockfile, pins and CVE/license scans see the full list). Consequences:
- Name the repository `maven`.
- Declare `quarkus-bootstrap-core` and `quarkus-bootstrap-app-model` at **your** Quarkus version, plus `jboss-logging`. A mismatch with `quarkus-core-deployment` causes class loading errors during augmentation.
- Declare every `-deployment` module your extensions need. Augmentation runs **offline** (`setOffline(true)`); a missing jar is a build error, never a download.
- If you relied on an artifact that rules_quarkus ≤0.4 leaked into `@maven` (Kafka, gRPC, JUnit, ...), declare it yourself.

`git_override` only takes effect in the **root** module. `bazel_dep` still needs a `version`, but the override decides the code that is fetched.

### Step 4: BUILD.bazel

```python
load("@rules_quarkus//quarkus:defs.bzl", "quarkus_application")

quarkus_application(
    name = "my-app",
    srcs = glob(["src/main/java/**/*.java"]),
    resources = glob(["src/main/resources/**/*"]),
    main_class = "io.quarkus.runner.GeneratedMain",  # or your @QuarkusMain class
    deps = [  # what your source code imports
        "@maven//:io_quarkus_quarkus_core",
        "@maven//:jakarta_inject_jakarta_inject_api",
        "@maven//:jakarta_ws_rs_jakarta_ws_rs_api",
        "@maven//:jakarta_enterprise_jakarta_enterprise_cdi_api",  # Quarkus 4: jakarta_cdi_jakarta_cdi_api
    ],
    runtime_extensions = [
        "@maven//:io_quarkus_quarkus_arc",
        "@maven//:io_quarkus_quarkus_rest",
        "@maven//:io_quarkus_quarkus_vertx_http",
    ],
    deployment_extensions = [
        "@maven//:io_quarkus_quarkus_arc_deployment",
        "@maven//:io_quarkus_quarkus_rest_deployment",
        "@maven//:io_quarkus_quarkus_vertx_http_deployment",
    ],
    # Since 0.3.0 the runner no longer adds this flag itself:
    jvm_flags = ["-Djava.util.logging.manager=org.jboss.logmanager.LogManager"],
)
```

Always load from **`defs.bzl`**. (In 0.3.0 and 0.4.0 `defs.bzl` failed with "conflicting global declaration of 'quarkus_application'"; fixed in 0.5.0. Do not work around it by loading `quarkus.bzl`, upgrade instead.)

### Step 5: Shared library

```python
load("@rules_quarkus//quarkus:defs.bzl", "quarkus_library")

quarkus_library(
    name = "common",
    srcs = glob(["src/main/java/**/*.java"]),
    deps = ["@maven//:jakarta_inject_jakarta_inject_api"],
    extensions = ["@maven//:io_quarkus_quarkus_arc"],  # added to deps
    visibility = ["//visibility:public"],
)
```

Internal Bazel JARs are registered with `quarkus.index-dependency` automatically, so CDI beans in a `quarkus_library` are discovered without `beans.xml` or a Jandex index.

### Step 6: Build and Run

```bash
bazel run //:my-app                         # build, augment, start on :8080
curl http://localhost:8080/hello
bazel build //:my-app && bazel-bin/my-app   # run the built launcher directly
```

---

## Operational Commands

### Build / Run

```bash
bazel build //:my-app --ui_event_filters=-warning,-info,-debug
bazel build //:my-app --sandbox_debug --verbose_failures   # debug augmentation

bazel run //:my-app -- -Dquarkus.http.port=9090   # args after -- go to the app
QUARKUS_PROFILE=staging bazel run //:my-app        # env is inherited by bazel run

# Run on Java 25 (compile and runtime JDK)
bazel run //:my-app --java_language_version=25 --java_runtime_version=remotejdk_25
```

The launcher runs on the JDK **Bazel resolved** (`--java_runtime_version`), shipped in its runfiles. `JAVA_HOME` and `PATH` no longer choose the JDK (since 0.4.0). Augmentation runs on the tool JDK (`--tool_java_runtime_version`) and may stay on 21 even for a Java 25 app: reading Java 25 class files depends on ASM/Jandex versions, not on the JDK.

### Debugging

```bash
bazel run //:my-app -- --debug                     # JDWP on :5005, suspended
DEBUG=1 DEBUG_SUSPEND=n DEBUG_PORT=5006 bazel run //:my-app
```

`--debug` is consumed by the launcher and not passed to the app. Every other argument is.

### Watch mode

```bash
ibazel run //:my-app   # bazel-watcher: rebuild + restart on change (no Quarkus dev mode)
```

### Dependency Management

```bash
RULES_JVM_EXTERNAL_REPIN=1 bazel run @maven//:pin     # after changing maven.install
bazel query @maven//:all | grep quarkus                # find artifact labels
bazel query "deps(//:my-app)" --output=graph
```

---

## Common Workflows

### Adding a New Quarkus Extension

Every extension is two Maven artifacts: runtime + `-deployment`.

```
User: "Add Hibernate ORM with Panache + PostgreSQL"

1. MODULE.bazel → maven.install(artifacts = [...]):
     "io.quarkus:quarkus-hibernate-orm-panache:%s" % QUARKUS_VERSION,
     "io.quarkus:quarkus-hibernate-orm-panache-deployment:%s" % QUARKUS_VERSION,
     "io.quarkus:quarkus-jdbc-postgresql:%s" % QUARKUS_VERSION,
     "io.quarkus:quarkus-jdbc-postgresql-deployment:%s" % QUARKUS_VERSION,
2. Re-pin: RULES_JVM_EXTERNAL_REPIN=1 bazel run @maven//:pin
3. BUILD.bazel: runtime module → runtime_extensions, -deployment → deployment_extensions,
   APIs your code imports (e.g. jakarta.persistence) → deps.
4. bazel build //:my-app
```

### Deployment Exclusions (only when resolution breaks)

`e2e/consumer` resolves `quarkus-rest-deployment` and `quarkus-vertx-http-deployment` **without** exclusions. The rules_quarkus repo's own `MODULE.bazel` still declares its deployment artifacts with `maven.artifact(..., exclusions = [...])` to keep Maven/Sisu build-tool internals off the classpath. Use the same set if Coursier reports conflicts or cycles from Maven/Sisu artifacts:

```python
maven.artifact(
    group = "io.quarkus",
    artifact = "quarkus-rest-deployment",
    version = QUARKUS_VERSION,
    exclusions = [
        "org.eclipse.sisu:org.eclipse.sisu.plexus",
        "org.apache.maven:maven-plugin-api",
        "org.apache.maven:maven-xml-impl",
        "org.codehaus.plexus:plexus-xml",
    ],
)
```

### `deps` vs `runtime_deps` vs `runtime_extensions` vs `deployment_extensions`

| Attribute | On compile classpath | In final app | Use for |
|---|---|---|---|
| `deps` | ✅ | ✅ | What your sources import (Jakarta APIs, `quarkus-core`, your libs) |
| `runtime_deps` | ❌ | ✅ | Runtime-only libs (JDBC drivers, ...). Changing them doesn't recompile the app |
| `runtime_extensions` | ✅ | ✅ | Quarkus runtime extension modules |
| `deployment_extensions` | ❌ | ❌ | Matching `-deployment` modules, augmentation only |

A label repeated across `deps`, `runtime_deps` and `runtime_extensions` is deduplicated.

### Extension Name Mapping (Maven → Bazel label)

Replace `.`, `:` and `-` with `_`, prefix with `@maven//:` (version dropped).

| Maven artifact | Bazel label |
|---|---|
| `io.quarkus:quarkus-rest-jackson` | `@maven//:io_quarkus_quarkus_rest_jackson` |
| `io.quarkus:quarkus-hibernate-orm-panache` | `@maven//:io_quarkus_quarkus_hibernate_orm_panache` |
| `jakarta.ws.rs:jakarta.ws.rs-api` | `@maven//:jakarta_ws_rs_jakarta_ws_rs_api` |
| `jakarta.enterprise:jakarta.enterprise.cdi-api` (Quarkus 3) | `@maven//:jakarta_enterprise_jakarta_enterprise_cdi_api` |
| `jakarta.cdi:jakarta.cdi-api` (Quarkus 4) | `@maven//:jakarta_cdi_jakarta_cdi_api` |

---

## Quarkus Versions (3.x LTS vs 4.x)

The rules_quarkus repo pins one dependency profile per Quarkus line (`_PROFILES`, chosen by `QUARKUS_LINE` in **its own** `MODULE.bazel`). That switch applies to the repo's examples and CI only. **In your workspace, pin your Quarkus version in your own `maven.install`**, and keep the libraries Quarkus is sensitive to aligned with that release's BOM:

| | Line "3" (default) | Line "4" (experimental) |
|---|---|---|
| Quarkus | 3.40.1.2 LTS | 4.0.0 |
| Vert.x | 4.5.35 | **5.2.3** |
| Jandex / ASM | 3.6.0 / 9.10.1 | 3.6.1 / 9.11.1 |
| CDI API | `jakarta.enterprise:jakarta.enterprise.cdi-api:4.1.0` | **`jakarta.cdi:jakarta.cdi-api:5.0.0`** |
| Quarkiverse | unleash 1.15.0, langchain4j 1.13.3, tika 2.3.2 | unleash: none yet, langchain4j 2.0.0.Beta4, tika 4.0.0 |

Mixing lines (e.g. Vert.x 4 under Quarkus 4) breaks augmentation. On Quarkus 4, exclude the old `jakarta.enterprise:jakarta.enterprise.cdi-api` / `jakarta.enterprise.lang-model` coordinates: they are relocation POMs whose parent Coursier cannot resolve.

## Extensions: Tested vs Pinned

| Extension | Augmented in CI |
|---|---|
| `quarkus-arc`, `quarkus-rest`, `quarkus-vertx-http` | ✅ hello-world, demo-extensions, e2e/consumer |
| `quarkus-rest-jackson`, `quarkus-mutiny` | ✅ demo-extensions |
| `quarkus-smallrye-health`, `quarkus-micrometer-registry-prometheus` | ✅ demo-extensions |
| `quarkus-reactive-oracle-client`, `quarkus-reactive-mysql-client`, `quarkus-redis-client` | ❌ pinned only |
| `quarkus-messaging-kafka`, `quarkus-messaging-rabbitmq`, `quarkus-grpc` | ❌ pinned only |
| Quarkiverse `quarkus-unleash`, `quarkus-langchain4j-*`, `quarkus-tika` (groupId `io.quarkiverse.*`) | ❌ pinned only |

Any extension should work once its runtime and `-deployment` artifacts are on the classpath; "pinned only" means nobody proved it in CI yet.

---

## Architecture

### Three-Layer Pipeline (targets created by `quarkus_application(name = "my-app")`)

| Target | Rule | Purpose |
|---|---|---|
| `my-app_lib` | `java_library` (`-parameters`) | Only your classes. `runtime_deps` stay off the compile classpath |
| `my-app_augmented` | `quarkus_bootstrap` | Builds an `ApplicationModel` from the Bazel classpath and runs the `QuarkusBootstrap` API (Jandex, CDI, config, bytecode). Output: tree artifact `my-app_augmented-quarkus-app/` (fast-jar: `lib/boot/`, `lib/main/`, `quarkus/`, `quarkus-run.jar`) |
| `my-app` | `quarkus_runner` | Bash launcher: finds the app in runfiles, starts `QuarkusEntryPoint` with **only `lib/boot/`** on the system classpath; `RunnerClassLoader` loads `lib/main/` |

### Augmentation internals worth knowing

- Runs as a **persistent worker** (JSON protocol): JVM start-up and Quarkus bootstrap class loading are paid once per build, not per app. Worker stdout is the protocol; never print to the real stdout from augmentation code.
- Only the app's own JAR is the application artifact (scanned for beans). Its transitive deps become runtime deps (fixes duplicate `@QuarkusMain`).
- Bazel JARs sharing a filename (many `libbuild.jar`) are staged under unique names in `lib/main/`.
- Args always go through a param file ("Argument list too long" is handled).
- The augmentor's system classpath no longer contains `quarkus-core`, `quarkus-core-deployment`, `arc`, `arc-deployment`; they come from the application model only.
- Output must be deterministic (same inputs → same bytes) or remote/disk caches miss.
- `@bazel_tools//tools/jdk:JacocoCoverage` is on the augmentation classpath so `bazel coverage` works.

### Why two artifact types (runtime + deployment)?

Maven/Gradle plugins resolve `-deployment` modules automatically from extension metadata. Bazel needs every input declared up front (hermeticity), so you list both.

---

## Core Macros

### `quarkus_application`

| Parameter | Required | Description |
|---|---|---|
| `name` | Yes | `bazel run :name` starts the app |
| `srcs`, `resources` | No | Sources and resources (`application.properties`, ...) |
| `main_class` | **Yes** | `"io.quarkus.runner.GeneratedMain"` or your `@QuarkusMain` class. Fails fast if missing |
| `deps` | No | Compile-time deps (what sources import) |
| `runtime_deps` | No | Runtime-only deps, off the compile classpath |
| `runtime_extensions` | No | Quarkus runtime extension modules |
| `deployment_extensions` | No | Matching `-deployment` modules (augmentation only) |
| `jvm_flags` | No | JVM flags for the launcher |
| `data` | No | Runtime files available to `bazel run` |
| `plugins` | No | Annotation processors (e.g. Lombok) |
| `visibility`, `tags` | No | Standard |

### `quarkus_library`

`java_library` with `-parameters`: `name`, `srcs`, `resources`, `deps`, `extensions` (appended to `deps`), `visibility`, `tags`.

---

## Troubleshooting Workflows

### Decision Tree: Build Failure

```
Build failed?
│
├── "no such package '@maven//...'" / "no such target" for an augmentor dep
│   → v0.5.0+: declare quarkus-bootstrap-core, quarkus-bootstrap-app-model,
│     jboss-logging in YOUR maven.install, and name the repo "maven".
│
├── NoSuchMethodError / ClassNotFoundException / LinkageError during augmentation
│   → quarkus-bootstrap-* version ≠ quarkus-core-deployment version. Align them.
│   → Mixed Quarkus lines (Vert.x 4 with Quarkus 4, wrong Jandex/ASM). Use the BOM versions.
│   → version_conflict_policy = "pinned" so explicit pins win over transitives.
│
├── "Unable to locate CDIProvider" / missing build step / extension not applied
│   → A runtime_extension has no matching deployment_extension (most common error).
│
├── "Missing artifact" / offline resolution error during augmentation
│   → Augmentation never downloads. Add the jar to maven.install and re-pin.
│
├── "conflicting global declaration of 'quarkus_application'" loading defs.bzl
│   → rules_quarkus 0.3.0/0.4.0 bug. Upgrade to v0.5.0.
│
├── Duplicate @QuarkusMain / MainClassBuildStep failure
│   → Fixed in 0.3.0 (only the app JAR is the application artifact). Upgrade.
│
├── Coursier error resolving jakarta.cdi.parent (Quarkus 4)
│   → Exclude jakarta.enterprise:jakarta.enterprise.cdi-api and .lang-model; use jakarta.cdi:jakarta.cdi-api.
│
├── Conflicts/cycles from org.eclipse.sisu / org.apache.maven artifacts
│   → Declare that -deployment artifact with maven.artifact(..., exclusions = [...]) (see above).
│
├── Bazel 9: "CcInfo" / rules_android errors, or "name 'java_library' is not defined"
│   → rules_jvm_external must be 7.2. Bazel 9 has no native rule autoloading:
│     load rules from @rules_java//java:defs.bzl etc.
│
├── Bazel < 7.7.1 / 8.0-8.5: incompatible module error
│   → rules_quarkus declares bazel_compatibility = [">=7.7.1"]. Upgrade Bazel.
│
├── JDK 24+/25: "-Djava.security.manager=allow" rejected at start-up (tests)
│   → Old contrib_rules_jvm. Use 0.34.0+.
│
├── "dependency not found" for @maven//:io_quarkus_...
│   → Re-pin, check label mapping, `bazel query @maven//:all | grep quarkus`.
│
└── Not listed → read source, search issues, file one with the template.
```

### Runtime Errors

```
App starts on the wrong JDK?
  → Launcher uses --java_runtime_version (JDK in runfiles), not JAVA_HOME/PATH.

Logging not configured / JUL warnings?
  → Add -Djava.util.logging.manager=org.jboss.logmanager.LogManager to jvm_flags (no longer automatic).

Classes loaded twice / ClassCastException between identical classes?
  → Something put lib/main/ on the system classpath. Only lib/boot/ belongs there.

Endpoint returns 404?
  → Check @Path; use quarkus-rest (not legacy quarkus-resteasy) in runtime_extensions.

CDI injection fails for a bean in another Bazel target?
  → Put it in a quarkus_library (or java_library) in deps; internal JARs are indexed automatically.
  → beans.xml is NOT needed.

Config not picked up?
  → application.properties must be in the resources glob; extra runtime files go in data.
```

## Key APIs & Components

- **`QuarkusBootstrap` API** - official embedding API used by the augmentor
- **`ApplicationModel`** - built from the Bazel classpath, deterministic
- **`AugmentAction`** - executes build steps and bytecode generation
- **`QuarkusEntryPoint`** (`io.quarkus.bootstrap.runner.QuarkusEntryPoint`) - started by the launcher
- **`quarkus_bootstrap`** / **`quarkus_runner`** - internal rules behind the macros

## Expert Tips

- `e2e/consumer` is the contract. Copy from it, not from old blog posts.
- Every `runtime_extension` needs its `-deployment` twin; forgetting one is the #1 error.
- Keep `quarkus-bootstrap-*` on exactly your Quarkus version.
- Never rely on environment variables during augmentation (hermeticity, cache keys).
- Use `ibazel run` for watch mode; Quarkus dev mode is not available.
- Read `CHANGELOG.md` "Breaking" sections before bumping rules_quarkus.

## 🌐 Knowledge Sources & Deep Dives

> **Directive:** For unlisted extensions or unknown errors, WebFetch the relevant file or search issues before guessing.

- **Canonical consumer setup:** [e2e/consumer/MODULE.bazel](https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/e2e/consumer/MODULE.bazel), [e2e/consumer/BUILD.bazel](https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/e2e/consumer/BUILD.bazel)
- **Macro signatures:** [quarkus/quarkus.bzl](https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/quarkus/quarkus.bzl)
- **Augmentation pipeline:** [quarkus/quarkus_bootstrap.bzl](https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/quarkus/quarkus_bootstrap.bzl)
- **Version profiles:** [MODULE.bazel](https://raw.githubusercontent.com/kinhluan/rules_quarkus/main/MODULE.bazel) (`_PROFILES`)
- **Changelog:** [CHANGELOG.md](https://github.com/kinhluan/rules_quarkus/blob/main/CHANGELOG.md)
- **Contributor guide:** [AGENTS.md](https://github.com/kinhluan/rules_quarkus/blob/main/AGENTS.md)
- **Issues:** [kinhluan/rules_quarkus/issues](https://github.com/kinhluan/rules_quarkus/issues)
- **Background:** [Quarkus Issue #11305](https://github.com/quarkusio/quarkus/issues/11305)

## References

- [rules_quarkus README](https://github.com/kinhluan/rules_quarkus#readme)
- [Architecting Deterministic Quarkus Builds](https://github.com/kinhluan/rules_quarkus/blob/main/docs/blogs/2026-03-11-bazel-support-for-quarkus.md)
- [Taming the Quarkus ClassLoader for Hermetic Bazel Builds](https://github.com/kinhluan/rules_quarkus/blob/main/docs/blogs/2026-03-12-deep-dive-quarkus-classloader-bazel.md)
- [Quarkus Official Guides](https://quarkus.io/guides/)
- [Bazel Build System](https://bazel.build/)

## Skill Interoperability

The **rules-quarkus** 🔧 skill integrates the other skills:
- **quarkus-expert** ⚡, **vertx-expert** 🌀, **java-expert** ☕: framework, reactive engine, language.
- **bazel-expert** 🏗, **bazel-monorepo-expert**, **bazel-oci-expert**, **bazel-k8s-expert**: build and deploy layers.
- **maven-expert** 📦, **gradle-expert** 🐘: migrating existing projects; native image and `@QuarkusTest` still run there.
- **quarkus-native** / **graalvm-expert** 🚀: native builds (outside rules_quarkus today).
- **quarkus-testing**: test strategy while `@QuarkusTest` Bazel targets are planned.

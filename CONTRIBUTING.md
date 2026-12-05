# Contributing to rules-quarkus-skills

We welcome new skills related to Quarkus and Bazel!

## How to add a new skill

1.  Create a new directory under `.agent-skills/<skill-name>/`.
2.  Add a `SKILL.md` with full technical mandates and YAML frontmatter.
3.  (Optional but recommended) Add a `SKILL.toon` file for token-optimized consumption.
4.  Update the root `README.md` and `GEMINI.md` to list the new skill.

## Keeping skills in sync with upstream

Skills are summaries of two repositories. Verify every version, attribute and API against them; never
copy a number from another skill.

**When [kinhluan/rules_quarkus](https://github.com/kinhluan/rules_quarkus) releases:**
1. Read the `### Breaking` sections of its [`CHANGELOG.md`](https://github.com/kinhluan/rules_quarkus/blob/main/CHANGELOG.md).
2. Diff [`e2e/consumer/`](https://github.com/kinhluan/rules_quarkus/tree/main/e2e/consumer) against the Quick Start in
   `.agent-skills/rules-quarkus/SKILL.md`. `e2e/consumer` is what CI tests; the skill must match it.
3. Check the README *Status* table: never describe a feature marked ❌ as available (native image,
   `@QuarkusTest` targets, dev mode, ...). Fix every skill that touches Bazel: `rules-quarkus`,
   `quarkus-native`, `quarkus-testing`, `quarkus-debug`, `bazel-*`.
4. Bump "tracks v0.x.y" in `rules-quarkus`, the README *Versions Covered* table, and `SKILL.toon`.

**When [quarkusio/quarkus](https://github.com/quarkusio/quarkus) ships a new LTS or major:**
1. Read versions from that tag's [`bom/application/pom.xml`](https://github.com/quarkusio/quarkus/blob/main/bom/application/pom.xml)
   (Vert.x, Mutiny, Jandex, CDI API, JUnit), not from memory.
2. Read the matching [Migration Guide](https://github.com/quarkusio/quarkus/wiki/Migration-Guides) for renames and removals
   (artifact IDs, annotations, config properties).
3. Update `quarkus-expert` (version table), `quarkus-testing`, `vertx-expert`, `maven-expert`, `gradle-expert`
   and the README *Versions Covered* table.

## Coding Standards

- **Mandates First:** Every skill must have a "Core Mandates" or "Architectural Mandates" section.
- **Language:** Technical content must be in English.
- **Obsidian Style:** Use callouts (`> [!TIP]`) and Mermaid diagrams for complex architectures.

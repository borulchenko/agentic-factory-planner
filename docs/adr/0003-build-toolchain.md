# 0003: Build toolchain and core libraries

Date: 2026-12-05. Status: accepted.

## Context

The developer's strongest language is Java. The core should be a library that later hosts an
MCP server and agent loops, without a framework that hides how they work.

## Decision

- Java 25 (LTS), single Maven module, no Spring in the core.
- Maven Wrapper pinned to Maven 3.9.16 with a SHA-256 checksum; the enforcer requires
  Java 25+ and Maven 3.9+.
- Libraries: Jackson 3 (`tools.jackson`), JUnit 6, Lombok, ojAlgo. Versions pinned in `pom.xml`.
- Lombok is declared as an explicit annotation processor: since JDK 23 processors on the
  classpath are no longer discovered automatically.
- ojAlgo solves linear programs (byproducts, oil processing) instead of a hand-written simplex.

## Consequences

- Anyone can build with `mvnw verify` without installing Maven.
- Jackson 3 and JUnit 6 are current majors; some third-party examples still show Jackson 2 / JUnit 5.
- Splitting into modules waits until a second deployable (for example the MCP server) needs it.

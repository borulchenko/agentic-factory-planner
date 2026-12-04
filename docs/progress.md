# Progress

Session handoff. Loaded into every session through CLAUDE.md, so keep it short and current.
Updated by the `/end-session` skill.

## Current state

Stage 0. Git repository (`main`) and Maven skeleton are in place: Java 25, Lombok, Jackson 3,
JUnit 6, ojAlgo, Maven Wrapper pinned to 3.9.16. `mvnw verify` passes; no domain code yet.

## Next step

1. Game data dump: script that runs `factorio --dump-data` with a separate `--mod-directory`
   (official Space Age mods only), reading the install path from `FACTORIO_HOME`.
2. Recipe model and loader: read the dump into `Item` / `Recipe` records; test on a known recipe.

## Open questions

- Game data dump: commit the JSON or regenerate it from the game? Decide at the dump step.

## Log

- 2026-12-04: project planned, stack chosen; added CLAUDE.md, progress tracking and `/end-session`.
- 2026-12-05: toolchain installed; git repo and Maven skeleton with wrapper; `mvnw verify` green.

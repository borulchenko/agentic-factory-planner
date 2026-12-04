# Progress

Session handoff. Loaded into every session through CLAUDE.md, so keep it short and current.
Updated by the `/end-session` skill.

## Current state

Stage 0. Maven skeleton on `main`, pushed to GitHub (`origin`): Java 25, Lombok, Jackson 3,
JUnit 6, ojAlgo, Maven Wrapper 3.9.16. `mvnw verify` passes; no domain code yet.
Decisions so far are in `docs/adr/0001`-`0003`.

## Next step

1. Set the `FACTORIO_HOME` user environment variable to the Factorio install folder
   (the one with `bin/` and `data/`). Machine-specific, so it is not in the repo.
2. Write `scripts/dump-data.ps1`: fail clearly if `FACTORIO_HOME` is unset; create a git-ignored
   mod directory with a `mod-list.json` enabling only the official mods (ADR 0002); run
   `factorio.exe --dump-data --mod-directory <that dir>`; copy `data-raw-dump.json` from the
   user's `script-output` folder into the repo's data folder.
   Done when the dump contains the `electronic-circuit` recipe and Space Age content
   (for example the `foundry` entity), and no third-party mod prototypes.
3. Recipe model and loader: read the dump into `Item` / `Recipe` records; test on a known recipe.

## Open questions

- Game data dump: commit the JSON or regenerate it from the game? Decide at the dump step.

## Log

- 2026-12-04: project planned, stack chosen; added CLAUDE.md, progress tracking and `/end-session`.
- 2026-12-05: toolchain installed; git repo and Maven skeleton with wrapper; `mvnw verify` green.
- 2026-12-05: first commit pushed to GitHub; ADRs 0001-0003 recorded.

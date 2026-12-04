# 0002: Game data from Factorio 2.1.25 with official Space Age content

Date: 2026-12-04. Status: accepted.

## Context

Agents are measured against ground truth, so recipe data must be exact and complete.
Community wikis and calculators lag behind game versions. The developer's own game has Space Age
enabled and may have third-party mods.

## Decision

- Take data from the game itself with `factorio --dump-data`.
- Use exactly the official mods: `base`, `space-age`, `quality`, `recycler`, `elevated-rails`.
- Run the dump with a separate `--mod-directory`, never touching the player's own `mod-list.json`.
- Locate the install through `FACTORIO_HOME`; no machine-specific paths in the repository.
- Calculations start with normal quality only; the quality mechanic is a later extension.

## Consequences

- Data matches the game exactly and can be regenerated after a game update.
- Whether to commit the dump or regenerate it on each machine is still open.

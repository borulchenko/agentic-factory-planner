# agentic-factory-planner

An AI-agent framework in Java that uses Factorio 2.1.25 with the Space Age expansion as its testbed.
Recipe math, blueprints and in-game production give deterministic ground truth,
so agent output can be measured, not just eyeballed.

A personal learning project built in short sessions (15–60 min). Keep each change
small and leave the project in a working state at the end of a session.

## Status

Current state, next step and open questions live in `docs/progress.md`, imported here:

@docs/progress.md

When the user says to continue, pick up from "Next step" there. When the user ends the
session ("wrap up", "let's stop here", or the same in any language), run the `/end-session` skill.

## Roadmap

0. Ground truth: game data dump, recipe model, ratio calculator (ojAlgo for byproducts such as oil).
   Normal quality only.
1. MCP server exposing Factorio tools: recipe lookup, ratios, blueprint decode/encode.
2. Own agent loop behind `LlmClient`.
3. Multi-agent setup: planner, specialists, verifier, human checkpoint.
4. Memory and knowledge base.
5. Evals: task set with ground truth; compare models, prompts and architectures.
6. Optional: live game via headless server, RCON and a Lua mod.

Later bonus: the quality mechanic (quality tiers, quality modules, recycling loops).

## Stack

- Java 25, Maven 3.9 via the Maven Wrapper. The core is a plain library, no Spring.
- Lombok, Jackson 3 (`tools.jackson`), JUnit 6, ojAlgo. Versions are pinned in `pom.xml`.
- Records for data; Lombok for builders, logging and classes with behaviour.
- Single Maven module, base package `dev.agenticfactory.planner`.

## Commands

- Build and test: `.\mvnw.cmd verify` (PowerShell) or `./mvnw verify` (bash).

## Rules

- **English only in the project.** Code, comments, docs, ADRs, commit messages and file names
  are in English, even when the conversation with the user is in a different language.
- **The LLM decides, code computes.** Every number (rates, machine counts, ratios) comes from
  the calculator or ojAlgo, never from a model's text. Models get ratios wrong, and measuring
  them against ground truth is the point of the project.
- **Free only.** No paid APIs. LLMs sit behind `LlmClient`, with one adapter for Claude Code
  (MCP, subagents, skills, `claude -p`) and one for a local model via Ollama.
- **Official Space Age content only.** Game data comes from Factorio 2.1.25 with exactly these
  mods: `base`, `space-age`, `quality`, `recycler`, `elevated-rails`. Dump it with a separate
  `--mod-directory` that enables only them, so third-party mods from the user's own game never
  leak into the data. Never edit the user's own `mod-list.json`.
- **No abstraction before its second use.** The framework grows out of real tasks.

## Environment

- Developed on Windows 10 with PowerShell.
- The Factorio install is found through the `FACTORIO_HOME` environment variable: the folder
  that contains `bin/` and `data/`. Nothing machine-specific is committed.
- Required: JDK 25, Maven, Git. Ollama from stage 2.

## Decisions

Significant decisions get an ADR in `docs/adr/NNNN-short-title.md` (context, decision, consequences).

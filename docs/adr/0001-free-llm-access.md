# 0001: Free LLM access through Claude Code and a local model

Date: 2026-12-04. Status: accepted.

## Context

The project is a personal learning project. Paying for a metered LLM API is not acceptable.
The framework still needs a capable model for planning and a way to run many evaluation tasks.

## Decision

- No paid APIs. Every model call goes through an `LlmClient` interface.
- Two adapters: Claude Code (MCP servers, subagents, skills, headless `claude -p`) on the
  existing subscription, and a local model served by Ollama.
- Stages 0 and 1 use no LLM at all: the calculator and the MCP tools are plain code.

## Consequences

- Throughput is bounded by subscription limits and local hardware, so evals must stay small.
- The local model is weaker than Claude; the gap becomes a measured result in the evals stage.
- Pluggable providers are a real requirement from day one, not a speculative abstraction.

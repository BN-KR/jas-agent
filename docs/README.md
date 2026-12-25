# Documentation

Guides, reference material, and architecture notes for `jas`.

## User guides

- **[Manual](manual.md)** — Complete reference for every CLI command, flag, chat command, keybinding, setting, approval rule, sandbox level, exit code, and event type.
- **[Providers](providers.md)** — Support matrix and setup recipes for OpenRouter, Ollama, vLLM, LM Studio, llama.cpp, OpenAI, DeepSeek, Groq, Microsoft Foundry, and native Anthropic Messages.
- **[Use Cases & Recipes](use-cases.md)** — Practical workflows for interactive pair programming, CI pipelines, Docker isolation, read-only security audits, scenarios, profiles, and agent-to-agent delegation.

## Contracts

- **[Event Log Contract (v1)](event-log.md)** — Versioned JSONL format behind `events.jsonl`, `jas run --json`, crash-safe resume, and `jas receipt`.

## Architecture & design notes

- **[Design Overview](design.md)** — Core architecture (the 6 interfaces), design trade-offs, and roadmap.
- **[Feature Designs](design/)** — Individual feature design docs (scenarios, multi-provider wire protocol, guard calibration, shell/web taint, settings surface, session awareness).
- **[Research Notes](research/)** — Background audits and provider/ecosystem notes.

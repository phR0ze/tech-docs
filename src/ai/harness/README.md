# Harness <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

A harness is the orchestration and tooling surrounding an LLM and is just as important as the LLM
itself in some regards. There are many variations from chat bots, to CLIs with system wide access to
dekstop GUI apps.

### Quick Links
- [.. up dir](..)
- [Overview](#overview)
  - [Vendor vs open harnesses](#vendor-vs-open-harnesses)
- [OpenCode vs Hermes Agent](#opencode-vs-hermes-agent)
  - [Core difference](#core-difference)
  - [Feature comparison](#feature-comparison)
  - [Claude subscriptions](#claude-subscriptions)
  - [Under an orchestrator](#under-an-orchestrator)
  - [When each fits](#when-each-fits)

### Linked pages
- [Claude](claude/README.md)
- [Copilot](copilot/README.md)
- [Cursor](cursor/README.md)
- [Gemini](gemini/README.md)
- [Goose](goose/README.md)
- [Hermes Agent](hermes/README.md)
- [OpenCode](opencode/README.md)
- [Pi](pi/README.md)

## Overview

### Vendor vs open harnesses
* ***Vendor harnesses*** — Claude Code, Codex, Gemini CLI, Copilot. Built by a model company around
  its own models, and usually the only sanctioned way to use that company's consumer subscription
* ***Open harnesses*** — [OpenCode](opencode/README.md), [Pi](pi/README.md),
  [Hermes Agent](hermes/README.md), [Goose](goose/README.md). Open source and model-agnostic:
  point them at any provider, a router such as OpenRouter, or a local model. Mostly billed per
  token, though all of them can now borrow some subscriptions (see
  [Claude subscriptions](#claude-subscriptions))

A harness drives one session (plus its own subagents). Coordinating several harnesses is an
[orchestrator's](../orchestrators/README.md) job.

## OpenCode vs Hermes Agent
As of December 2026, comparing OpenCode `v2.4.3` and Hermes Agent `2026.9.24`. This comes from each
project's docs and release notes, not hands-on use, and both move fast.

### Core difference
Both are open-source (`MIT`), model-agnostic agent loops, so either can stand in for Claude Code
on any model. They aim at different jobs:
* **OpenCode** is a ***coding agent***. It's the open equivalent of Claude Code: plan/build modes,
  subagents, permissions, undo, a TUI and desktop app. It learns nothing on its own; what it knows
  about a project comes from `AGENTS.md` and skills you write
* **Hermes Agent** is a ***self-improving personal assistant*** that also codes. Its standout
  feature is learning: it writes its own skills and keeps memory across sessions. It reaches you
  through ~35 messaging platforms, voice and cron, but has less coding-specific tooling

### Feature comparison

| Area                     | OpenCode                                                                                      | Hermes Agent                                                                                                          |
| ------------------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Maker                    | `anomalyco`                                                                                   | Nous Research                                                                                                         |
| Built for                | Coding                                                                                        | General assistant that improves over time                                                                             |
| **Learning over time**   | None; reads `AGENTS.md` (falls back to `CLAUDE.md`) and skills you write                      | **Writes its own skills, prunes them with a curator pass, keeps `MEMORY.md`/`USER.md` and pluggable memory backends** |
| Models                   | 75+ providers via models.dev; Ollama, LM Studio and vLLM auto-discovered                      | Any provider, with routing, fallback providers and rotating API-key pools                                             |
| Subscriptions            | GitHub Copilot, ChatGPT Plus/Pro, Claude via Claude Code, OpenCode Go                         | Claude via an experimental plugin, Nous Portal                                                                        |
| Subagents                | `build`/`plan` primaries, `general`/`explore` subagents in the background, depth 1 by default | `delegate_task`, up to 10 concurrent; shared Kanban board                                                             |
| Agent-to-agent messaging | Parent and child only                                                                         | Delegation, Kanban comments, Bot Mode, A2A between machines                                                           |
| Scheduling               | Automations (`v2.4.0`+): timer, cron or MCP event                                             | Cron in natural language, results delivered to any platform                                                           |
| Where you use it         | TUI, desktop (beta), web and mobile pairing, HTTP server and SDK, ACP                         | CLI, TUI, desktop, IDEs over ACP, OpenAI-compatible API, ~35 chat platforms                                           |
| Coding tools             | Worktree tools, 26 formatters, custom commands, GitHub `/opencode` action                     | Generic: terminal, `execute_code`, browser automation                                                                 |
| Other tools              | Web fetch/search, image and video generation, desktop browser                                 | Browser automation, vision, image generation                                                                          |
| Permissions              | Ordered allow/ask/deny rules, admin policies; permissive by default                           | Config, profiles and managed-scope settings                                                                           |
| Undo                     | `/undo` and `/redo` snapshots (needs git; shell side effects stay)                            | `/rollback` snapshots of the working folder                                                                           |
| Voice                    | Experimental API only                                                                         | Full voice mode, wake word, 10 TTS providers                                                                          |
| Extending it             | MCP (via Code Mode), plugins, skills, commands                                                | MCP, plugins (tools, hooks, memory backends, context engines), skills marketplace                                     |
| Telemetry                | Nothing documented either way; opt-in OpenTelemetry export to your own collector              | None, per the upstream FAQ                                                                                            |

### Claude subscriptions
Anthropic forbids third-party tools from using Claude subscription logins directly, so both
projects ended up with the same workaround: run the official, unmodified `claude` CLI as the model
backend while the harness supplies its own loop and tools.
* **OpenCode** — dropped its bundled Claude Pro/Max plugins in `1.3.0` ("Anthropic explicitly
  prohibits this"). V2 adds a ***Claude Agent*** provider that runs your local Claude Code
  (`2.1.248`+, after `claude auth login`). Your `CLAUDE.md`, hooks and memory aren't loaded, and
  Claude Code features such as `/usage`, `/loop` and agent teams aren't available
* **Hermes** — the experimental ***Claude Subscription DirectSDK*** plugin. See
  [Claude subscription](hermes/README.md#claude-subscription) for how it works and its catches

Either way the terms are a grey area, and running through Claude Code this way can use up plan
limits faster than using Claude Code directly.

### Under an orchestrator
* **[T3 Code](../orchestrators/t3code/README.md)** — supports OpenCode as a built-in agent. Hermes
  would have to run as an ACP agent (`hermes-acp`), which is untested
* **[Orca](../orchestrators/orca/README.md)** — documents running Hermes over `hermes acp`

### When each fits
* **OpenCode** — day-to-day coding on whatever model is cheapest or best for the task: local
  models, OpenRouter, OpenCode Go ($10/month for open models), or a Copilot or ChatGPT plan
* **Hermes Agent** — a long-lived assistant that builds up skills and knowledge of your projects
  and reaches you over chat, voice and cron. Pair it with a dedicated coding agent when the work
  is mostly code

**References**
* [OpenCode docs](https://opencode.ai/docs)
* [OpenCode repository](https://github.com/anomalyco/opencode)
* [OpenCode Claude Agent provider](https://opencode.ai/docs/claude-agent)
* [OpenCode Go](https://opencode.ai/docs/go)
* [Hermes Agent docs](https://hermes-agent.nousresearch.com/docs)
* [Hermes vs Claude Code](https://hermes-agent.nousresearch.com/compare/claude-code)

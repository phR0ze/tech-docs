# Goose <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Goose is an open-source (`Apache-2.0`) agent harness written in Rust. It started at Block (Jack
Dorsey's company) and is now run by the Linux Foundation's Agentic AI Foundation. Like
[Hermes Agent](../hermes/README.md) or [OpenCode](../opencode/README.md) it has its own agent loop
and works with almost any model, but it can also hand the loop to a vendor agent such as Claude
Code over ACP. That makes it one of the few open harnesses that can use Claude, ChatGPT and Copilot
subscriptions instead of per-token API billing (see [Subscriptions](#subscriptions)). It is a
general-purpose agent, not only a coding tool.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Governance](#governance)
  - [Architecture](#architecture)
  - [Goose 2.0](#goose-20)
- [Features](#features)
  - [Extensions](#extensions)
  - [Recipes](#recipes)
  - [Subagents](#subagents)
  - [Other features](#other-features)
- [Models](#models)
  - [Providers](#providers)
  - [Subscriptions](#subscriptions)
    - [Native OAuth](#native-oauth)
    - [ACP providers](#acp-providers)
    - [Deprecated CLI providers](#deprecated-cli-providers)
    - [Catches](#catches)
- [Install and Config](#install-and-config)
  - [Install](#install)
  - [Config](#config)
  - [Commands](#commands)
- [Using with Orchestrators](#using-with-orchestrators)
- [Goose vs T3 Code vs Hermes](#goose-vs-t3-code-vs-hermes)
  - [Comparison](#comparison)
  - [How each uses a Claude subscription](#how-each-uses-a-claude-subscription)
  - [When each fits](#when-each-fits)

## Overview
Based on Goose `v1.61` (December 2026). The project releases about weekly. These notes come from
the upstream docs, repo and release notes, not hands-on use.

### Governance
* Created at Block by Bradley Axen and open-sourced in early 2025
* Now part of the ***Agentic AI Foundation*** (AAIF) at the Linux Foundation, set up as a Series of
  LF Projects, LLC. The repo moved from `block/goose` to `aaif-goose/goose`, and the old URL still
  resolves
* Run by contributors, maintainers and 3 to 7 core maintainers who settle disputes by majority
  vote
* About 57k GitHub stars and 600+ contributors

### Architecture
* ***Rust core*** — a Cargo workspace under `crates/`
* ***oi-kit*** (Open Intelligence Kit) — the reusable Rust agent runtime Goose is built on, with
  Python and Kotlin bindings for providers, streaming and compaction. Still alpha
* ***Desktop app*** — Electron, for macOS, Linux and Windows
* ***ACP everywhere*** — `goose acp` runs Goose as an Agent Client Protocol server. The desktop app
  already talks to its backend this way, and IDEs can too (see
  [Using with Orchestrators](#using-with-orchestrators))

### Goose 2.0
An April 2026 blog post set out a 2.0 architecture that puts every client on ACP and one Goose
server. As of December 2026 it is still in beta:

| Phase                                   | Status      |
| --------------------------------------- | ----------- |
| Stabilize the ACP server                | Done        |
| TypeScript TUI beta (`npx @aaif/goose`) | In progress |
| Rewrite the desktop app in Tauri        | In progress |
| Remove `goosed` and the old Rust CLI    | Planned     |

The `1.x` line is still what you install today.

## Features

### Extensions
* Extensions are ***MCP servers***, with 70+ listed in the extensions directory
* ***MCP Apps*** can render UI inside the desktop app
* `server.json` MCP manifests can be imported straight into the config (`v1.61.0`+)
* Only stdio and streamable HTTP transports are supported; the deprecated SSE transport isn't

### Recipes
Recipes are Goose's standout feature: portable, shareable workflows in YAML (`.yaml` or `.json`,
not `.yml`).
* Key fields: `title`, `description`, `instructions` and/or `prompt`, `parameters`, `extensions`,
  `settings` (provider, model, temperature, `max_turns`), `sub_recipes`, `retry` and a `response`
  JSON schema for structured output
* Loaded from the current directory, `GOOSE_RECIPE_PATH`, or a GitHub repo set in
  `GOOSE_RECIPE_GITHUB_REPO`
* Run and validate them from the CLI:
  ```bash
  goose run --recipe recipe.yaml --params env=prod
  goose recipe validate recipe.yaml
  ```

### Subagents
* Subagents run tasks in parallel to keep the main conversation clean. Delegation comes from the
  built-in `summon` platform extension
* A finished delegate can be resumed with a follow-up (`v1.59.0`+)
* Turn limits come from, highest priority first: the `delegate` call's `max_turns`, the child
  recipe's `settings.max_turns`, `GOOSE_SUBAGENT_MAX_TURNS`, `GOOSE_MAX_TURNS`, then a default of
  `1000`
* No documented depth or concurrency limits

### Other features
* **Scheduling** — cron schedules for recipes, validated before changes
* **Skills and commands** — skills and slash commands, plus steering a running turn
* **Context** — automatic compaction
* **Security** — prompt-injection detection, tool permission controls, a sandbox mode and an
  adversary reviewer. Tool approval can be turned off (`v1.61.0`+)
* **Local models** — can run models in-process, without Ollama or a separate inference server
* **Embedding** — oi-kit lets you build the same agent into your own apps

## Models

### Providers
The docs list about 50 providers in detail, and the home page claims 85+:
* **API key** — Anthropic, OpenAI, Gemini, Mistral, xAI, Groq, Cerebras, OpenRouter, LiteLLM and
  many more
* **Cloud credentials** — Amazon Bedrock, SageMaker, GCP Vertex AI, Azure OpenAI and Azure AI
  Foundry
* **Local** — Ollama, LM Studio, Docker Model Runner, Ramalama, Lemonade and others
* **Custom** — any OpenAI-, Anthropic- or Ollama-compatible endpoint, defined as JSON under
  `~/.config/goose/custom_providers/`
* **Subscriptions** — see below

### Subscriptions
Goose uses subscriptions in two ways. ***Native OAuth*** providers sign in to the vendor directly
and keep Goose's own agent loop. ***ACP providers*** start the vendor's own agent and let it run
the loop on its existing login, the same idea [T3 Code](../../orchestrators/t3code/README.md) is
built on.

| Subscription     | Provider       | How it works                                                   |
| ---------------- | -------------- | -------------------------------------------------------------- |
| ChatGPT Plus/Pro | ChatGPT Codex  | Native browser OAuth; Goose's own loop, tools and extensions   |
| GitHub Copilot   | GitHub Copilot | Native device-flow sign-in, no API key                         |
| Claude Pro/Max   | `claude-acp`   | Runs Claude Code via the `claude-agent-acp` adapter            |
| ChatGPT Plus/Pro | `codex-acp`    | Runs Codex via the `codex-acp` adapter; also takes API credits |
| Amp              | `amp-acp`      | Runs Amp via the `amp-acp` adapter                             |
| Pi               | `pi-acp`       | Runs Pi via the `pi-acp` adapter                               |
| Cursor           | `cursor-agent` | Older CLI pass-through to an authenticated `cursor-agent`      |
| Gemini           | none           | `gemini_oauth` is deprecated; use an API key or Vertex AI      |

#### Native OAuth
* **ChatGPT** — pick ***ChatGPT Subscription*** on the desktop welcome screen, or ChatGPT Codex in
  `goose configure`. A browser opens to sign in and the session is cached locally. Because this is
  a full model API, Goose's extensions, recipes and subagents all work normally
* **GitHub Copilot** — pick GitHub Copilot in `goose configure`. An eight-character code is copied
  to your clipboard and a browser opens GitHub's device activation page

#### ACP providers
Each ACP provider wraps a vendor agent with an adapter and reuses the vendor CLI's existing login.

Claude Code (needs a working `claude` login):
```bash
npm install -g @agentclientprotocol/claude-agent-acp
export GOOSE_PROVIDER=claude-acp
```

Codex (needs a working `codex` login):
```bash
npm install -g @agentclientprotocol/codex-acp
export GOOSE_PROVIDER=codex-acp
export GOOSE_MODEL=current
```

How it behaves:
* ***The vendor agent runs the loop.*** Goose is closer to a front end here, and the tools are
  mostly the vendor agent's own
* Goose passes your extensions to the wrapped agent as MCP servers, which the old CLI
  pass-through providers couldn't do
* `claude-acp` models are `default` (Opus), `sonnet` and `haiku`. `codex-acp` reports its models
  dynamically; keep `current` to use Codex's default
* `GOOSE_MODE` maps onto each agent's permission modes:

| `GOOSE_MODE`    | `claude-acp`        | `codex-acp`         |
| --------------- | ------------------- | ------------------- |
| `auto`          | `bypassPermissions` | `agent-full-access` |
| `smart-approve` | `acceptEdits`       | `agent`             |
| `approve`       | `default`           | `read-only`         |

#### Deprecated CLI providers
`claude-code`, `codex`, `gemini-cli` and `gemini_oauth` are deprecated and kept only for backward
compatibility, with removal planned. Use `claude-acp` and `codex-acp` instead. `gemini_oauth` went
because Google dropped the Code Assist login flow it relied on for some account types.
`cursor-agent` isn't on the deprecated list, but it is the same pass-through design and gets no
extensions.

#### Catches
* **No session resume or fork on ACP** — `goose session resume` and `goose session fork` don't
  work with ACP providers yet, and ACP session IDs don't match Goose session IDs in telemetry
* **Claude limits** — `claude-agent-acp` is built on the Claude Agent SDK. Its usage probably
  counts against the subscription's Agent SDK allowance rather than interactive Claude Code, as
  with the Hermes plugin (see [Hermes catches](../hermes/README.md#catches)). That allowance is
  smaller, and third-party use may spill into paid extra usage. Goose's docs don't cover this
* **Terms** — running unmodified Claude Code as its own agent is closer to what Anthropic allows
  than reusing its tokens, but it is still a third-party app on a subscription. See
  [Why it was API-only](../hermes/README.md#why-it-was-api-only)
* **No native Gemini subscription** — Gemini needs an API key or Vertex AI

## Install and Config

### Install
* **Desktop app** — macOS, Linux and Windows from the install page, plus an RPM for RHEL/Fedora
* **CLI**:
  ```bash
  curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash
  ```
* **Nix** — the repo ships a `flake.nix`, though the docs don't cover it
* **Docker** — a `Dockerfile` is in the repo

### Config
* Config lives in `~/.config/goose/config.yaml`, and environment variables override it
* API keys never go in `config.yaml`. `goose configure` stores them in the system keyring, or in
  `secrets.yaml` when no keyring is available

### Commands
```bash
goose configure                     # interactive setup: providers, extensions
goose session -n my-project         # start a named session
goose session --resume -n my-project
goose session list
goose run --recipe recipe.yaml      # run a recipe non-interactively
goose info -v                       # show active settings
goose acp                           # run as an ACP server
```

## Using with Orchestrators
Goose has its own subagents, but no peer messaging between sessions. Because it is an ACP server,
an orchestrator or IDE can drive it:
* **IDEs** — Zed (install ***goose*** from the ACP registry, or add a custom agent running
  `goose acp`), JetBrains and VS Code. Override the provider per agent with `GOOSE_PROVIDER` and
  `GOOSE_MODEL`
* **[T3 Code](../../orchestrators/t3code/README.md)** — runs agents from the ACP registry, so Goose
  should work as a T3 Code agent. This is untested

## Goose vs T3 Code vs Hermes
As of December 2026, comparing Goose `v1.61`, T3 Code `0.1.13` and Hermes Agent `2026.9.24`.

### Comparison

| Area                 | Goose                                              | [T3 Code](../../orchestrators/t3code/README.md)     | [Hermes Agent](../hermes/README.md)                  |
| -------------------- | -------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------- |
| Kind                 | Harness that can also drive vendor agents over ACP | Orchestrator only, no agent loop of its own         | Harness                                              |
| Language / license   | Rust core, Electron desktop / `Apache-2.0`         | TypeScript / open source                            | Python / `MIT`                                       |
| Governance           | Linux Foundation (AAIF)                            | Ping (`pingdotgg`)                                  | Nous Research                                        |
| Built for            | General agent and coding                           | Coding                                              | Self-improving personal assistant                    |
| Claude subscription  | `claude-acp`; Claude Code runs the loop            | Claude Agent SDK driving the `claude` CLI           | Experimental DirectSDK plugin; Hermes runs the loop  |
| ChatGPT subscription | Native OAuth or `codex-acp`                        | Via the Codex CLI                                   | No, API only                                         |
| Copilot subscription | Native device flow                                 | Via the ACP registry                                | No                                                   |
| Agent-to-agent       | Parent and subagent only                           | Peer messaging between any threads, across machines | Delegation, Kanban, A2A                              |
| Standout             | Recipes, MCP ecosystem, oi-kit                     | Thread-to-thread messaging, worktrees, PR flow      | Writes its own skills, keeps memory                  |
| Front ends           | CLI, desktop, IDEs over ACP                        | Desktop, web, iOS, Android                          | CLI, TUI, desktop, ~35 chat platforms, IDEs over ACP |

### How each uses a Claude subscription
All three get around Anthropic's ban on third-party subscription tokens by running the
unmodified Claude Code, but they split the work differently:
* **T3 Code** — drives Claude Code in-process through the Claude Agent SDK. You keep all of
  Claude Code's features (`CLAUDE.md`, memory, skills, hooks, plugins) and T3 Code coordinates
  sessions around it
* **Goose** — Claude Code runs the loop through the Agent SDK adapter, and Goose adds its
  extensions as MCP servers. You lose session resume and fork
* **Hermes** — keeps its own loop, tools and memory and uses Claude Code only as the model.
  Claude Code's own tools and memory are turned off

Goose and T3 Code reach Claude Code the same way. The only difference is the ACP hop in the
middle:
```text
Goose:   Goose ──ACP──▶ claude-agent-acp ──Agent SDK──▶ claude ──▶ Anthropic
T3 Code: T3 server ──────────────────────Agent SDK──▶ claude ──▶ Anthropic
```
* `claude-agent-acp` is a thin ACP wrapper around the Claude Agent SDK. T3 Code is TypeScript, so
  it loads the same SDK (`@anthropic-ai/claude-agent-sdk`) in-process. Goose is Rust and can't,
  so ACP is its bridge
* Going direct gives T3 Code what ACP doesn't carry, such as plan-limit bars, account info and
  model lists. It also avoids an adapter that has to keep up with Claude Code releases
  (`claude-agent-acp` needs Claude Code `2.1.328`+)
* T3 Code uses ACP only for agents without a richer interface, such as Antigravity, Kiro and ACP
  registry agents. Codex runs through `codex app-server`'s own JSON-RPC protocol
* Because both go through the Agent SDK, the Agent SDK allowance in [Catches](#catches) probably
  applies to T3 Code's Claude threads too. This is inferred, not confirmed

### When each fits
* **Goose** — a model-agnostic agent you can script with recipes and cron, or one agent that can
  run on ChatGPT, Copilot and Claude plans, local models and APIs
* **T3 Code** — running several coding agents side by side on their own subscriptions, with git
  worktrees and messaging between threads
* **Hermes** — a long-lived assistant that learns your projects and reaches you over chat and
  voice

**References**
* [Goose site](https://goose-docs.ai/)
* [Goose repository](https://github.com/aaif-goose/goose)
* [Goose releases](https://github.com/aaif-goose/goose/releases)
* [Goose governance](https://github.com/aaif-goose/goose/blob/main/GOVERNANCE.md)
* [Providers](https://goose-docs.ai/docs/getting-started/providers)
* [ACP providers](https://goose-docs.ai/docs/guides/acp-providers/)
* [CLI providers (deprecated)](https://goose-docs.ai/docs/guides/cli-providers)
* [Use Goose with your AI subscription](https://goose-docs.ai/blog/2026/03/19/use-goose-with-your-ai-subscription/)
* [Goose 2.0: ACP and the new TUI](https://goose-docs.ai/blog/2026/04/08/goose-acp-and-new-tui)
* [Recipe reference](https://goose-docs.ai/docs/guides/recipes/recipe-reference)
* [Config files](https://goose-docs.ai/docs/guides/config-files)
* [CLI commands](https://goose-docs.ai/docs/guides/goose-cli-commands)
* [Zed integration](https://goose-docs.ai/docs/guides/zed)
* [claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp)

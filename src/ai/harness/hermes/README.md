# Hermes Agent <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Hermes Agent is Nous Research's open-source (`MIT`) agent harness. Like Claude Code or
[OpenCode](../opencode/README.md) it is its own agent loop that calls model APIs directly, usually
billed per token. Claude subscriptions only work through an experimental plugin (see
[Claude subscription](#claude-subscription)). It's built as a general personal assistant that improves itself over time, not
specifically as a coding tool. It can also run as a worker under an
[orchestrator](../../orchestrators/README.md). For how it stacks up against the other open,
model-agnostic harness, see [OpenCode vs Hermes Agent](../README.md#opencode-vs-hermes-agent).

#### Personal take
* Learning capabilities are awesome
  * Self skill creation and memories
* No thread to thread communication
* No ability to use Claude Code subscription directly without a beta feature that uses tokens faster
* Best for local models or API based usage

### Quick links
- [.. up dir](..)
- [Learning](#learning)
  - [Skills](#skills)
  - [Memory](#memory)
- [Agents and Automation](#agents-and-automation)
  - [Subagents](#subagents)
  - [Agent-to-agent messaging](#agent-to-agent-messaging)
  - [Goals](#goals)
  - [Scheduling](#scheduling)
- [Models](#models)
  - [Providers](#providers)
  - [Claude subscription](#claude-subscription)
    - [Why it was API-only](#why-it-was-api-only)
    - [DirectSDK plugin](#directsdk-plugin)
    - [Catches](#catches)
- [Front Ends](#front-ends)
  - [Gateway](#gateway)
  - [Other front ends](#other-front-ends)
- [Tools](#tools)
- [Other Features](#other-features)
- [Using with Orchestrators](#using-with-orchestrators)

## Learning
Based on Hermes Agent `2026.9.24` (December 2026).

### Skills
Self-written skills are Hermes's main feature.
* The agent writes new skills itself (`skill_manage` tool) to `~/.hermes/skills` and loads them for
  similar tasks later
* Skills are progressively disclosed and can be shared through a marketplace
* A ***curator*** pass (default every 7 days, after 2 hours idle) moves unused agent-made skills
  from active → stale → archived and proposes merges

### Memory
* Bounded memory in `MEMORY.md` and `USER.md`, plus session search
* Pluggable backends such as Honcho, Mem0 and Supermemory

## Agents and Automation

### Subagents
* `delegate_task` runs up to 10 concurrent sub-agents by default, each with its own conversation
  and terminal
* A Kanban board (`~/.hermes/kanban.db`) is shared across agent profiles

### Agent-to-agent messaging
Hermes has no general way for one running conversation to message another. Instead it has several
narrower channels:
* **Delegation** — one-way, parent to child. The parent can steer, stop or continue a running
  child (`action: "steer"` is picked up after the child's current tool batch). Children can't
  message the parent, the user or each other; only their final summary comes back
* **Kanban** — asynchronous coordination through task cards. Any profile can read and comment on
  any card, and comments are the inter-agent protocol. A `notify+wake` subscription starts a turn
  on the agent that created a task when it completes or blocks
* **Bot Mode** — the closest to peer messaging. A Bot calls
  `message_agent(target="researcher", message="…")`, which is fire-and-forget: the target picks it
  up on its next run and the reply arrives later. Only works in Bot Chat sessions on Bot Mode
  installs, with a loop guard (`gateway.bot_loop_guard.max_hops`, default `4`). 2–6 Bots can also
  share a group chat
* **Session search** — `session_search` reads stored history from the profile's `state.db`,
  including other profiles via `@session:<profile>/<id>`. It only sees persisted messages, so it is
  reading, not messaging
* **A2A plugin** — HTTP agent-to-agent calls between Hermes installs on different machines.
  Inbound tasks are injected into a live gateway session
* **Cron** — a job's output can be delivered with `deliver: bot-chat`, which starts a turn on the
  receiving Bot

### Goals
`/goal` keeps working until a goal is met: a judge model checks after each turn (Ralph-loop style,
inspired by Codex's `/goal`).

### Scheduling
Cron jobs in natural language or cron syntax. Jobs can attach skills, deliver results to any
platform, and be paused, resumed or edited.

## Models

### Providers
Any provider (Anthropic, OpenRouter, Nous Portal, local models), with provider routing, fallback
providers and credential pools that rotate across several API keys. See
[Routers](../../routers/README.md).

### Claude subscription
A common point of confusion: can Hermes run on a Claude Pro/Max subscription the way Claude Code
does, instead of an Anthropic API key? For a long time the answer was no. As of December 2026 it's
***yes, with caveats***, through an experimental plugin.

#### Why it was API-only
* Anthropic only allows subscription OAuth for Claude Code and its own apps. Its
  [legal and compliance](https://code.claude.com/docs/en/legal-and-compliance) page says
  third-party developers may not "route requests through Free, Pro, Max, or Ultra plan credentials"
  or "collect, store, or intermediate Claude.ai credentials or session tokens"
* Enforcement against third-party clients started in January 2026, and the docs were clarified on
  February 19, 2026. Anthropic says it may enforce "without prior notice"
* So Hermes's built-in Anthropic provider meant an API key, billed per token
* Community workarounds such as `hermes-claude-auth`, which reuse the tokens Claude Code stores
  under `~/.claude/`, are exactly what those terms forbid. Avoid them

The same page explicitly allows "an end user … signing in to the unmodified Claude Code binary
with their own Claude subscription". That is the loophole the plugin below is built on.

#### DirectSDK plugin
Nous publishes ***Claude Subscription DirectSDK***
(`claude-subscription-directsdk-experimental`, `v0.5.0`) in the Hermes plugin marketplace. It is
marked "Official" but the provider itself is "Experimental", and its docs call it a review build,
not production-ready.
* For each model request it starts the official, unmodified `claude` CLI as a subprocess
  (stream-json), so you log in through Claude Code itself:
  ```bash
  claude auth login
  hermes model          # then pick the Claude subscription provider
  ```
* The plugin says it never opens, copies or refreshes Claude Code's credential files
* Hermes keeps its own agent loop, tools, skills and memory. Claude Code's own tools, skills,
  `CLAUDE.md`, auto memory and compaction are switched off, and Hermes's tools are passed in over
  MCP (`mcp__hermes__*`)
* A credential pool can hold several of ***your own*** Claude logins and moves to the next one
  when a login hits its plan limit
* Requires Hermes `0.21.4`+ and Python 3.10+. Each model needs a minimum Claude Code version,
  e.g. Opus 5.5 needs `2.1.280`+

#### Catches
* **Burns limits faster than Claude Code** — usage counts against the subscription's Agent SDK
  (`claude -p`) allowance, which the plugin docs put at roughly 60% of what interactive Claude Code
  gets from the same 5-hour window. The weighting isn't documented by Anthropic and may change
* **Can spill into paid extra usage** — Anthropic may answer "Third-party apps now draw from your
  extra usage". The plugin's `extra_usage` setting (`allow` / `notify` / `ask` / `stop`, default
  `notify`) decides what happens; set `ask` or `stop` to avoid surprise charges
* **Terms are a grey area** — using the unmodified CLI as the model behind a *different* agent
  isn't directly addressed by Anthropic. Plan limits "assume ordinary, individual usage", and the
  plugin itself calls rotating several logins to dodge limits "a grey area"
* **Overhead** — one `claude` process per request, at most 4 at once by default (`max_concurrent`),
  about 250 MB each
* **Missing features** — no forced tool choice, strict function mode, assistant prefill or JSON
  mode, and a tool batch only arrives once the whole response finishes
* **No T3 Code limit tracking** — T3 Code's plan-limit bars and account balancing only cover
  Claude Code and Codex threads, so a Hermes thread on this plugin isn't counted there

## Front Ends

### Gateway
One `hermes gateway` process connects about 35 messaging platforms, including Telegram, Discord,
Slack, Signal, Matrix, WhatsApp, email and SMS. It can run as a `systemd` service.

### Other front ends
CLI, TUI, desktop app, VS Code/Zed/JetBrains plugins over ACP (`hermes-acp`), and an
OpenAI-compatible API server.

## Tools
* Browser automation (local Chrome via CDP, Browserbase, Browser Use)
* Vision, and image generation through FAL.ai
* `execute_code`
* MCP servers and plugins (tools, hooks, memory backends, context engines)

## Other Features
* **Voice** — full voice mode, a "Hey Hermes" wake word, and text-to-speech from 10 providers
* **Personality** — a `SOUL.md` identity file, `/personality` presets and skins
* **Undo** — snapshots the working folder before file changes, restored with `/rollback`
* **Admin** — config file, profiles and managed-scope settings
* **Telemetry** — none, per the upstream FAQ

## Using with Orchestrators
Hermes has its own subagents and scheduling, but it doesn't coordinate *other* agents. To run it
alongside Claude Code, Codex and others, put it under an orchestrator:
* **Orca** documents running Hermes as one of its agents, in a terminal or in its Chat view over
  `hermes acp` (Hermes `0.23.0`+). See [Orca](../../orchestrators/orca/README.md)
* **T3 Code** can run ACP agents, so Hermes could in principle run inside it via `hermes-acp`.
  This is untested. See [T3 Code](../../orchestrators/t3code/README.md)

Running under an orchestrator should let other agents reach Hermes through the orchestrator's
direct messaging, which Hermes alone only offers indirectly (see
[Agent-to-agent messaging](#agent-to-agent-messaging)).

**References**
* [Hermes Agent site](https://hermes-agent.nousresearch.com/)
* [Hermes Agent docs](https://hermes-agent.nousresearch.com/docs)
* [Delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation)
* [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
* [Bot Mode](https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode)
* [A2A](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/a2a)
* [Claude Subscription DirectSDK plugin](https://hermes-agent.nousresearch.com/marketplace/claude-subscription-directsdk)
* [Claude Code legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
* [Hermes issue #25267: Claude subscription provider request](https://github.com/NousResearch/hermes-agent/issues/25267)
* [The Register: Anthropic clarifies third-party subscription ban](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)

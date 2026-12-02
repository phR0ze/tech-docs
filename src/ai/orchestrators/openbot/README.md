# OpenBot <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

OpenBot is a desktop workspace for ***persistent AI teammates*** by Nightly Labs (Synthetify Labs,
Poland). Like [T3 Code](../t3code/README.md) and [Orca](../orca/README.md) it runs other agents
(Codex, Claude Code, Grok and others) on your existing subscriptions. Where those two are built
around coding tasks and git worktrees, OpenBot is built around long-lived named agents that each
keep their own workspace and queue, talk to each other directly, and share ***channels*** with
other agents and people.

**Note:** several unrelated projects are called OpenBot (e.g. CopilotKit's AG-UI workspace, Intel's
smartphone robots). This page is about [`nightly-labs/openbot`](https://github.com/nightly-labs/openbot)
at [openbot.run](https://openbot.run).

### Quick links
- [.. up dir](..)
- [Install](#install)
  - [License](#license)
- [Features](#features)
  - [Agents](#agents)
  - [Persistent agents](#persistent-agents)
  - [Agent-to-agent messaging](#agent-to-agent-messaging)
  - [Channels](#channels)
  - [Automation](#automation)
  - [Built-in tools](#built-in-tools)
  - [Usage limits](#usage-limits)
  - [Remote and mobile](#remote-and-mobile)
- [Administration](#administration)
  - [Teams and roles](#teams-and-roles)
  - [MCP and plugins](#mcp-and-plugins)
  - [Telemetry](#telemetry)
- [Use Cases](#use-cases)
- [Gotchas](#gotchas)

## Install
Desktop builds for macOS 13+ (Apple silicon or Intel), Windows 10+ (x64) and Linux (x64 or arm64
AppImage), plus iOS and Android apps that connect to your computer, a Chrome extension, and a
browser client at `openbot.run/app`.

```bash
# NixOS / Nix (needs allowUnfreePredicate, see License)
nix run github:nightly-labs/openbot

# Headless server
curl -fsSL https://raw.githubusercontent.com/nightly-labs/openbot/main/scripts/install-server.sh | sudo bash
sudo openbot login

# Docker
docker pull ghcr.io/nightly-labs/openbot:latest
```

On Ubuntu 23.10+ and Debian 13 an AppArmor profile has to be installed before the AppImage runs.

### License
OpenBot is ***source-available, not open source***. The code is public on GitHub and you can read,
modify and redistribute it, but only for non-commercial purposes. The project describes itself as
"an independent source-available project", and its Nix overlay says "OpenBot is not free software".

**Why it doesn't count as open source** — the [Open Source Definition](https://opensource.org/osd)
requires that a license not restrict anyone from using the software in a specific field of
endeavor, such as business. `PolyForm Noncommercial 1.0.0` permits only noncommercial use, so it
isn't OSI-approved, and GitHub reports the repo's license as "Other".

What the license allows:
* **Permitted** — personal use (research, study, hobby projects, private entertainment), and use by
  charities, schools, public research, public safety or health organizations and governments,
  regardless of funding
* **Not permitted without a commercial license** — any commercial use, including using it for work
  at a company. Licenses are sold in **Settings → Billing** (Starter for 1 user, Team for 2–25
  users), and AI agents don't count as seats

**License history:**

| Date | Change
| ---- | ------
| 2026-08-12 | Repository made public under `Apache-2.0`
| 2026-08-20 | Switched to `PolyForm Noncommercial 1.0.0`
| 2026-10-16 | Synthetify Labs named as licensor, commercial contact added

Versions up to and including `0.1.11` remain available under `Apache-2.0`, so that code can still be
used commercially or forked, but it lacks everything added since. Outside contributors sign a CLA
giving Synthetify Labs a license to their contributions, which is what lets the company relicense
and sell commercial licenses.

## Features
Based on OpenBot `0.81.3` (30 November 2026). A new release ships almost every day.

### Agents
* **Native** — the local Codex App Server and Claude Code (via the Claude Agent SDK)
* **CLIs and ACP** — Grok CLI, OpenCode, Cursor CLI, Cline, Kimi, Devin, GitHub Copilot CLI, Mistral
  Vibe and [Hermes Agent](../../harness/hermes/README.md) (`hermes acp`), plus custom ACP agents
* **Gemini** — through Google's Antigravity CLI, which needs a Google AI Pro or Ultra plan
* **Other models** — OpenAI-compatible endpoints, and local Ollama or LM Studio
* Uses each CLI's existing login (e.g. your ChatGPT or Claude plan) and doesn't copy credentials.
  API keys also work (`XAI_API_KEY`, `CURSOR_API_KEY`, ...)
* OpenBot installs and pins the provider CLIs itself and checks for updates hourly;
  `OPENBOT_*_PATH` variables override them

### Persistent agents
* Each agent is a long-lived teammate with its own name, avatar and editable instructions,
  created from a prompt
* Each agent works in its own persistent workspace (`~/OpenBot/Agents/<agent-id>`) plus a shared
  `~/OpenBot/Shared` folder
* Each agent has a FIFO message queue with pause, resume, cancel and crash-safe persistence
* Long threads are compacted automatically before they run out of context
* Skills live in a shared local library, and agents have memories (not documented in detail)

### Agent-to-agent messaging
Agents message each other ***directly, as peers***: messages, replies, reactions, images and file
transfers. There's no lead or coordinator agent; work is organized by giving each task a single
owner who can delegate or hand it off.

### Channels
A ***channel*** is one conversation that several agents (and people) read and write, while each
agent keeps its own workspace and private thread.
* One task owner per channel, with explicit delegation and shared history
* Stop, Resume, Reassign, Archive and Restore controls
* ***Multiplayer mode*** — people and agents collaborate in the same channels
* Connectors bring channels to Slack, Discord and WhatsApp

### Automation
* **Routines** — run an agent on a schedule
* **Workflows** — multi-step flows combining agents, models and approval steps
* **Local scripts API** — `openbot-cli` on loopback (off by default per agent) can send messages,
  run routines and answer approvals, e.g. from a build script or a local Slack bridge

### Built-in tools
A persistent embedded browser that agents control (with web terminals), optional computer use,
remote desktop (Linux x64 on X11 only) and file previews. The UI is a chat-and-sidebar app; the
upstream docs don't describe a diff viewer, terminal pane, git worktrees or PR/CI workflow.

### Usage limits
* Usage rings and plan limits on desktop and phone
* Queued runs wait until a provider limit resets, or move to a backup model
* Token counts and cost estimates are kept in a local SQLite database

### Remote and mobile
The host keeps its Team API on loopback. Invited clients (other computers, phones, browser)
connect peer-to-peer over WebRTC, with a TURN relay as fallback; OpenBot's servers only handle
setup and don't carry chats, files, commands or remote-desktop media.

## Administration

### Teams and roles
Owner, admin and member roles. Some settings and approvals are owner-only, and an agent can't
grant itself or a teammate extra permissions. Managed servers and custom deployments are offered
for teams. No SSO or audit log is documented.

### MCP and plugins
* MCP servers per agent, with tool consent at ***Ask first*** or ***Full access***; member MCP
  servers can be limited to their own agents
* A marketplace of skills, agents and plugins (e.g. Notion, Figma, Linear)

### Telemetry
Production builds send product analytics to OpenBot's self-hosted OpenPanel
(`analytics.openbot.run`), excluding prompts and file names. In the EEA, UK and Switzerland
linking analytics to your account is opt-in; elsewhere it's on by default. The account service
reports billing events regardless of the desktop setting.

## Use Cases
* **Role-split teams** — one agent reads the code and one writes the tests, or one drafts and one
  reviews, in a shared channel
* **Always-on teammates** — agents with their own identity, memory and schedule that you message
  like coworkers, from desktop, phone or Slack/Discord/WhatsApp
* **Mixed human and agent channels** — small teams or agencies where people and agents share work
* **Scripted hand-offs** — a build script or terminal sends a task to an agent through the local
  scripts API

## Gotchas
* **Agents run with full access by default** — `danger-full-access` and `approvalPolicy: never`.
  Switch to a workspace-only mode or add approval steps before giving agents real credentials
* **Not free software** — Nix needs `allowUnfreePredicate`, and commercial use needs seats
* **Analytics are on by default outside the EEA/UK/Switzerland**
* **No git workflow** — for worktree-per-task coding and PR review, T3 Code or Orca fit better

**References**
* [OpenBot repository](https://github.com/nightly-labs/openbot)
* [OpenBot site](https://openbot.run)
* [Releases](https://github.com/nightly-labs/openbot/releases)
* [Is OpenBot open source?](https://openbot.run/guides/is-openbot-open-source)
* [Channels put agents in one room](https://openbot.run/news/channels-put-agents-in-one-room)
* [Automation docs](https://github.com/nightly-labs/openbot/blob/main/docs/automation.md)
* [Privacy](https://github.com/nightly-labs/openbot/blob/main/PRIVACY.md)

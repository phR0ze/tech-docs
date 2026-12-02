# Orca <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Orca is an open-source (`MIT`) "agent IDE" by Stably (`stablyai`). Like
[T3 Code](../t3code/README.md) it doesn't ship a model or its own agent loop; it runs other agents'
CLIs in their own git worktrees, on your existing subscriptions. On top of that it adds a
coordinator/worker orchestration layer, ***bots*** you can call from Slack, Linear or GitHub, and a
mobile app.

**Note:** several unrelated projects are called Orca. This page is about
[`stablyai/orca`](https://github.com/stablyai/orca) at [orca.dev](https://orca.dev).

#### Personal take
* ?

### Quick links
- [.. up dir](..)
- [Install](#install)
- [Features](#features)
  - [Agents](#agents)
  - [Worktrees and workspaces](#worktrees-and-workspaces)
  - [Orchestration](#orchestration)
  - [Agent-to-agent messaging](#agent-to-agent-messaging)
  - [Bots](#bots)
  - [Automations](#automations)
  - [Git and code review](#git-and-code-review)
  - [Built-in tools](#built-in-tools)
  - [Usage limits](#usage-limits)
  - [Where it runs](#where-it-runs)
- [Administration](#administration)
  - [MCP servers](#mcp-servers)
  - [Telemetry](#telemetry)
- [Gotchas](#gotchas)

## Install
Desktop builds for macOS, Windows and Linux, plus iOS and Android companion apps.

```bash
# macOS (Homebrew) - always use the full name, bare `orca` is an unrelated cask
brew install --cask stablyai/orca/orca

# Arch Linux (AUR)
yay -S stably-orca-bin
```

Linux releases ship as an AppImage (self-updating), `.deb` and `.rpm`, for x64 and arm64. On
NixOS the AppImage can be run with `appimage-run`.

## Features
Based on Orca `1.4.214` (December 2026). Orca ships near-daily, so the
[changelog](https://github.com/stablyai/orca/releases) is the real feature list.

### Agents
* Runs any CLI agent; 35+ are built in, including Claude Code, Codex, Cursor, Copilot, OpenCode,
  Grok, Antigravity, Pi, Kiro, Amp, Goose and Hermes Agent
* Each agent can run as the raw CLI in a terminal or in Orca's ***Chat*** view, and a conversation
  can move between the two
* Orca reads each repo's `.claude/` and `.codex/` config, so existing hooks still run. `CLAUDE.md`
  and `AGENTS.md` are left to the agent

### Worktrees and workspaces
* Each task gets its own git worktree, so agents work side by side without touching each other
* A common pattern is racing agents: the same prompt in several worktrees with different agents,
  then keep the best diff and delete the rest
* Setup hooks (e.g. `pnpm install`, `direnv allow`) run after a worktree is created. An
  `orca.yaml` at the repo root holds setup scripts and default tabs, and `.worktreeinclude` lists
  ignored files (e.g. `.env`) to copy into new worktrees
* Agents can set a status comment and card status on their worktree from the CLI:
  ```bash
  orca worktree set --worktree active --comment "fix implemented; running tests" \
    --workspace-status in-progress --json
  ```

### Orchestration
A structured coordinator/worker layer, ***experimental*** — turn it on under
**Settings → Experimental**.
* **Run** — a namespace with the coordinator's inbox
* **Task** — a work item with a spec, dependencies (a DAG) and a status (`pending`, `ready`,
  `dispatched`, `completed`, `failed`, `blocked`)
* **Dispatch** — one attempt of a task on one worker terminal
* **Decision gate** — a coordinator-owned question that blocks a task until resolved

```bash
orca orchestration run-create --objective "Split checkout QA and summarize blockers"
orca orchestration task-create --spec "Audit billing settings for mobile layout" --task-title "Billing audit"
orca orchestration worker-start --task <taskId> --worktree new-child --name billing-audit --agent codex --setup run
```

Workers can be any agent, with a per-worker model and effort for most of them, and can be placed on
a paired server (`--on <server>`). The coordinator ends its turn after starting workers; Orca wakes
it when a worker reports (`worker_done`), asks a question or stops. A worker's permission prompt
goes to you by default, and can optionally be approved by the coordinator.

### Agent-to-agent messaging
* Any agent can mail any other agent's terminal or session directly, with no Run or Task needed:
  ```bash
  orca orchestration send --to <terminal-handle> --subject "<topic>" --body "<message>"
  ```
* Inside a Run, group addresses reach many workers at once: `@all`, `@idle`, `@claude`, `@codex`,
  `@worktree:<id>`
* Mail is a stored inbox, not typed into the agent's input; a chat receives the whole message, a
  terminal agent reads it with `orca orchestration check`
* Messages and bot requests also cross to agents on paired servers (`--on <server>`)

### Bots
***Orca Bots*** are long-running agents you ask from Slack, Linear or GitHub, e.g. to fix a bug
and come back with a tested PR.
* A bot runs on your own Claude Code or Codex, and you can open its work in Orca to review or step in
* Its identity and memory are plain Markdown files (`SOUL.md`, `MEMORY.md`) you can read and edit
* Bots can be scheduled or triggered by events: a PR opening, a failing check, a webhook
* Optional connectors give a bot access to Slack, Linear, GitHub, Google (Gmail, Calendar, Drive,
  Docs, Sheets) and other apps through Composio. GitHub and Linear work is done as you; Slack
  messages come from the bot

### Automations
Scheduled prompts on a repo or existing worktree, e.g. nightly dependency bumps or weekly triage.
A `--precheck` command can skip a run when there's nothing to do.

```bash
orca automations create --name "Weekday triage" --trigger weekdays --time 09:00 \
  --prompt "Triage new issues and summarize blockers" \
  --provider codex --repo my-repo --disabled --json
```

`--trigger` takes presets (`hourly`, `daily`, `weekdays`, `weekly`), cron expressions or simple
RRULEs.

### Git and code review
* Diff viewer with notes on exact changed lines that are sent back to the agent
* Drafted commit messages and PRs from the diff
* Failing CI checks and PR review comments can be sent back to an agent to fix
* GitHub, Linear and Jira issues in one list, with a workspace started from any of them

### Built-in tools
Split panes for agents, terminals, browsers and diffs; a built-in browser with ***Design Mode***
(click an element to send its HTML, styles and selector to the agent); iOS Simulator and Android
emulator control; computer use for desktop apps; Monaco editor; image, PDF and Markdown viewers;
dictation; and a plugin catalog for themes, editors and panels. The `orca` CLI exposes all of it
to agents.

### Usage limits
* Usage bars for Claude Code, Codex, Cursor, Grok, OpenCode Go, Kimi Code, MiniMax and GLM Coding
  Plan, including 5-hour and weekly windows, with a warning at 80%
* Account switcher per provider without logging out
* Estimated cost per model from a local price table

### Where it runs
| Mode | Where files and agents live | Best for
| ---- | --------------------------- | --------
| Local | Your desktop | Day-to-day coding
| SSH target | A remote host over SSH; Orca sets itself up there | Dev boxes, GPU hosts, VPS
| Remote Orca Server | A machine running Orca desktop or `orca serve` | Always-on runtime shared by laptop, browser and phone
| Cloud VM | A disposable VM or container per worktree, from a recipe in `orca.yaml` | Clean, isolated compute per task

Cloud VMs use your own provider account (e.g. Fly, Modal, Vercel Sandbox, Docker); Orca doesn't
sell hosting. A headless Linux server is started with:

```bash
orca-ide serve --bind <server-tailscale-ip> --pairing-address <server-tailscale-ip>
```

The mobile app pairs to a desktop or server through Orca's relay and gets push notifications when
an agent needs you.

## Administration

### MCP servers
MCP servers are added once per host under **Settings → MCP servers** and every agent session on
that host gets them, instead of configuring each agent separately. It accepts a URL, a command, an
`mcpServers` block, or `claude mcp add …` / `codex mcp add …` lines.

### Telemetry
Anonymous product analytics are on by default and sent to PostHog (US). Orca says it never sends
prompts, agent output, file paths, repo names or IP addresses. Turn it off with any of:
* **Settings → Privacy → Share anonymous usage data**
* `DO_NOT_TRACK=1`
* `ORCA_TELEMETRY_DISABLED=1`

There is no machine-wide managed policy like T3 Code's `/etc/t3code/policy.json`.

## Gotchas
* **Orchestration is experimental** — enable it in **Settings → Experimental** first, and check
  `orca status --json` works. The old `orca orchestration run` command is retired and does nothing
* **The Linux CLI is `orca-ide`**, not `orca`
* **Bots and mobile use hosted services** — Slack, Linear and GitHub events arrive through a
  connector service Orca runs, which isn't in the repo, and the phone always connects through
  Orca's relay
* **Claude usage polling** calls `https://api.anthropic.com/api/oauth/usage` with your Claude Code
  login about every 15 minutes. Turn it off under **Settings → Accounts → Claude** (or
  `claudeOAuthUsageEnabled: false`) and Orca falls back to Claude Code's status-line data
* **Hermes Agent in Chat** needs Hermes `0.23.0`+ (`hermes acp`), and Chat isn't available for SSH
  workspaces

**References**
* [Orca repository](https://github.com/stablyai/orca)
* [Orca docs](https://orca.dev/docs)
* [Orchestration](https://orca.dev/docs/cli/orchestration)
* [Bots](https://orca.dev/docs/bots)
* [Ways to run Orca](https://orca.dev/docs/ways-to-run)
* [Privacy & Telemetry](https://orca.dev/docs/telemetry)
* [Better Stack guide to Orca](https://betterstack.com/community/guides/ai/orca-ai/)

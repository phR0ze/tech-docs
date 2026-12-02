# Paseo <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Paseo is an open-source (`Apache-2.0`) "agentic development environment" by Mohamed Boudra
(`getpaseo`), for desktop, mobile, web and the command line. Like [T3 Code](../t3code/README.md)
and [Orca](../orca/README.md) it runs other agents' CLIs on your existing subscriptions, each in its
own git worktree. Its agents can also launch, message and wait on each other across providers,
which makes it the closest match to T3 Code's inter-thread communication. It has no telemetry, is
built by one developer, and is funded by sponsors.

### Quick links
- [.. up dir](..)
- [Install](#install)
  - [NixOS](#nixos)
  - [License](#license)
- [How It Works](#how-it-works)
  - [Daemon and clients](#daemon-and-clients)
  - [Workspaces and worktrees](#workspaces-and-worktrees)
  - [Remote access](#remote-access)
- [Agents](#agents)
  - [Supported agents](#supported-agents)
  - [Permission modes](#permission-modes)
- [Agent-to-agent Communication](#agent-to-agent-communication)
  - [Paseo tools](#paseo-tools)
  - [Message delivery](#message-delivery)
  - [Across machines](#across-machines)
  - [Skills](#skills)
- [Other Features](#other-features)
  - [Git and code review](#git-and-code-review)
  - [Built-in tools](#built-in-tools)
  - [Voice](#voice)
  - [Usage limits](#usage-limits)
  - [Schedules and heartbeats](#schedules-and-heartbeats)
  - [Hub](#hub)
  - [Plugins and SDK](#plugins-and-sdk)
  - [Privacy](#privacy)
- [Paseo vs T3 Code](#paseo-vs-t3-code)
  - [Messaging](#messaging)
  - [Where each is stronger](#where-each-is-stronger)
- [Use Cases](#use-cases)
- [Gotchas](#gotchas)

## Install
Based on Paseo `v0.18.2` (30 November 2026). Releases ship every few days, on Stable and Beta
channels.

| Platform | Packages
| -------- | --------
| macOS | dmg/zip, Apple silicon and Intel
| Windows | exe, x64 and arm64
| Linux | AppImage, `.deb`, `.rpm`, tar.gz (x64 only)
| iOS / Android | App Store (TestFlight for beta), APK on GitHub releases
| Server | `npm install -g @getpaseo/cli`, Docker image `ghcr.io/getpaseo/paseo`

The desktop app starts its own daemon, so there's nothing else to install. On a server or VM, run
the daemon from the CLI:

```bash
npm install -g @getpaseo/cli
paseo                          # starts the daemon, asks whether to enable the relay
```

You still need at least one agent CLI installed and signed in; Paseo doesn't manage provider
credentials.

### NixOS
The repo's `flake.nix` provides `packages.default` (the daemon), `packages.desktop` and a NixOS
module, `nixosModules.paseo` (`services.paseo.*`). The module binds to `127.0.0.1:6767` and runs as
its own `paseo` user, but `services.paseo.relay.enable` defaults to `true` (the hosted relay), unlike
a fresh install, which keeps the relay off. Set it to `false` if you connect over Tailscale or SSH.

### License
The license changed twice in 2026:

| Date | License
| ---- | -------
| 2026-02-05 | `MIT`
| 2026-02-25 | `AGPL-3.0`
| 2026-08-27 | `Apache-2.0` (current)

Older roundups that call Paseo AGPL are describing the February–August license. GitHub shows the
license as "Other" because the `LICENSE` file has a short header about third-party components
before the Apache text.

## How It Works

### Daemon and clients
* **Daemon** — a local server that owns every agent, terminal and workspace, listening on
  `127.0.0.1:6767` by default. Agents keep running when every client is closed
* **Clients** — Electron desktop app, Expo app for iOS, Android and web, the `paseo` CLI, and a
  TypeScript SDK. All of them connect to any daemon the same way, and the mobile app is the full
  app rather than a remote control
* **Config** — `~/.paseo/config.json` (`$PASEO_HOME`), edited directly or with
  `paseo daemon config set`

### Workspaces and worktrees
* A ***workspace*** is one directory on one daemon. When you create one you choose its
  ***isolation***: the project directory, a new git worktree, or an existing worktree
* New worktrees go under `$PASEO_HOME/worktrees` (`worktrees.root` changes it), branching off,
  checking out a branch, or checking out a PR
* `paseo.json` in the repo defines `worktree.setup` and `teardown` scripts plus named `scripts`; a
  script marked as a service gets a port and a proxy URL. `.worktreeinclude` copies gitignored files
  such as `.env` into new worktrees
* Setup scripts from fork PRs need explicit approval before they run

### Remote access
| Method | Notes
| ------ | -----
| Direct TCP | LAN, Tailscale or another VPN
| SSH | Uses your local OpenSSH with keys (`ssh://`); doesn't install or start the remote daemon
| Relay | Optional, end-to-end encrypted (Noise NK). Off by default; `paseo daemon pair` turns it on and shows a QR code. Self-hostable with `PASEO_RELAY_ENDPOINT`

Set a daemon password (`paseo daemon set-password` or `PASEO_PASSWORD`) before exposing the daemon
beyond loopback.

## Agents

### Supported agents
| Type | Agents
| ---- | ------
| Built in | Claude Code (CLI plus Claude Agent SDK, on your normal plan limits), Codex (app-server), OpenCode, Pi, GitHub Copilot (ACP)
| Plugin providers | Antigravity, Muse Code, fx, Hoplite
| ACP catalog | 40+, e.g. Cursor, Gemini CLI, [Hermes Agent](../../harness/hermes/README.md), Kimi, Qwen, Amp, Cline, Kiro, goose, Mistral Vibe, Factory Droid
| Custom | Any ACP agent via `extends: "acp"` in `config.json`

Each agent's own MCP servers and skills stay intact; Paseo adds its tools on top. ***Profiles***
bundle a provider, model and "When to use" notes, which orchestrating agents read when choosing a
worker.

### Permission modes
Permission prompts appear in every client, and can be answered by a person, by a parent agent
(`respond_to_permission`), or from the CLI (`paseo permit ls`, `paseo permit allow <id>`,
`paseo permit deny <id>`).

Defaults are in between "ask everything" and "full access":
* **Claude Code** — `auto` (a model classifier reviews prompts); also `plan`, `default` (always ask),
  `acceptEdits` and `bypassPermissions`
* **Codex** — `auto-review`; also `auto` and `full-access`

## Agent-to-agent Communication
Agents launch, message, read and wait on other agents as ***peers***. Any agent can message any
other on the same host by its ID, "including with agents they did not launch", and across
providers (Claude Code planning, Codex implementing). There are two ways in, with the same result:
* **Paseo tools** — tools injected into each agent
* **CLI** — any agent with a shell can run `paseo`; the daemon identifies the caller through
  `PASEO_AGENT_ID`, so workers it starts become its subagents

Replies aren't automatic: include the sender's ID in a message if you want an answer back.

### Paseo tools
On by default (`daemon.tools.enabled`, or **Settings → Host → Tools & prompts**). Providers that
accept native tools get them directly; the rest get an MCP server at `/mcp/agents`.

| Group | Tools
| ----- | -----
| Agents | `create_agent`, `send_agent_prompt`, `get_agent_status`, `get_agent_activity`, `list_agents`, `cancel_agent`, `kill_agent`, `archive_agent`, `set_agent_mode`
| Workspaces | `create_workspace`, `list_workspaces`, `archive_workspace`, workspace scripts
| Terminals | `create_terminal`, `capture_terminal`, `send_terminal_keys`
| Schedules | `create_schedule`, `create_heartbeat`, `run_schedule_once`, ...
| PRs | `subscribe_change_request` (watch a PR or MR)
| Permissions | `list_pending_permissions`, `respond_to_permission`
| Browser | `browser_*`, off by default

Tool groups can be switched off under `daemon.tools.groups`, and per provider with
`agents.providers.<id>.paseoTools`. The docs warn this is "not a security boundary" for an agent
with shell access.

```bash
paseo run --provider codex/gpt-5.5 --worktree feature-x "implement feature X"
paseo ls                                  # list agents
paseo send <id> "also add tests"          # message an agent
paseo logs <id> --tail 50                 # read its timeline
paseo wait <id> --timeout 30m             # wait for it to finish
```

### Message delivery
Unlike most orchestrators, the sender chooses what happens if the target is busy:

| Behavior | What happens | Default for
| -------- | ------------ | -----------
| `queue` | Waits for the target's current turn to end, then arrives as a new turn | Messages from agents
| `steer` | Added to the running turn (falls back to interrupt if the agent can't steer) |
| `interrupt` | Stops the running turn and starts a new one with the message | Messages from people, the CLI, Hub

Queues are saved to disk in order, up to 100 messages per agent. Parents are notified when a child
finishes, errors or hits a permission prompt (`notifyOnFinish`, on by default), and can answer that
prompt for it.

Reading another agent: `get_agent_activity` returns "a curated summary" of its recent timeline, and
`paseo logs <id>` returns the full timeline.

### Across machines
After `paseo host add`, agents can create, prompt and monitor agents on other connected daemons
(added in `0.13.0`), and the CLI reaches any daemon with `--host` (`host:port`, `ssh://` or a relay
link). Some public docs still say the injected tools only work on the agent's own host; the source
and changelog say otherwise. Remote launches need an explicit workspace and provider/model, and a
call can't hop on to a second host.

### Skills
Optional skills (`npx skills add getpaseo/paseo`) wrap common patterns:
* `/paseo-handoff` — hand work from one agent to another, e.g. plan with Claude, implement with Codex
* `/paseo-advisor` — ask a second agent for an opinion without handing off the work
* `/paseo-committee` — two contrasting agents do root-cause analysis and produce a plan

## Other Features

### Git and code review
* Changes pane with inline review comments, and **Send feedback** to an agent
* PR panel that attaches comments, reviews and failed check logs to a chat, failing checks first;
  generated PR drafts
* Agents can watch a PR or MR and react to new reviews or checks
* Forges: GitHub (`gh`), GitLab (`glab`), Gitea, Forgejo and Codeberg (`tea`)
* `daemon.autoArchiveAfterMerge` (off by default) archives a workspace once its PR merges

### Built-in tools
Editor and file explorer, terminals (also on mobile), split panes, and a browser in the desktop app
whose logged-in tabs agents can use. Undo is ***Rewind*** of the latest turn; there are no file
checkpoints. Notifications use the OS on desktop and web, and Expo push on mobile.

### Voice
Local by default: speech-to-text (`parakeet-tdt-0.6b-v2`, English) and text-to-speech (Kokoro) run
on the CPU via ONNX, with OpenAI as an option. Dictation is on by default. ***Voice mode*** (off by
default) is a hands-free conversation with a hidden agent (Claude Haiku by default) that can launch
and steer your other agents.

### Usage limits
`paseo usage` and a Usage panel show plan quotas and forecasts for Claude, Codex, Copilot, Cursor,
Antigravity and OpenRouter (`daemon.usage.enabled`, on by default). There's no per-agent token or
cost accounting. The Claude numbers come from an undocumented endpoint.

### Schedules and heartbeats
* **Schedules** — start a new agent on a cron or interval
  (`paseo schedule create --every 30m`), with `--max-runs` and `--expires-in`
* **Heartbeats** — re-prompt the same agent on an interval

Agents can create both themselves through the Paseo tools.

### Hub
***Paseo Hub*** is an optional, separate service above your daemons that starts agents from
GitHub, Linear, Slack, Discord, schedules or webhooks. Triggers live in `.paseo/triggers/*.yml` and
deploy with `paseo hub deploy`. Hosted at `hub.paseo.sh` (free tier, paid Pro) or self-hosted with
`npx @getpaseo/hub`. A daemon has to grant it `hub.execute`, and Hub doesn't sandbox agents.

### Plugins and SDK
* **Plugins** run in the daemon and show up in every client: screens, panels, slash commands,
  themes, agent lifecycle hooks, and new providers. `paseo plugin add owner/slug`
* **TypeScript SDK** — `@getpaseo/client` for dashboards, issue integrations or your own
  orchestration

### Privacy
"It does not send us analytics, telemetry, advertising identifiers, or crash reports." The only
call home is the desktop update check to GitHub Releases, and no account is needed. Mobile push goes
through Expo's push service, and Hub needs an account.

## Paseo vs T3 Code
Paseo is the orchestrator closest to [T3 Code](../t3code/README.md): both run other agents' CLIs on
your existing subscriptions, give each task a worktree, run on desktop, phone, web and CLI, and let
agents talk to each other as peers across providers and machines. The full side-by-side table is
on the [Orchestrators](../README.md#feature-comparison) page.

### Messaging
| | T3 Code | Paseo
| - | ------- | -----
| Who can message whom | Any thread to any thread | Any agent to any agent, by ID
| Delivery | Arrives as a new turn in the target thread | Sender picks `queue` (default from agents), `steer` or `interrupt`; queues persist on disk
| Reading another agent | Full conversation | Curated summary (`get_agent_activity`), full timeline from `paseo logs`
| Waiting | Launch a thread and wait on it | `paseo wait`, plus automatic notice to the parent on finish, error or permission prompt
| Child permission prompts | Answered in the child's thread | Can be answered by the parent agent
| Across machines | Linked machines | Connected hosts (`paseo host add`), CLI `--host`
| Interface | Built into T3 | Injected tools or MCP, plus the `paseo` CLI and SDK

### Where each is stronger
* **T3 Code**
  * Reads another thread's full conversation directly
  * Wider git workflow: PR create, review and merge, CI reruns, more forges (Bitbucket, Azure
    DevOps) and Linear issues
  * Per-turn checkpoints, where Paseo only rewinds the latest turn
  * A locked machine-wide managed policy for admins
  * HTML and chart rendering, device screenshots
* **Paseo**
  * Control over delivery (queue, steer, interrupt) and a persistent message queue
  * Parents hear about and can answer their children's permission prompts
  * Schedules and heartbeats agents can create themselves, and Hub triggers from GitHub, Linear,
    Slack and Discord
  * Local speech-to-text and text-to-speech, plus a hands-free voice mode
  * No telemetry at all, `Apache-2.0`, and a NixOS module
  * Plugins that render on every client, and a TypeScript SDK

## Use Cases
* **Plan with one agent, build with another** — `/paseo-handoff` from Claude Code to Codex, or an
  advisor agent for a second opinion
* **Lead and workers** — a lead agent starts workers in worktrees, gets notified when they finish
  and answers their permission prompts
* **Home server agents** — the daemon on a server or the NixOS module, with the phone and laptop
  connecting over Tailscale or SSH
* **Event-driven agents** — Hub starts agents from issues, PR reviews or Slack messages

## Gotchas
* **The relay default differs on NixOS** — the module turns the hosted relay on unless you set
  `services.paseo.relay.enable = false`
* **No password by default** — anything that can reach the daemon port controls it, and clients can
  read any file the daemon user can read. Keep it on loopback or set a password
* **Plugins are unsandboxed** — `paseo plugin add` means "I trust this codebase"
* **Tool limits aren't security** — disabling Paseo tools for a provider doesn't stop an agent with
  a shell from running `paseo` itself
* **One maintainer** — a fast-moving project built by one person; check the changelog before
  upgrading
* **Mixed docs on cross-host tools** — see [Across machines](#across-machines)

**References**
* [Paseo repository](https://github.com/getpaseo/paseo)
* [Paseo site](https://paseo.sh)
* [Docs](https://paseo.sh/docs)
* [Orchestration docs source](https://github.com/getpaseo/paseo/blob/main/public-docs/orchestration.md)
* [CLI reference source](https://github.com/getpaseo/paseo/blob/main/public-docs/cli.md)
* [Security policy](https://github.com/getpaseo/paseo/blob/main/SECURITY.md)
* [Changelog](https://github.com/getpaseo/paseo/blob/main/CHANGELOG.md)
* [Paseo relay](https://github.com/getpaseo/paseo-relay)

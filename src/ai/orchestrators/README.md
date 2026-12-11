# Orchestrators <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

Tracking AI orchestrators: tools that sit above individual models and agent harnesses to run,
coordinate and supervise many agent sessions at once.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Orchestrator vs harness](#orchestrator-vs-harness)
  - [Summary](#summary)
- [Comparison](#comparison)
  - [Core difference](#core-difference)
  - [Feature comparison](#feature-comparison)
  - [Running harnesses](#running-harnesses)
  - [When each fits](#when-each-fits)

### Linked pages
- [T3 Code](t3code/README.md)
- [Orca](orca/README.md)
- [OpenBot](openbot/README.md)
- [Claude Duet](claude_duet/README.md)
- [Herdr](herdr/README.md)
- [Paseo](paseo/README.md)

## Overview

### Orchestrator vs harness
A ***harness*** (see [Harness](../harness/README.md)) is the agent loop wrapped around a model:
Claude Code, Codex, OpenCode, [Hermes Agent](../harness/hermes/README.md) and so on. It owns
the prompt, tools and context for a single session.

An ***orchestrator*** works one level up. It drives one or more harnesses or agents, and adds
things a single session doesn't have:
* Many parallel threads or subagents, often isolated in their own git worktrees
* A persistent UI or messaging front end you can check in on from anywhere
* Scheduling, long-term memory, and hand-off between agents or providers
* Bring your own subscription: they typically drive the harness CLIs you're already signed in to
  rather than reselling tokens

A harness can have its own subagents (Hermes Agent and Claude Code both do) and still not be an
orchestrator: the line is whether it coordinates *other* agents, or only copies of itself.

### Summary

| Orchestrator                 | Maker                       | License                                     | Front end                                                        | Drives                                       | Best for                                                                        |
| ---------------------------- | --------------------------- | ------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------- |
| [T3 Code](t3code/README.md)  | Ping (`pingdotgg`)          | Open source                                 | Desktop app, iOS/Android apps, `t3` CLI, browser                 | Other agents' CLIs (Claude Code, Codex, ...) | Threads that talk to each other directly; coding work on existing subscriptions |
| [Orca](orca/README.md)       | Stably (`stablyai`)         | `MIT`                                       | Desktop app, mobile app, `orca` CLI, bots in Slack/Linear/GitHub | Other agents' CLIs (35+)                     | Coordinating many coding agents, with bots and remote compute                   |
| [OpenBot](openbot/README.md) | Nightly Labs                | `PolyForm Noncommercial` (source-available) | Desktop app, mobile, browser, Slack/Discord/WhatsApp             | Other agents (Codex, Claude Code, ACP CLIs)  | Persistent agent teammates that share channels with each other and people       |
| [Herdr](herdr/README.md)     | Herdr, Inc. (`herdrdev`)    | `Apache-2.0`                                | Native desktop app, mobile app, `hc` CLI, SSH machines           | Other agents' CLIs, each in a terminal pane  | Terminal-based agents that keep running in a background server, across machines |
| [Paseo](paseo/README.md)     | Mohamed Boudra (`getpaseo`) | `Apache-2.0`                                | Desktop app, iOS/Android apps, web, `paseo` CLI, TypeScript SDK  | Other agents' CLIs, plus 40+ ACP agents      | Agents that message each other as peers, with no telemetry and a NixOS module   |

## Comparison
As of December 2026, comparing T3 Code `0.1.13`, Orca `1.4.214`, OpenBot `0.81.3`, the Herdr
desktop app (herdr-core `0.1.23`) and Paseo `0.18.2`.
This comes from each project's source and docs, not hands-on use, and all of them move fast.

### Core difference
* **T3 Code** orchestrates *other* agents. Its standout feature is ***inter-thread
  communication***: any thread can read, message, launch or wait on any other thread directly, even
  when they run different agents (Claude Code talking to Codex) or live on different machines. It
  also adds worktrees, PRs, previews and limit tracking around the harness you already pay for,
  and learns nothing on its own
* **Orca** orchestrates *other* agents like T3 Code, but leans further into multi-agent work: a
  coordinator/worker layer with tasks and inboxes, bots you call from Slack, Linear or GitHub,
  and remote or per-worktree cloud compute
* **OpenBot** is organized around ***persistent agents*** rather than coding tasks: named
  teammates with their own workspace, queue and instructions, who message each other as peers and
  share channels with people. It has no git worktree or PR workflow, and it isn't open source
* **Herdr** is the lightest option: a native app over a background server (***herdr-core***)
  where agents live in real terminals and keep running when the window closes. Agents report
  whether they're working, blocked or done, and a lead agent drives helpers with `hc run`,
  `hc send` and `hc wait`. The UI is built from mods agents can rewrite. No PRs or usage tracking
* **Paseo** is the closest to T3 Code: agents launch, message and wait on each other as peers,
  across providers and connected hosts, and the sender chooses whether a message queues, steers
  or interrupts the target. A background daemon serves desktop, phone, web and CLI clients, with
  no telemetry

### Feature comparison

| Area                         | T3 Code                                                                                  | Orca                                                                                                                   | OpenBot                                                                                | Herdr                                                                                                      | Paseo                                                                                                                             |
| ---------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Agent-to-agent messaging** | **Direct: any thread can read, message or launch any other, across agents and machines** | Direct: inbox mail to any agent terminal or group (`@all`, `@codex`), across paired servers                            | Direct: peer messages, replies and file transfers; shared channels with one task owner | Parent/helper: agents start helpers with `hc run`, helpers report back with `hc send`, across SSH machines | Direct: any agent can launch, message, read or wait on any other, across providers and connected hosts; queue, steer or interrupt |
| Who does the work            | Other agents' CLIs                                                                       | Other agents' CLIs, in a terminal or Chat view                                                                         | Other agents (Codex App Server, Claude Agent SDK, ACP CLIs)                            | Other agents' CLIs, each in a real terminal pane                                                           | Other agents' CLIs, plus 40+ ACP agents                                                                                           |
| Learning over time           | None of its own; lists the harness's skills in the `/` menu but never creates them       | None for coding agents; bots keep editable `SOUL.md` and `MEMORY.md`                                                   | Per-agent instructions, memories and a shared skill library                            | None of its own                                                                                            | None of its own                                                                                                                   |
| Git and code review          | Strong: worktree per thread, PRs, CI, many forges                                        | Strong: worktree per task, line notes on diffs, drafted commits and PRs, CI and review comments sent back to the agent | None documented                                                                        | Worktree mod with branch and ahead/behind in the sidebar, Changes diff panel; no PR, CI or review          | Good: worktree per workspace, setup scripts, inline review comments, PR panel with checks and reviews, GitHub/GitLab/Forgejo      |
| Parallel agents              | Cross-provider delegation, workflows, scheduled tasks                                    | Coordinator/worker Runs with a task DAG and decision gates (experimental), automations                                 | Persistent agents with their own queues, workflows with approval steps                 | Spaces, tabs and panes; agents start helper agents                                                         | Workspaces with worktrees; agents start workers and are notified when they finish                                                 |
| Working until done           | Manual, or via a workflow                                                                | Supervised coordinator, woken when workers report                                                                      | Queued runs, workflows                                                                 | `hc wait [--children all]`                                                                                 | `paseo wait`, finish notifications, heartbeats                                                                                    |
| Seeing results               | Preview browser, HTML/chart rendering, device screenshots                                | Browser with Design Mode, mobile emulators, computer use                                                               | Agent-controlled browser, computer use, remote desktop, file previews                  | Terminals, plus Files and Changes panels                                                                   | Desktop browser agents can drive, service URLs per worktree                                                                       |
| Voice                        | Dictation                                                                                | Dictation                                                                                                              | Not documented                                                                         | Dictation in the mobile app                                                                                | Local dictation and text-to-speech, hands-free voice mode                                                                         |
| Where you use it             | Desktop, iOS/Android apps, web, `t3` CLI, remote over SSH/Tailscale/relay                | Desktop, mobile app, `orca` CLI, SSH, Remote Orca Server, per-worktree cloud VMs                                       | Desktop, mobile, browser client, headless server/Docker, Slack/Discord/WhatsApp        | Desktop, mobile app over SSH, remote machines over SSH in one sidebar                                      | Desktop, iOS/Android apps, web, `paseo` CLI, remote over TCP/SSH/E2E relay, Docker, NixOS module                                  |
| Personality                  | Themes only                                                                              | Theme plugins; bots have `SOUL.md`                                                                                     | Named agents with avatars and instructions                                             | Themes, plus mods and layouts that reshape the whole UI                                                    | Themes via plugins                                                                                                                |
| Undoing changes              | Checkpoint per turn                                                                      | Git worktrees only; no per-turn checkpoint documented                                                                  | Not documented                                                                         | None; agents survive app restarts but not reboots                                                          | Rewind of the latest turn only                                                                                                    |
| Admin control                | Strong: locked machine-wide policy                                                       | Settings only, no machine-wide policy                                                                                  | Owner/admin/member roles, MCP consent levels                                           | Config files only                                                                                          | Daemon password and permission grants; no machine-wide policy                                                                     |
| Usage and limits             | Claude/Codex plan-limit bars, account load balancing                                     | Usage bars for 8 providers, account switching, estimated cost                                                          | Usage rings, queue until reset or fall back to a backup model, local cost estimates    | None                                                                                                       | Quota bars and forecasts for 6 providers; no cost tracking                                                                        |
| Extending it                 | MCP, plus whatever the underlying agent supports                                         | MCP added once per host for every agent, plugins, CLI skills                                                           | MCP per agent, marketplace of skills/agents/plugins, local scripts API                 | JavaScript mods, OpenRPC API, `hc` agent skill; no MCP                                                     | Plugins on every client, TypeScript SDK, MCP endpoint, skills, Hub triggers                                                       |
| Telemetry                    | Product analytics, can be turned off by policy                                           | Anonymous PostHog analytics, opt-out (`DO_NOT_TRACK=1`)                                                                | OpenPanel analytics, opt-in in EEA/UK/CH, on by default elsewhere                      | Daily usage report on by default, opt-out (`DO_NOT_TRACK=1`); never sends terminal content or prompts      | None                                                                                                                              |

### Running harnesses
All of these orchestrators run harnesses as their workers, including ones with their own agent loop such
as [Hermes Agent](../harness/hermes/README.md):
* **Orca** documents running Hermes in a terminal or in its Chat view over `hermes acp` (Hermes
  `0.23.0`+)
* **OpenBot** lists Hermes among its ACP agents (`hermes acp`)
* **Herdr** runs Hermes like any terminal program. The app has no Hermes integration or ACP, so
  Hermes shows no state unless it reports OSC 7501 (the separate Herdr TUI does have a Hermes
  integration)
* **Paseo** lists Hermes Agent in its ACP catalog
* **T3 Code** can run ACP agents, so Hermes could in principle run inside it via `hermes-acp`.
  This is untested

### When each fits
* **T3 Code** — multi-agent work where threads need to talk to each other directly, and repo and
  coding work on existing Claude or Codex subscriptions, where you want worktrees, PRs, previews
  and limit tracking around them
* **Orca** — coding work on existing subscriptions where you want many agents coordinated, bots
  reachable from Slack/Linear/GitHub, a phone app, or work spread over SSH hosts, servers and
  cloud VMs
* **OpenBot** — a standing team of named agents (and people) who work in shared channels, message
  each other directly and run on schedules, where a git/PR workflow isn't the point. Check the
  non-commercial license before using it at work
* **Herdr** — you want agents in real terminals that keep running when you close the app, one
  sidebar across your laptop, servers and phone, and a UI you can reshape with mods, without PR or
  usage features
* **Paseo** — the T3 Code use case, plus control over how messages reach busy agents,
  scheduled agents, local voice and no telemetry; fits a NixOS home server with phone access

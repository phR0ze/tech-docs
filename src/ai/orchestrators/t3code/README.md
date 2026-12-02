# T3 Code <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

T3 Code is an open-source orchestrator for coding agents by Ping (`pingdotgg`). It doesn't ship a
model or its own agent loop; instead it runs other agents' CLIs, so you keep each agent's own
features (e.g. Claude Code's memory, skills, plugins and hooks) and usage runs on your existing
subscriptions. Its standout feature is direct communication between threads, even across
different agents and machines. It positions itself as a bring-your-own-subscription alternative to the Claude
Desktop and Codex apps.

#### Personal take
Focused on code development not personal tasks

* Fantastic inter thread communication
* Fantastic dictation functionality
* Fantastic git integration
* Fantastic remote peer capabilities
* Fantastic project organizational construct
* No self learning capabilties
* No personal tasks functionality

### Quick links
- [.. up dir](..)
- [Features](#features)
  - [Inter-thread communication](#inter-thread-communication)
  - [Agents](#agents)
  - [Threads and delegation](#threads-and-delegation)
  - [Git and code review](#git-and-code-review)
  - [Built-in tools](#built-in-tools)
  - [Usage limits](#usage-limits)
  - [Access](#access)
- [Administration](#administration)
  - [Managed policy](#managed-policy)
  - [Telemetry](#telemetry)
- [Gotchas](#gotchas)
- [T3 Code vs Orca](#t3-code-vs-orca)
  - [Messaging](#messaging)
  - [Where each is stronger](#where-each-is-stronger)

## Features
Based on T3 Code `0.1.13` (December 2026).

### Inter-thread communication
T3 Code's standout feature. Any thread can talk to any other thread directly:
* **Read** another thread's conversation before acting on it
* **Message** a running thread, which picks the message up as a new turn
* **Launch** new threads and **wait** on them to finish
* Works across agents (a Claude Code thread can message a Codex thread) and across linked machines

Most orchestrators only coordinate top-down (parent steers child) or through a shared task board.
T3 lets threads act as peers, so independent sessions can hand off work, ask each other questions
and pass research between them. [Orca](../orca/README.md#agent-to-agent-messaging) is the closest
match; see [T3 Code vs Orca](#t3-code-vs-orca) for how the two differ.
[Paseo](../paseo/README.md) is equally close, and adds a choice of queue, steer or interrupt for
busy targets; see [Paseo vs T3 Code](../paseo/README.md#paseo-vs-t3-code).

### Agents
Claude Code, Codex, OpenCode, Cursor, Kiro, Pi, Grok and Antigravity, plus agents from the ACP
registry.

### Threads and delegation
* Many agent threads run in parallel, grouped by project
* A thread can delegate to a sub-agent on a different provider or model
* Multi-agent workflows and scheduled tasks are built in
* Undo is a checkpoint per turn

### Git and code review
* A git worktree per thread, each on its own branch in a separate working directory
* PR create, review and merge, CI logs and reruns, and review guides
* Works with GitHub, GitLab, Forgejo, Bitbucket, Azure DevOps and others, plus Linear issues
* New worktrees need a per-project setup script so they get dependencies and env files

### Built-in tools
File browser, editor, diff view, terminal, dictation, preview browser, HTML and chart rendering,
and device screenshots.

### Usage limits
* Plan-limit bars for Claude and Codex (5-hour and weekly)
* Load balancing across accounts
* Automatic retry once a limit resets

### Access
* Desktop app, web app and `t3` CLI
* iOS and Android apps: start runs, browse files, review diffs, run git actions and open a native
  terminal. They connect to your computer over T3 Connect, or by pairing over your LAN or
  Tailscale, so that machine has to stay on and reachable
* Remote servers over SSH, Tailscale or pairing, and an optional T3 Connect relay

**Note:** store builds of the phone apps can lag the server and refuse to connect to a newer
protocol; check the project's updating guide if pairing fails.

## Administration

### Managed policy
A machine-wide managed policy at `/etc/t3code/policy.json` can lock settings, set defaults, limit
which agents run, and turn off telemetry, remote clients and relays.

```bash
t3 policy check      # validate the policy
t3 policy show       # show the effective policy
t3 policy settings   # list settings the policy can control
```

T3 only reads the policy at startup, so restart it after changing the policy.

### Telemetry
T3 Code has product analytics, which the managed policy can turn off.

## Gotchas
* **`agentFeedback` is not self-learning** — the setting (`off` / `on-request` / `auto`) only lets
  agents send bug reports about T3 itself to the T3 developers
* **Claude usage bars need a normal `claude /login`** — a token from `claude setup-token`
  (`CLAUDE_CODE_OAUTH_TOKEN`) only has inference access, so the limits show as unavailable
* **Idle threads auto-settle after 7 days** — controlled by the server setting
  `sidebarAutoSettleAfterDays` (`1`–`90`, or `null` for never). It can be set as an unlocked
  policy default:
  ```json
  { "settings": { "sidebarAutoSettleAfterDays": { "value": null, "locked": false } } }
  ```

## T3 Code vs Orca
[Orca](../orca/README.md) is T3 Code's closest alternative: both are orchestrators that run other
agents' CLIs on your existing subscriptions, give each task its own git worktree, and let agents
message each other directly. The full side-by-side table is on the
[Orchestrators](../README.md#feature-comparison) page.

### Messaging
| | T3 Code | Orca
| - | ------- | ----
| Who can message whom | Any thread to any thread | Any agent terminal or session to any other
| Delivery | Arrives as a new turn in the target thread | Stored in an inbox; a chat gets the whole message, a terminal agent reads it with `orca orchestration check`
| Reading another agent | Can read another thread's full conversation | Not documented
| Group addresses | None | Inside a Run: `@all`, `@idle`, `@claude`, `@codex`, `@worktree:<id>`
| Across machines | Linked machines | Paired servers (`--on <server>`)
| Structure | Peers, plus delegation and workflows | Peers, plus an experimental coordinator/worker layer with a task DAG and decision gates

### Where each is stronger
* **T3 Code**
  * Messages land as a turn, so the target acts on them without polling an inbox
  * Can read another thread's history before acting on it
  * Per-turn checkpoints for undo
  * A locked machine-wide managed policy for admins
* **Orca**
  * Structured orchestration: Runs, Tasks with dependencies, worker dispatch and decision gates
  * Bots you call from Slack, Linear or GitHub, with scheduled and event triggers
  * More places to run: Remote Orca Server, and a disposable cloud VM per worktree
  * Built-in browser Design Mode, mobile emulators and computer use
  * MCP servers configured once per host for every agent

**References**
* [T3 Code repository](https://github.com/pingdotgg/t3code)
* [A deep dive into T3 Code](https://flaviocopes.com/t3-code)
* [Better Stack guide to T3 Code](https://betterstack.com/community/guides/ai/t3-code/)

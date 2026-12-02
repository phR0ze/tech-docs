# Herdr <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Herdr is an open-source (`Apache-2.0`) desktop app by Herdr, Inc. (`herdrdev`) for running coding
agents in real terminals: "a native app for running coding agents". Like
[T3 Code](../t3code/README.md) and [Orca](../orca/README.md) it runs other agents' CLIs on your
existing subscriptions. What sets it apart: everything runs in a separate background server,
***herdr-core***, so agents keep running when the window closes, and the whole UI is built from
mods that agents can rewrite ("Made for your agents. Remade by them.").

**Note:** Herdr, Inc. also makes ***Herdr TUI*** ([`herdrdev/herdr`](https://github.com/herdrdev/herdr)),
the original terminal multiplexer with its own server. It's a separate program and the two don't
share agents. This page covers the desktop app; see [Desktop app vs Herdr TUI](#desktop-app-vs-herdr-tui).

#### Personal take
* Has the thread to thread comms that t3 has
* Doesn't have any must have features that t3 doesn't
* Only unique offerings are its flexibility in changing layout and UI, but I don't need this

### Quick links
- [.. up dir](..)
- [Install](#install)
- [How It Works](#how-it-works)
  - [herdr-core](#herdr-core)
  - [Spaces, tabs and panes](#spaces-tabs-and-panes)
  - [Agent states](#agent-states)
  - [Remote machines and mobile](#remote-machines-and-mobile)
- [Agents](#agents)
  - [Running agents](#running-agents)
  - [Status and resume](#status-and-resume)
- [Agent-to-agent Communication](#agent-to-agent-communication)
  - [hc commands](#hc-commands)
  - [Example](#example)
- [Other Features](#other-features)
  - [Git worktrees](#git-worktrees)
  - [Mods and layouts](#mods-and-layouts)
  - [Notifications](#notifications)
  - [Configuration](#configuration)
  - [Telemetry](#telemetry)
- [Desktop app vs Herdr TUI](#desktop-app-vs-herdr-tui)
- [Use Cases](#use-cases)
- [Gotchas](#gotchas)

## Install
Based on herdr-core `0.1.23` (1 December 2026). The app itself has no published version or
changelog.

| Platform | Support
| -------- | -------
| Linux | x86_64 and arm64; needs a desktop session and a working Vulkan driver
| macOS | Apple silicon only (Intel Macs must build from source)
| Windows | x86_64

```bash
# macOS and Linux
curl -fsSL https://releases.herdr.dev/app/install.sh | sh

# macOS alternative
brew install --cask herdr-app
```

```powershell
# Windows
irm https://releases.herdr.dev/app/install.ps1 | iex
```

The installer puts the app in `~/.local/bin`, installs herdr-core if it's missing, and the app
updates itself. There's no Nix package, AppImage, deb or Flatpak; on NixOS that means the install
script, untested here. It's free and needs no account.

## How It Works

### herdr-core
herdr-core (`hc`) is a small server on your machine, "not in the window". It owns every terminal and
agent, so quitting, updating or crashing the app leaves them running. The app is only a front end
("Core draws nothing").
* Runs as a `systemd` or `launchd` service; on macOS it's a separate "Herdr Core" app
* OpenRPC API (`hc schema` prints it); `hc connect` carries the protocol over stdin/stdout or SSH
* The app is native Rust drawn with GPUI, not Electron or Tauri

### Spaces, tabs and panes
* **Space** — one machine, usually one repo
* **Tab** — a group of panes in a space. Tabs can be ***settled***: put away but still running
* **Pane** — a terminal, or a mod panel
* **Files** and **Changes** panels sit beside the panes in the default layout; Changes shows a diff

There's no chat view, built-in browser or full editor: agents run in real terminals.

### Agent states
The Agents sidebar shows each agent's state, in this priority order:

| State | Meaning
| ----- | -------
| `blocked` | Waiting for you
| `done` | Finished while you weren't looking
| `working` | Still busy
| `idle` | Not working, or done and already seen

Helper agents that have no pane open in a ***peek*** over the current tab. Ctrl-click (Cmd-click on
macOS) an address like `t7` or `vps/t7` to open it.

### Remote machines and mobile
* **Remote machines** — added over SSH (`hc machine add`, or Settings → Machines), including WSL via
  `--via`. They join the same sidebar and keep running while your laptop sleeps. On a remote Linux
  box, enable lingering (`loginctl enable-linger <username>`) or programs stop at logout
* **Shared state** — spaces, tabs and splits live in each machine's core, so every connected screen
  sees the same structure and live terminals but keeps its own focus and zoom. No cloud sync
* **Mobile** — free iPhone, iPad and Android app that connects straight to herdr-core over SSH
  (Tailscale works). It has an inbox, a real terminal, a compose box and on-device dictation, and
  no sign-in

## Agents

### Running agents
Any terminal program works, so agents run as their own CLIs on your existing subscriptions.
* Start an agent from the `+` in the tab bar; agent definitions can be overridden in
  `programs.json`
* Claude Code is the example throughout the docs; Codex starts as `codex --no-daemon`
* OpenCode and [Hermes Agent](../../harness/hermes/README.md) aren't mentioned by name, but run
  like any other terminal program
* No ACP support is documented

### Status and resume
* **Status** — herdr-core "does not guess from screen text or recognize agent brands". Agents report
  their own state with the ***Program Status Protocol*** (OSC 7501); ones that don't, run with no
  status:
  ```bash
  printf '\e]7501;state=blocked:app=my-agent\e\\'
  ```
* **Resume** — after a reboot or core crash, panes come back as a shell in the same folder. "Herdr
  doesn't restart an agent or resume its work in progress", except for programs that support OSC
  7577 (e.g. Pi), added in core `0.1.23`

## Agent-to-agent Communication
Agents started inside an `hc` terminal become its ***children***: a parent/helper tree rather than
peers. Helpers report back with `hc send`, and the message lands in the parent's input tagged like
`<hc from="t3 reviewer">`. If you're typing a draft in the parent, delivery waits for it (up to
`draft_wait`, default `60` seconds). Children end with their parent unless started with
`--outlive-parent`.

### hc commands

| Purpose | Commands
| ------- | --------
| Start | `hc run [--bg] [--name] [--on <machine>] [--keep]`, `hc templates` (reusable agent roles)
| Talk | `hc send`, `hc read --lines N`, `hc attach` (`ctrl+\` detaches)
| Wait | `hc wait [--children all]`, `hc events`
| Inspect | `hc ls`, `hc get`, `hc schema`
| Machines | `hc machine add\|ls\|login`, `hc exec`
| Server | `hc server restart [--fresh]`, `hc update`, `hc connect`

* `$HC_TERMINAL_ID` tells a helper where to report back
* `hc --skill` prints the manual for agents (also shipped as the `herdr-core` skill).
  `herdr-app --skill` covers driving the window itself (`herdr-app ls|status|commands|do|check|shot`)

### Example
A sketch of a parent agent starting a reviewer and waiting for its report. Check `hc --skill` for
the exact flags.

```bash
hc run --bg --name reviewer claude "Review the diff on this branch; report back with hc send"
hc wait --children all
```

## Other Features

### Git worktrees
* The shipped `worktree` mod creates, opens and removes worktrees, by default under
  `~/.herdr/worktrees/<repo>/<branch>` (configurable in `settings.json`)
* The sidebar nests worktree spaces under their repo, with branch, ahead/behind counts and
  uncommitted changes
* No PR, CI or code review workflow; "review" means starting a reviewer agent

### Mods and layouts
The whole UI (sidebar, tab bar, toasts) is built from JavaScript ***mods*** (via gpui-kit, no DOM)
and JSON ***layouts***, so you can ask an agent to change the app itself, e.g. add a sidebar of your
PRs. Built-in layouts are Herdr (default), Terminals and Herdr 98, and the gallery lists hundreds of
community layouts and mods. No MCP support is documented.

### Notifications
In-app toasts, sounds for `done` and `blocked`, and a macOS Dock badge. System notifications or
ntfy need a mod (e.g. one that calls `notify-send`). Mobile banners only show while the app is open.

### Configuration
* **App** — `~/.config/herdr-app/` on every OS (`XDG_CONFIG_HOME` or `HERDR_APP_HOME` override it):
  `AGENTS.md`, `settings.json`, `keys.json`, `programs.json`, `layouts/`, `mods/`, `themes/`. A bad
  edit leaves a `<name>.error` file; `ctrl+alt+shift+escape` resets to the default layout
* **Core** — `~/.config/herdr-core/config.toml` (Windows: `%APPDATA%\herdr-core\config.toml`), with
  settings such as `shell`, `restore_screen` and `draft_wait`

### Telemetry
Usage telemetry is ***on by default***: one report a day with a random install ID, versions, OS,
usage counts, agent and command names. It "never sends terminal content, file names or prompts",
and reports are kept 3 months without IP addresses. You can inspect the report in Settings →
Privacy. Turn it off with any of:
* Settings → Privacy
* `"telemetry": false` in `settings.json`
* `DO_NOT_TRACK=1` or `HERDR_TELEMETRY=0`

The mobile app has no analytics.

## Desktop app vs Herdr TUI

| Area | Desktop app | Herdr TUI
| ---- | ----------- | ---------
| Program | `herdr-app` + herdr-core (`hc`) | `herdr`, with its own server
| Interface | Native GPU window, mods and layouts | Terminal UI, `ctrl+b` prefix like tmux
| Agent status | Agents self-report (OSC 7501) | Screen detection with auto-updating manifests, plus integrations for ~18 agents including Hermes
| Agent messaging | Parent/helper tree: `hc run`, `hc send`, `hc wait` | Peer-to-peer: any pane can type into, read or wait on any agent
| Remote | SSH machines in one sidebar, mobile app | SSH, `--remote` mode, saved machines; phone via an SSH client
| Telemetry | On by default, opt-out | No statement; checks herdr.dev for updates and manifests
| Nix | No package | Nix flake (`nix run github:herdrdev/herdr/<tag>`)

Both can run on the same machine. The app doesn't read the TUI's `config.toml`; set the same
worktree directory in both to share worktrees.

## Use Cases
* **Agents that outlive the window** — close or update the app and every agent keeps running in
  herdr-core
* **One sidebar across machines** — local, VPS and WSL agents together, plus a phone app for
  answering blocked agents
* **Lead and helpers** — a lead agent starts reviewers or implementers with `hc run` and waits for
  their reports
* **A UI you can reshape** — ask an agent to write a mod for the panel or notification you're missing

## Gotchas
* **No status without OSC 7501** — the core never guesses from screen text, so check each agent you
  use actually shows a state before relying on the sidebar. An agent inside tmux within Herdr can't
  report at all
* **Agents don't resume after a reboot** — only the layout and a shell in the same folder come back,
  unless the program supports OSC 7577
* **Mods are unsandboxed** — "commands and network access (including `fetch`) are unrestricted", so
  only install mods you trust
* **Updates are only hash-checked** — the app checks a SHA-256 from the same service and "does not
  verify a separate cryptographic signature on update manifests"
* **Editing `keys.json` freezes default bindings** — once you edit it, new default key bindings no
  longer arrive with updates
* **No shell aliases in `programs.json`** — use the full command
* **Old core leaked its environment** — before core `0.1.23`, terminals inherited the environment of
  whatever started the core (e.g. `CLAUDE_CODE_*` variables); update if you're on an older core
* **Don't mix up the two products** — blog posts and reviews often show `herdr ...` (TUI) commands
  for the app, or `hc ...` commands for the TUI

**References**
* [Herdr site](https://herdr.dev)
* [Download](https://herdr.dev/download/)
* [Guide](https://herdr.dev/guide/)
* [herdr-core](https://herdr.dev/core/)
* [Mobile](https://herdr.dev/mobile/)
* [Privacy policy](https://herdr.dev/privacy/)
* [herdr-app repository](https://github.com/herdrdev/herdr-app)
* [herdr-core repository](https://github.com/herdrdev/herdr-core)
* [Herdr TUI repository](https://github.com/herdrdev/herdr)

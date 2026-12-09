# Cloudroom <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Cloudroom is an open-source (`Apache-2.0`) orchestrator for coding agents from Cloudroom
(`davidondrej`), with a desktop app and a Rust service called ***Cloudroom core***. Like other
orchestrators it runs other agents' CLIs on your existing subscriptions. What sets it apart is that
it's cloud first. Each Cloud thread gets its own isolated Linux sandbox that keeps working when your
laptop is closed, and a live session can ***teleport*** between your Mac and the cloud.

#### Personal notes
* Interesting in that this is based on https://github.com/get-bb/bb
* Interesting in that is uses Rust on the backend
* However its very much focused on the cloud VM angle and aquiring new subscribers
* I don't see any benefits over T3 Code right now

### Quick links
- [.. up dir](..)
- [Overview](#overview)
- [Features](#features)
  - [Agents](#agents)
  - [Local and Cloud threads](#local-and-cloud-threads)
  - [Teleport](#teleport)
  - [Subagents and messaging](#subagents-and-messaging)
  - [Loops and Director](#loops-and-director)
  - [Git](#git)
  - [Clients and remote access](#clients-and-remote-access)
- [Pricing](#pricing)
- [Install](#install)
  - [NixOS](#nixos)
- [Self-hosting](#self-hosting)
  - [Install the core](#install-the-core)
  - [Connect the app](#connect-the-app)
  - [Own server vs Cloudroom Cloud](#own-server-vs-cloudroom-cloud)
- [Security](#security)
  - [Telemetry](#telemetry)
- [Gotchas](#gotchas)

## Overview
Based on app `v196` and core `0.1.153` (December 2026). Releases ship almost daily, so details
change quickly.

Cloudroom splits the work between the harness and its own core:
* ***The harness*** (Claude Code, Codex, ...) keeps its own agent loop, tools, inference and login
* ***Cloudroom core*** owns the sandbox, the process, a durable prompt queue, recorded history and
  recovery
* Model calls go straight from the agent to your provider. Cloudroom doesn't resell tokens and only
  bills for cloud sandbox compute

The repo has three parts:
* `gui/` - the desktop app, built on [BB](https://github.com/get-bb/bb)
* `core/` - the Rust service that runs agents and saves their history
* `skills/` - skills every Cloudroom agent ships with

## Features

### Agents
Claude Code, Codex, Pi, Cursor, OpenCode, Hermes, Devin, Droid, Kimi Code, Antigravity, OpenClaw,
Agent Zero and fx. Locally it also runs any ACP agent.

* Bring your own subscription: Claude Pro/Max, ChatGPT Plus/Pro, Cursor, GitHub Copilot, Devin, or
  API keys (OpenRouter or any provider)
* In the cloud, sign in with each agent's own flow, e.g. **Connect Claude** passes Anthropic's
  one-time code to the CLI on the VM, so tokens never pass through the app or the core API
* Logins, skills and some preferences sync from your computer to the sandboxes

### Local and Cloud threads
| Thread | Runs                                                            | When the computer sleeps |
| ------ | --------------------------------------------------------------- | ------------------------ |
| Local  | In your project folder, or its own worktree and branch          | Pauses                   |
| Cloud  | Its own Linux sandbox with a copy of the repo on its own branch | Keeps working            |

* Sandboxes are never shared between users. They're built from a saved per-project template, so
  installed tools persist
* Cloud threads sleep after 30 minutes idle and wake on the next prompt, or when you hover or click
* History is saved outside the sandbox, so it survives losing the VM. Files in the workspace don't
  have that guarantee

### Teleport
Teleport freezes a running session, moves its history and resumes it on the other side with the
same chat, model and effort. It restores the agent's own history, not workspace files or
credentials, so share work through Git.

### Subagents and messaging
A thread can start subagents on any harness or model. They show under the lead thread and nest up to
six levels deep. Agents drive this through `room-cli`:

| Command                                                  | Purpose                                                    |
| -------------------------------------------------------- | ---------------------------------------------------------- |
| `room-cli thread spawn --provider <agent> --prompt TEXT` | Start a subagent in its own sandbox, or `--shared-sandbox` |
| `room-cli thread list`, `output <id>`, `log <id>`        | Check on children, read their output or full chat          |
| `room-cli thread tell <id> TEXT`                         | Message a child or any thread under it, e.g. a sibling     |
| `room-cli thread tell --parent TEXT`                     | Message the thread that started you                        |
| `room-cli thread search WORDS`                           | Find your other Local and Cloud threads by title           |
| `room-cli thread stop <id>`, `archive <id>...`           | Stop or archive children                                   |
| `room-cli thread wait --children`                        | Block inside a turn until children finish (100 s timeout)  |

* The parent is woken each time a child finishes, and once if a child goes 10 minutes without
  output
* A thread you message that isn't your child doesn't report back, so read its reply later with
  `thread output`
* Reaching non-child threads can be turned off in **Settings → Cloud → Thread access**
* A child in its own sandbox only gets your code as it was at spawn time, and only when the repo is
  on GitHub.com or GitLab.com. Otherwise it gets just your files
* Side chats are hidden copies of a thread for side questions, on any agent or model

### Loops and Director
* ***Loops*** - scheduled runs that can take turns between agents and switch when one hits its usage
  limit. They can skip a run when Git hasn't changed. Cloud loops need Cloudroom Cloud
* ***Director*** - a built-in plugin that wakes on a timer, reads stopped threads and unblocks them.
  Modes are Off, Learning and Autonomous

### Git
* Every Cloud thread gets its own branch. GitHub and GitLab.com projects are supported
* GitHub access can be limited to chosen repos, and named Cloud environments can use separate
  GitHub accounts
* Cloud commits use a private GitHub email by default
* PR tooling (create, review, merge) isn't clearly documented

### Clients and remote access
* Desktop app for Apple Silicon macOS 13+, Windows 11 and Linux x64 (alpha), updates itself
* Phone app that can start Cloud threads, run loops and handle approvals with the Mac off
* No confirmed standalone web client
* ***Cloudroom Connect*** - relay through Cloudflare (`cloudroom.run`) that links your devices. It
  turns on at sign-in and devices can be listed and signed out under **Settings → Cloudroom Connect**
* ***Mac access*** - optional, lets cloud agents read files and run commands on your Mac as you

## Pricing
Prices are USD per month, yearly is about 17% less and non-refundable. A typical agent hour uses
about 100 credits; heavy builds and tests use more.

| Plan  | Price | Cloud credits | About   | Concurrent agents | Active loops | Storage |
| ----- | ----- | ------------- | ------- | ----------------- | ------------ | ------- |
| Free  | $0    | 1,000         | 10 h    | 5                 | 2            | 7 days  |
| Pro   | $50   | 55,000        | 550 h   | 50                | 20           | 1 year  |
| Super | $150  | 180,000       | 1,800 h | 150               | 60           | 2 years |
| Ultra | $500  | 650,000       | 6,500 h | 500               | 200          | 5 years |

* Local agents are unlimited on every plan
* Pro and up add H100 and B200 GPUs; higher plans get priority cloud capacity and support
* Teams of 2-50 are $100 per seat a month

## Install
Download the app from the
[releases page](https://github.com/davidondrej/cloudroom/releases/latest): a `.dmg` for macOS, an
`.exe` for Windows and an `.AppImage` for Linux x86_64.

### NixOS
Cloudroom isn't packaged in `nixpkgs`. Run the AppImage with `appimage-run`:
```bash
nix shell nixpkgs#appimage-run -c appimage-run ./Cloudroom-v196-x86_64.AppImage
```

## Self-hosting
The core can run on your own server, and no Cloudroom account is needed to use it.

### Install the core
Use a fresh Ubuntu 24.04 VM (x86_64 or arm64) for one trusted user, with systemd and cgroup v2:
```bash
curl -fsSL https://cloudroom.dev/install.sh -o install.sh
sudo bash install.sh
```

* The script checks the download's checksum, installs Node.js 24 if needed, creates a service
  account and an agent account, writes `/etc/cloudroom/core.env` with a new token and starts the
  service
* Then sign in to a harness as the agent account e.g. `sudo -iu cloudroom-agent` then
  `claude auth login`
* The API listens on `127.0.0.1:9840` over plain HTTP. Reach it from other devices with
  `sudo tailscale serve --bg 9840`, never `tailscale funnel`
* Upgrades wait for agents to go idle, back up the old core and roll back on failure

### Connect the app
1. Get the token with `sudo grep ^CLOUDROOM_TOKEN= /etc/cloudroom/core.env`
2. In the app open **Settings → Cloudroom account → Connect your own Core**, or **Use my own Core**
   on first-run setup
3. Enter the HTTPS URL, e.g. `https://<host>.<tailnet>.ts.net`, and the token

### Own server vs Cloudroom Cloud
* **Works on your own server** - all harnesses once installed and signed in under the agent account,
  Cloud threads from the app, Mac access, web previews, synced skills and logins, and history kept on
  that machine
* **Cloudroom Cloud only** - one isolated sandbox per thread, GPUs, cloud loops, computer use, phone
  access with the Mac off, and the Cloud environment settings for API keys, repos and setup script
* On your own server every thread shares one machine and its files
* Moving history from Cloudroom Cloud to your own server isn't supported yet

## Security
* Agents run as a separate Linux user without admin rights on a self-hosted core, but they always run
  ***without approval prompts***
* In Cloudroom Cloud agents have admin inside their sandbox, so they can read the keys Cloudroom
  keeps there. That token only works for that one sandbox
* ***Command Guard*** is on by default and blocks a few catastrophic commands such as deleting
  root/home, wiping disks or deleting hosted repos. It's regex-based accident prevention, not a
  sandbox, and doesn't apply to Cursor
* Every core API request needs a 256-bit bearer token, and the app only connects to remote cores
  over HTTPS
* Cloudroom Connect uses TLS in transit, not end-to-end encryption, and makes no mention of
  post-quantum key exchange
* The cloud provider and VM isolation technology aren't documented
* API keys go through a secure form and never appear in chat, history or logs

### Telemetry
The desktop app sends usage stats: app starts, thread and message counts, token totals, plugin use
and scrubbed errors, never prompts, code or files. Turn it off in
**Settings → General → Privacy & diagnostics**, or set `CLOUDROOM_TELEMETRY=false` or
`DO_NOT_TRACK=1`.

## Gotchas
* **PR footer is rewritten** - **Remove AI co-authors** in **Settings → Defaults** is on by default.
  It strips agent `Co-authored-by` lines from commits, turns off Claude Code's attribution and ends
  PRs Claude Code opens with `Built with Cloudroom` instead. It needs Git 2.54+
* **Claude adapter isn't fully verified** - its docs say logged-in, real-inference testing is still
  required before claiming deployment readiness
* **Restarting the core interrupts running work** - unfinished turns become `unknown` and are never
  resent
* **Kimi logins can sign each other out** - Kimi rotates refresh tokens, so your computer and a
  sandbox can invalidate each other
* **OpenClaw refuses Claude plans** - sessions whose model resolves to a Claude subscription are
  deleted and refused

**References**
* [Cloudroom site](https://www.cloudroom.dev)
* [Cloudroom repository](https://github.com/davidondrej/cloudroom)
* [Harness adapters](https://github.com/davidondrej/cloudroom/blob/main/core/docs/harnesses.md)
* [Self-host setup](https://github.com/davidondrej/cloudroom/blob/main/core/docs/setup.md)
* [Session lifecycle](https://github.com/davidondrej/cloudroom/blob/main/core/docs/session-lifecycle.md)
* [Security](https://cloudroom.dev/security)
* [Pricing](https://cloudroom.dev/pricing)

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
- [Overview](#overview)
- [Features](#features)
  - [Inter-thread communication](#inter-thread-communication)
  - [Agents](#agents)
  - [Threads and delegation](#threads-and-delegation)
  - [Git and code review](#git-and-code-review)
  - [Built-in tools](#built-in-tools)
  - [Usage limits](#usage-limits)
  - [Access](#access)
- [Install](#install)
  - [NixOS](#nixos)
- [Providers](#providers)
- [Usage](#usage)
  - [CLI commands](#cli-commands)
  - [Permission modes](#permission-modes)
- [Voice transcription](#voice-transcription)
  - [Enable transcription](#enable-transcription)
  - [Local transcription model](#local-transcription-model)
  - [Dictate](#dictate)
  - [Improve recognition](#improve-recognition)
- [Remote access](#remote-access)
  - [Host and client roles](#host-and-client-roles)
    - [Server and desktop app on one machine](#server-and-desktop-app-on-one-machine)
  - [Pairing codes](#pairing-codes)
  - [Connection methods](#connection-methods)
  - [T3 Connect](#t3-connect)
  - [LAN pairing](#lan-pairing)
  - [Other sharing features](#other-sharing-features)
    - [Preview tunnel](#preview-tunnel)
    - [Guest links](#guest-links)
    - [Linked environments](#linked-environments)
  - [Remote access security](#remote-access-security)
- [Administration](#administration)
  - [Managed policy](#managed-policy)
    - [Sharing limits](#sharing-limits)
    - [Greyed out sharing controls](#greyed-out-sharing-controls)
  - [Telemetry](#telemetry)
- [Gotchas](#gotchas)
- [T3 Code vs Orca](#t3-code-vs-orca)
  - [Messaging](#messaging)
  - [Where each is stronger](#where-each-is-stronger)

### Linked pages
- [Read Aloud](read_aloud/README.md)

## Overview
T3 Code doesn't ship its own model or resell tokens, it drives the provider CLIs you are already
signed in to e.g. Claude Code, Codex, Cursor, OpenCode, Grok Build, Kiro, Pi or any ACP agent.

* ***Every agent in one place*** - change models mid thread or have Claude hand a task to Codex
* ***One server, many clients*** - desktop, web (`app.t3.codes`), iOS and Android all see the same threads
* ***Git built in*** - each thread can work in its own worktree, then review the diff, commit, push
  and open a PR from the UI
* ***Remote ready*** - run agents on any machine and connect over LAN, Tailscale, SSH or T3 Connect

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

## Install
Install T3 Code on the machine where the agents will actually run.

### NixOS
T3 Code is packaged in `nixos-unstable` as `t3code`. Add it to your system or Home Manager packages:
```nix
environment.systemPackages = [ pkgs.t3code ];
# or
home.packages = [ pkgs.t3code ];
```

* `t3code-desktop` launches the desktop app and `t3` is included
* Update through Nix rather than the in-app updater

## Providers
T3 Code needs at least one installed and authenticated provider CLI. Enable them in
**Settings → Providers**. Installation and sign-in always happen on the machine running the server.

| Provider   | Install and authenticate
|------------|----------------------------------------------------------
| Claude     | Install Claude Code then `claude auth login`
| Codex      | Connect with ChatGPT in Settings or install Codex CLI then `codex login`
| Cursor     | Sign in in Settings or install Cursor CLI then `agent login`
| OpenCode   | Install [OpenCode](../../harness/opencode/README.md) then `opencode auth login`
| Grok Build | Install Grok Build CLI then `grok login`
| Copilot    | **Settings → Providers → Add provider → Show more** (ACP Registry)

* If a CLI isn't on the server's `PATH`, which is common with version managers or Nix shells, set
  **Binary path** in that provider's settings
* If a working CLI times out during the readiness check, raise the probe timeout e.g.
  `T3CODE_CLAUDE_PROBE_TIMEOUT_MS=60000 t3 serve`

## Usage

### CLI commands
| Task                              | Command
|-----------------------------------|----------------------------
| Start server and open the web app | `t3` or `t3 ~/project`
| Start server without a browser    | `t3 serve`
| Open a folder in the desktop app  | `t3 app ~/project`
| Set up remote access              | `t3 up`
| Run as a background service       | `t3 service install`
| Show status                       | `t3 status`
| Update                            | `t3 update`
| Reclaim database space            | `t3 doctor`
| Uninstall                         | `t3 uninstall`

If `t3` reports a server is already running, connect with `t3 pair` or pass a separate `--base-dir`.

### Permission modes
Permission modes control when an agent must ask before running commands or editing files. Set them
per thread with `mod+shift+a` or set the default in **Settings → Threads → New threads → Permissions**.

**WARNING** the default for new threads is **Full access**.

| Mode              | Behavior
|-------------------|----------------------------------------------------------
| Supervised        | Requests approval for commands and file changes
| Auto-accept edits | Approves file edits automatically, commands may still ask
| Auto              | Uses the provider's automatic review to approve routine actions and ask about risky ones
| Full access       | Runs commands and edits without approval prompts

Providers enforce these differently e.g. OpenCode has no Auto mode and falls back to asking, and
Claude's own settings can still require approval even in Full access.

## Voice transcription
T3 Code can dictate into the composer, PR comments and diff annotations. The transcript lands in your
draft for review and nothing is sent to an agent until you submit. Voice is off until you pick where
the audio goes. To have replies spoken instead, see [Read Aloud](read_aloud/README.md).

**References**
* [T3 Code voice input docs](https://github.com/pingdotgg/t3code/blob/main/docs/user/voice-input.md)

### Enable transcription
1. Navigate to `Settings > Voice`
2. Under `Transcribe with` choose a destination:
   * `A connected environment` - audio goes over your authenticated connection to the host, is
     transcribed locally there and then discarded
   * `On this Mac (Apple Speech)` - local transcription on macOS 26+ desktop only
   * Cloud provider (`OpenAI`, `Grok Voice Transcribe`, `OpenRouter`) - configure an API key on the
     environment and recordings are forwarded to that provider
3. Click `Test microphone` to verify input with a 10 second local loopback

**Note** mobile apps transcribe on-device by default (iOS 26+ or Android 12+).

### Local transcription model
To keep audio entirely on your own hardware use an environment with a local model:
1. Navigate to `Settings > Voice > Transcription`
2. Filter by language, download a model, then click `Use model`
   * Matching files from Handy or the Hugging Face cache are reused, or link an existing file with
     `Use existing` (Core ML/ONNX/MLX builds aren't supported)
3. Click `Test model` to preview a raw transcription
4. Optionally under `Advanced` set GPU/CPU (`Auto` falls back to CPU on GPU error), the idle unload
   timeout, and disable `Streaming transcription` if the live preview lags

### Dictate
* Press the microphone button or `mod+shift+d` to start/stop, `Esc` discards
* Recordings are capped at **5 minutes**
* Change tap vs hold behavior in `Settings > Voice > Dictation shortcut` (`Auto`, `Hold` or `Toggle`)
* Pressing `Send` while recording finishes the transcription and submits automatically

**WARNING** browser recording requires HTTPS or `localhost`; for a plain HTTP remote server use the
desktop app instead.

### Improve recognition
* ***Dictionaries*** - add custom terms and misspelling aliases in `Settings > Voice` or per project
  (up to 100 entries, project entries take priority)
* ***Silence filtering & filler removal*** - silence skipping is on by default
* ***Transcript cleanup*** - off by default; sends the finished transcript text (never audio) to your
  text generation model to fix punctuation, numbers and self corrections like "scratch that"

## Remote access
The agents run on a host while you drive them from a phone, browser, local desktop or remote desktop.
The host must stay awake and running, so use `t3 service install` for unattended hosts.

**WARNING** treat pairing URLs and codes as passwords, never paste them into logs or screenshots.

### Host and client roles
A ***server*** owns the threads, agents, terminals and files. Every app (desktop, web, phone) is a
***client*** of one or more servers.

| Role         | What runs                                          | Behavior
|--------------|----------------------------------------------------|----------------------------------
| Desktop only | The app and its own backend                        | No pairing needed locally, the app hands its backend a private startup token. The backend stops with the app
| Headless     | `t3 serve`, or `t3 service install` in the background | No app on the host, every client pairs
| Both         | A server, plus the desktop app as one more client  | Threads keep running with the app closed, and other devices use the same threads at the same time

#### Server and desktop app on one machine
Only one backend can own `~/.t3`. If a server already owns it the app shows `This T3 home is
unavailable` and quits. To run both:

1. In the app turn off **Settings → Environments → Local environment**
   * Restarts the app and stops any agents and terminals its backend was running
   * If the app already refuses to open, add `"localEnvironmentEnabled": false` to
     `~/.t3/userdata/desktop-settings.json` instead
2. Start the server with `t3 service install` or `t3 serve`
3. Run `t3 pair` and note the code
4. In the app use **Settings → Environments → Add environment → Remote link** with host
   `http://127.0.0.1:3773` (or the port it's actually using) and that code

* Pairing is required even over loopback, nothing connects the two automatically
* Use the loopback address. If the server listens on the LAN `t3 pair` prints the LAN address, which
  changes between networks
* The app treats its own server as remote, so some local conveniences go away e.g. the native folder
  picker
* Alternatively give the app a separate `T3CODE_HOME`, which leaves two sets of threads

### Pairing codes
Run `t3 pair` on the host to be controlled. It needs a running server of the same protocol version
and prints a pairing URL, a `t3code://pair` link that opens in the desktop app, a code and a QR code.

```bash
t3 pair                                     # one code with the defaults
t3 pair --ttl 1h --label laptop             # longer lived and named
t3 pair --scope orchestration:read          # restrict what the client can do
t3 pair --tailscale                         # publish over Tailscale Serve and pair through it
```

| Flag                      | Purpose
|---------------------------|----------------------------------------------------------
| `--ttl`                   | How long the code stays valid, default 5 minutes
| `--label`                 | Name shown in the host's connections list
| `--scope`                 | Repeatable, replaces the default scopes. Re-pair to change a client's scopes
| `--tailscale`             | Publish over Tailscale Serve HTTPS and pair through the tailnet URL
| `--tailscale-serve-port`  | HTTPS port for `--tailscale`, default 443

* Codes are 12 characters and single use, so each client needs its own
* Pairing is one direction. Pairing the laptop's app with the host lets the laptop control the host,
  the reverse needs another pairing
* A client stays signed in while it's used, one idle for 30 days must pair again
* Revoke in **Settings → Sharing & access**, or with `t3 auth session list` and
  `t3 auth session revoke <id>`
* A foreground `t3 serve` also prints a startup link. It's meant for a browser on the same machine and
  an app session made from it doesn't renew, so use `t3 pair` for apps
* A [managed policy](#sharing-limits) that sets `clients` must include `remote`

### Connection methods
All of these reach the same server; only the route differs. A server listens on loopback only unless
told otherwise.

| Method              | Encryption          | Setup                                                        | Caveats
|---------------------|---------------------|--------------------------------------------------------------|--------
| LAN                 | None, plain HTTP    | `t3 serve --lan`, `t3 up --lan` or the desktop's **Network access** (restarts the app), then pair | Firewall must allow the port, `3773` by default. If it's busy the server picks another free port unless one is set explicitly
| Tailscale HTTPS     | HTTPS over tailnet  | Desktop **Tailscale HTTPS** toggle, `t3 serve --tailscale-serve` or `t3 pair --tailscale`, then pair | Needs MagicDNS and HTTPS certificates; on Linux also operator permission, `sudo tailscale set --operator=$USER`
| T3 Connect          | HTTPS tunnel        | See [T3 Connect](#t3-connect)                                | Needs an account and an official build
| Desktop-managed SSH | SSH                 | **Settings → Environments → Add environment → SSH**          | Desktop app only. Downloads a runtime to `~/.t3/runtime` on a Linux or Apple Silicon macOS host, provider CLIs must be on a non-interactive login shell's `PATH`

* `t3 pair --tailscale` leaves its Serve mapping in place across restarts, remove it with
  `tailscale serve --https=443 --set-path=/ off`
* The hosted web app `app.t3.codes` needs an HTTPS endpoint i.e. T3 Connect or Tailscale HTTPS, not
  plain LAN HTTP. On a LAN open the direct pairing URL or use the desktop or phone app
* A host can have several routes, clients use the fastest working one. Reorder or add them in
  **Settings → Environments**

### T3 Connect
T3 Connect links the host to your other devices without port forwarding.

* Desktop host: **Settings → Sharing & access**, sign in and turn on **T3 Connect**
* Headless host: run `t3 up` and complete the printed sign-in link on any device
* Turn on **Require approval for new devices** so new devices must present a short code that you
  approve from an existing device or with `t3 auth connect-device approve <code>`

**Note:** builds without upstream's public cloud configuration can't use T3 Connect, which can include
builds from source such as a Nix package. Check with `t3 connect --help`, which then says
`T3 Connect is unavailable in builds without public configuration`.

### LAN pairing
1. On the remote device you'd like to control i.e. server
   1. Open T3 Code
   2. Navigate to `Settings > Sharing & access` then toggle `Network access` to enabled
   3. Then click `+ Create link` and copy the pairing link to the clipboard

2. On the device you'd like to use as a client
   1. Open T3 Code
   2. Navigate to `Environments` and click the `+ Add environment`
   3. Select `Remote link` then paste in the pairing link
   4. Click `+ Add environment` at the bottom
   5. Back on the server accept the pop up allow

3. Once you've set that up back in the main view
   1. Click the environment bottom left to switch

### Other sharing features
Pairing gives a person's client access to a machine. These share something narrower or different:

| Feature             | Who gets access               | To what                           | Setting and default
|---------------------|-------------------------------|-----------------------------------|--------------------
| Preview tunnel      | Already paired clients        | The host's loopback ports         | `enablePreviewTunnel`, on
| Guest links         | Anyone you send the link to   | One thread                        | `guestSharingEnabled`, off (beta)
| Linked environments | Agents on another machine     | Threads and projects on this one  | `linkedEnvironmentsEnabled`, off (beta)

#### Preview tunnel
Lets paired clients open the host's local servers: browser tabs loaded on the client, port forwarding
and **Open on this device**. It reaches any loopback port other than T3's own, including services that
only listen on localhost and expect no outside access.

* The client needs the `terminal:operate` scope, which the default pairing includes
* Turn it off in **Settings → Sharing & access → Preview tunnel**, tabs then stream from the host

#### Guest links
Share a single thread with someone in their browser, no account needed. Enable in **Settings → Labs →
Guest links** then choose **Share with guest** in the thread's menu.

* Guests see the thread live, including command output and anything an agent printed
* Their messages wait for your approval before running
* A link works in one browser and expires after 24 hours, or use **Stop sharing**
* Requires [T3 Connect](#t3-connect)

#### Linked environments
Pairing lets ***you*** use another machine. Linking lets ***agents*** on machine A launch, message,
delegate to and manage threads on machine B.

1. Enable **Settings → Labs → Linked environments** on ***both*** machines
2. On A use **Settings → Environments → Linked environments → Link**, or the CLI with a code from
   `t3 pair` on B:
   ```bash
   t3 environment link https://<host> --pairing-code <code> --access auto-accept-edits
   ```

* `--access` is `read-only`, `approval-required`, `auto-accept-edits`, `auto` or `full-access`. Agents
  never exceed the lower of that and their own thread's permission mode
* Below Full access linked agents can only change threads they started
* One-way unless linked back, doesn't chain, and expires after 30 days unused
* Needs a network route to B like any client, but plain HTTP is refused except over loopback or a
  tailnet name (`*.ts.net`), so a `http://192.168.x.x` address won't work

### Remote access security
* **A default pairing is effectively a shell** as the host's user: it includes terminal and file
  access, and can create more pairings. Use `--scope` for less
* **Pairing controls who gets in, it doesn't encrypt** - over plain HTTP someone able to monitor the
  network can read the session, and someone able to tamper with it may steal the login or act through
  it
* **Don't pair or connect over networks you don't trust** - public Wi-Fi usually hands out private
  addresses, so T3 treats it as a private network. Use Tailscale or SSH instead
* **LAN mode filters connections** - with `--lan` the server drops connections unless both ends are
  private IPv4 addresses (loopback, LAN, tailnet)
* **The desktop's Network access doesn't filter** - the app's own backend binds every interface, as
  does a server started with `--host 0.0.0.0`
* **Unpaired access is minimal** - a stranger who reaches the port can read the environment
  descriptor, try a pairing code and run the OAuth flow, nothing else

**References**
* [Remote access](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md)
* [Background service](https://github.com/pingdotgg/t3code/blob/main/docs/user/background-service.md)
* [Guest links](https://github.com/pingdotgg/t3code/blob/main/docs/user/guest-links.md)
* [Security model](https://github.com/pingdotgg/t3code/blob/main/SECURITY.md)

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

**WARNING** T3 refuses to start on an invalid policy or an unknown key, so run
`t3 policy check policy.json` on a copy first.

#### Sharing limits
`limits.clients` lists the kinds of client the server accepts. Omitting the key means no restriction.

| Value           | Allows
|-----------------|----------------------------------------------------------
| `desktop`       | The desktop app's own backend, keep it on desktop machines
| `local-browser` | A server bound to loopback e.g. `t3 serve`, which won't start without it
| `remote`        | Pairing, and servers that listen beyond loopback

Without `remote`:
* The server must bind loopback, LAN, Tailscale Serve and T3 Connect are off, and paired devices are
  revoked at the next start
* `t3 pair`, **Create link** and desktop-managed SSH's automatic pairing are refused. That includes
  pairing an app with a server on the same machine, so use `remote` wherever the app is a client of a
  separate server. Only the startup link of a foreground `t3 serve` still works, from that machine

With `remote`:
* The policy no longer enforces loopback, so keep a server local with `--host 127.0.0.1`
* A loopback server that clients pair with needs both `local-browser` and `remote`
* `"connect": false` still turns off T3 Connect on its own

`enablePreviewTunnel`, `guestSharingEnabled` and `linkedEnvironmentsEnabled` can be locked under
`settings`; the preview tunnel also has `limits.previewTunnel`. Whether a server listens on the LAN
isn't a policy setting.

Example that allows pairing but turns off the other ways of sharing:
```json
{
  "schemaVersion": 1,
  "organization": "Example Org",
  "settings": {
    "guestSharingEnabled": { "value": false, "locked": true },
    "linkedEnvironmentsEnabled": { "value": false, "locked": true }
  },
  "limits": {
    "clients": ["desktop", "local-browser", "remote"],
    "connect": false,
    "previewTunnel": false
  }
}
```

#### Greyed out sharing controls
In **Settings → Sharing & access**:

| Control         | Likely cause
|-----------------|----------------------------------------------------------
| Network access  | `clients` lacks `remote`. In a browser it's always read-only, set it where the server starts
| Create link     | `clients` lacks `remote`
| Tailscale HTTPS | `clients` lacks `remote`. The toggle is missing until Network access is on and Tailscale is running
| Preview tunnel  | `limits.previewTunnel` is `false` or `enablePreviewTunnel` is locked by the policy

The `managed by` banner shows whenever a policy exists, so it stays after a control is unlocked.

**References**
* [Managed policy](https://github.com/pingdotgg/t3code/blob/main/docs/user/managed-policy.md)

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
* [T3 Code site](https://t3.codes)
* [T3 Code repository](https://github.com/pingdotgg/t3code)
* [T3 Code docs](https://github.com/pingdotgg/t3code/blob/main/docs/README.md)
* [A deep dive into T3 Code](https://flaviocopes.com/t3-code)
* [Better Stack guide to T3 Code](https://betterstack.com/community/guides/ai/t3-code/)

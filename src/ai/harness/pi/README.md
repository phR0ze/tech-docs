# Pi <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Pi is a minimal, open-source (`MIT`) terminal coding agent. Mario Zechner started it, and Earendil
now maintains it under `earendil-works/pi`. Pi ships a small agent loop with a short system prompt
and a handful of tools, then leaves the rest to TypeScript extensions you write or install. That
makes it the lean counterpart to [OpenCode](../opencode/README.md), which bundles most features out
of the box.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Design](#design)
  - [Pi vs OpenCode features](#pi-vs-opencode-features)
- [NixOS](#nixos)
  - [Packages](#packages)
  - [Home Manager](#home-manager)
  - [API keys with sops-nix](#api-keys-with-sops-nix)
  - [Sandboxing with bubblewrap](#sandboxing-with-bubblewrap)
  - [NixOS gotchas](#nixos-gotchas)
- [Performance vs OpenCode](#performance-vs-opencode)
  - [Context overhead](#context-overhead)
  - [Resource use](#resource-use)
  - [Task success and cost](#task-success-and-cost)
  - [Local measurements](#local-measurements)
  - [Takeaways](#takeaways)

## Overview
Based on Pi `1.10.0` (released 2026-12-11) and OpenCode `2.5.1`, December 2026.

### Design
* ***Minimal core*** — four tools are on by default: `read`, `bash`, `edit` and `write`. `grep`,
  `find` and `ls` are built in but opt-in (`--tools read,grep,find,ls`)
* ***No subagents or plan mode*** — the README says Pi deliberately skips them. Ask Pi to build one
  as an extension, or install a package that adds it
* ***No permission prompts*** — Pi runs every tool call with your user's permissions. Project
  trust only decides whether a repo's `.pi/` resources load. Isolation is your job (see
  [Sandboxing with bubblewrap](#sandboxing-with-bubblewrap))
* ***Session trees*** — sessions are JSONL trees. `/tree` branches inside a session, `/fork` starts
  a new session from an earlier message, `/clone` copies the current branch, `/compact` summarizes
* ***Extensions*** — TypeScript extensions run in the Pi process. Skills, prompt templates and
  themes share the same packaging, installed with `pi install npm:@scope/package` or from git
* ***MCP*** — available as the `builtin:mcp` extension, configured in `mcp.json` and managed with
  `pi mcp add|remove|list`. Disable it with `--no-mcp`
* ***Context files*** — loads `AGENTS.md` (or `CLAUDE.md`) from `~/.pi/agent`, the working folder
  and its parents. `SYSTEM.md` replaces the system prompt; `APPEND_SYSTEM.md` extends it
* ***Modes*** — interactive TUI, `-p` print mode, `--mode json` event stream, `--mode rpc` over
  stdin/stdout, and a TypeScript SDK

User config lives in `~/.pi/agent` (`settings.json`, `models.json`, `auth.json`, `mcp.json`,
`skills/`, `prompts/`, `extensions/`, `sessions/`). Move it with `PI_CODING_AGENT_DIR` or
`--agent-dir`.

### Pi vs OpenCode features

| Area          | Pi                                                            | OpenCode                                                     |
| ------------- | ------------------------------------------------------------- | ------------------------------------------------------------ |
| Philosophy    | Small core, build what you need as extensions                 | Batteries included                                           |
| Default tools | 4 (`read`, `bash`, `edit`, `write`)                           | 12-14, including web fetch/search and media tools            |
| Subagents     | None built in; extension or package                           | `general`/`explore` subagents, background tasks              |
| Plan mode     | None built in                                                 | `plan`/`build` primary agents                                |
| Permissions   | None; runs as your user                                       | Ordered allow/ask/deny rules                                 |
| Sessions      | Branching tree (`/tree`, `/fork`, `/clone`)                   | Linear with `/undo` and `/redo` snapshots                    |
| MCP           | Built-in extension, low per-turn cost when idle               | Built in                                                     |
| Subscriptions | ChatGPT, GitHub Copilot, Google AI Ultra, OpenCode Go, others | GitHub Copilot, ChatGPT, Claude via Claude Code, OpenCode Go |
| Front ends    | TUI, print, JSON, RPC, SDK                                    | TUI, desktop, web, mobile pairing, HTTP server, SDK, ACP     |
| Extending it  | TypeScript extensions, skills, prompt templates, packages     | Plugins, skills, custom commands                             |

Claude Pro/Max logins aren't listed in Pi's subscription docs; use an Anthropic API key. For
OpenCode's Claude workaround see [Claude subscriptions](../README.md#claude-subscriptions).

## NixOS

### Packages
Avoid `npm install -g` and the `curl | sh` installer on NixOS: both write outside the Nix store and
the installed version drifts from your config. Use one of the Nix packages instead.

| Source                   | Attribute                         | Version (Dec 2026) | Closure size | Notes                                 |
| ------------------------ | --------------------------------- | ------------------ | ------------ | ------------------------------------- |
| nixpkgs unstable         | `pkgs.pi-coding-agent`            | `1.4.0`            | 380 MiB      | Lags upstream by several releases     |
| numtide `llm-agents.nix` | `llm-agents.packages.<system>.pi` | `1.10.0`           | 189 MiB      | Updated daily; also packages OpenCode |
| Upstream flake           | `github:earendil-works/pi/stable` | latest stable      | —            | Documented in the upstream README     |

`llm-agents.nix` is the best fit: it tracks upstream closely and keeps every agent in one input.
Try it without installing:
```bash
$ nix run github:numtide/llm-agents.nix#pi
```

### Home Manager
Add the flake input:
```nix
{
  inputs.llm-agents.url = "github:numtide/llm-agents.nix";
}
```

Then install Pi and manage the files Pi only reads:
```nix
{ pkgs, inputs, ... }:
{
  home.packages = [
    inputs.llm-agents.packages.${pkgs.stdenv.hostPlatform.system}.pi
  ];

  # Nix owns the version, so skip Pi's update check
  home.sessionVariables.PI_SKIP_VERSION_CHECK = "1";

  home.file.".pi/agent/AGENTS.md".source = ./pi/AGENTS.md;
  home.file.".pi/agent/skills".source = ./pi/skills;
  home.file.".pi/agent/prompts".source = ./pi/prompts;
}
```

Leave `settings.json`, `auth.json` and `sessions/` unmanaged. Pi writes to them at runtime (for
example after `/login` or a change in `/settings`), and Home Manager links files read-only from the
store.

### API keys with sops-nix
Keep provider keys out of `auth.json` and the Nix store. Wrap `pi` so it reads the key from a
[sops-nix](../../../system/nixos/secrets/sops_nix/README.md) secret at launch:
```nix
{ config, pkgs, inputs, ... }:
let
  pi = inputs.llm-agents.packages.${pkgs.stdenv.hostPlatform.system}.pi;
in
{
  sops.secrets.anthropic_api_key = { };

  home.packages = [
    (pkgs.writeShellScriptBin "pi" ''
      export ANTHROPIC_API_KEY="$(cat ${config.sops.secrets.anthropic_api_key.path})"
      exec ${pi}/bin/pi "$@"
    '')
  ];
}
```

Install only the wrapper, not the raw package as well, or the two `bin/pi` files collide.

### Sandboxing with bubblewrap
Pi never asks before running a command, so on a workstation run it inside a sandbox that only sees
the current project. On NixOS, bind the store and the current system read-only:
```bash
$ bwrap \
    --ro-bind /nix /nix \
    --ro-bind /etc /etc \
    --ro-bind /run/current-system /run/current-system \
    --dev /dev --proc /proc --tmpfs /tmp \
    --tmpfs "$HOME" \
    --bind "$HOME/.pi" "$HOME/.pi" \
    --bind "$PWD" "$PWD" \
    --share-net --die-with-parent --chdir "$PWD" \
    pi
```
* `--tmpfs "$HOME"` hides the rest of your home folder; only `~/.pi` and the project are writable
* Add `--ro-bind "$HOME/.gitconfig" "$HOME/.gitconfig"` if Pi needs your git identity
* For stronger isolation use a [MicroVM](../../../virtualization/virtual_machines/microvm/README.md)
  or [systemd-nspawn](../../../virtualization/containers/systemd-nspawn/README.md) container

### NixOS gotchas
* ***Self-update*** — Pi checks for new versions at startup, but Nix owns the version. Set
  `PI_SKIP_VERSION_CHECK=1` and update with `nix flake update llm-agents`
* ***Packages and extensions*** — `pi install` puts packages in Pi's agent folder (or
  `PI_PACKAGE_DIR`), not the store, so your flake doesn't pin them. Commit the extensions you depend on to your config and link
  them in with `home.file` instead
* ***Dynamically linked tools*** — Pi's `bash` tool runs whatever is on `PATH`. Run it from a
  project's `nix develop` shell so the agent sees the same toolchain you do

## Performance vs OpenCode
Numbers below come from third-party write-ups using different models, tokenizers and versions.
Read them as direction, not exact figures.

### Context overhead
Tokens sent before you type anything: system prompt plus tool definitions. Every turn re-sends
these, so a smaller baseline means cheaper, faster turns and more room for your code.

| Measurement                             | Pi            | OpenCode   | Source     |
| --------------------------------------- | ------------- | ---------- | ---------- |
| System prompt                           | 638           | 2,943      | BetterClaw |
| Tool definitions                        | 714 (4 tools) | 4,278 (14) | BetterClaw |
| Total before first message              | ~1,350        | ~7,200     | BetterClaw |
| First request, Claude tokenizer         | 2,382 (5)     | 7,240 (12) | Upstash    |
| Share of a 32K context window           | ~4%           | ~22%       | BetterClaw |
| Extra per turn, idle 40-tool MCP server | +777          | +14        | Upstash    |

OpenCode wins on idle MCP cost because it loads MCP tools on demand (Code Mode); Pi's MCP extension
adds a fixed cost to every turn.

### Resource use
Upstash ran both on identical machines with Claude Opus 5.5, median of 40 runs of a Kubernetes PR
review:

| Measurement                     | Pi      | OpenCode |
| ------------------------------- | ------- | -------- |
| Install size (npm)              | 129 MB  | 268 MB   |
| Install time (npm)              | 4.0 s   | 2.3 s    |
| Launch to first model request   | 329 ms  | 785 ms   |
| One-word reply, total           | 0.80 s  | 1.79 s   |
| Peak memory, one-word reply     | 118 MiB | 378 MiB  |
| Review: cumulative input tokens | 34k     | 69k      |
| Review: input served from cache | 81%     | 89%      |
| Review: wall time (median)      | 31.9 s  | 33.5 s   |
| Review: CPU time (median)       | 1.4 s   | 5.7 s    |
| Review: peak memory (median)    | 145 MiB | 573 MiB  |
| Planted bug caught              | 40/40   | 40/40    |

About a third of OpenCode's CPU went to `git`, most likely its snapshot tracking for `/undo`. Pi's
npm install was slower (4.0 s vs 2.3 s), the one install metric OpenCode won.

### Task success and cost
Pass rates on 25-30 hard tool-use tasks. Pi matched or beat OpenCode in every run, and cost less
per success:

| Model, date                 | Pi pass     | OpenCode pass | Pi $/success | OpenCode $/success | Source     |
| --------------------------- | ----------- | ------------- | ------------ | ------------------ | ---------- |
| Kimi K3, Aug 2026           | 18/25 (72%) | 18/25 (72%)   | $0.57        | $0.72              | Composio   |
| DeepSeek V4 Flash, Aug 2026 | 20/30 (67%) | 14/30 (47%)   | $0.028       | $0.073             | Tensorlake |
| DeepSeek V4 Pro, Aug 2026   | 21/30 (70%) | 19/30 (63%)   | $0.078       | $0.119             | Composio   |
| DeepSeek V4 Pro, Oct 2026   | 17/30 (57%) | 15/30 (50%)   | —            | —                  | Composio   |
| GPT-6 Astra, Oct 2026       | 20/29 (69%) | 20/29 (69%)   | —            | —                  | Composio   |

Speed was mixed: Pi was 2% slower per task with DeepSeek V4 Flash (132 s vs 130 s) and 29% slower
with DeepSeek V4 Pro (363 s vs 281 s), where it took more turns. The DeepSeek V4 Flash run used
different reasoning settings and providers for each harness, so it is the least like-for-like.

### Local measurements
Measured on NixOS (x86_64), December 2026, with `hyperfine -N -r 10` and the Nix packages above:

| Measurement             | Pi `1.10.0` (llm-agents) | OpenCode `2.2.1` (nixpkgs) |
| ----------------------- | ------------------------ | -------------------------- |
| Nix closure size        | 189 MiB                  | 267 MiB                    |
| `--version` wall time   | 251 ms                   | 65 ms                      |
| `--version` peak memory | 92 MiB                   | 95 MiB                     |

OpenCode is a single compiled Bun binary, so it answers `--version` before loading much. Pi starts
the Node.js runtime and its modules first. Upstash's launch-to-first-request numbers above are the
better guide to real sessions, and there Pi is faster.

### Takeaways
* **Pick Pi** for lower token spend, small local or cheap models where a 7K-token baseline hurts,
  low memory use (laptops, many parallel agents) and a setup you want to build yourself
* **Pick OpenCode** for plan mode, subagents, permission rules and desktop/web front ends without
  writing extensions, or when you run many MCP servers
* **On NixOS**, Pi needs more setup for safety (sandbox, secrets), but its small, file-based config
  fits well with Home Manager

**References**
* [Pi repository](https://github.com/earendil-works/pi)
* [Pi website](https://pi.dev)
* [numtide llm-agents.nix](https://github.com/numtide/llm-agents.nix)
* [Upstash: Claude Code vs OpenCode vs Pi vs fx vs Freehand](https://upstash.com/blog/claude-code-vs-opencode-vs-pi-vs-fx)
* [BetterClaw: Pi vs OpenCode](https://www.betterclaw.io/blog/pi-vs-opencode)
* [Composio: Pi vs OpenCode](https://composio.dev/content/pi-vs-opencode)
* [Tensorlake: Best AI coding agents in 2026](https://www.tensorlake.ai/blog/best-ai-coding-agents-2026)

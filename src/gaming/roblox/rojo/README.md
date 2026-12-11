# Rojo <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

***Rojo*** is a free, open-source (`MPL-2.0`) community tool for building Roblox games from files on
disk instead of only inside [Roblox Studio](../studio/README.md). Code lives in git as `.luau` files,
so you get history, branches, code review, and any editor or AI agent you like. Roblox documents
it on the Creator Hub but doesn't maintain it, and warns that it "can change or stop working at any
time".

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [How it works](#how-it-works)
  - [Linux and NixOS](#linux-and-nixos)
- [Getting started](#getting-started)
  - [Install](#install)
  - [Create and serve a project](#create-and-serve-a-project)
  - [Project file](#project-file)
- [Studio workflows](#studio-workflows)
  - [Workflow types](#workflow-types)
  - [Toolchain](#toolchain)
  - [CI and deploys](#ci-and-deploys)
- [Gotchas](#gotchas)
  - [Vinegar](#vinegar)

## Overview

### How it works
* A ***project file*** (`default.project.json`) maps folders on disk onto the game's instance tree,
  e.g. `src/server` → `ServerScriptService`
* `rojo serve` runs a local server, and the Rojo ***Studio plugin*** connects to it and pulls every
  saved change into the open place
* `rojo build` turns the same files into a `.rbxl` place or `.rbxm` model without opening Studio,
  which is what CI uses
* `rojo syncback` (7.7.0+) converts an existing place file into a Rojo project as a one-time import,
  not a continuous two-way sync

This split lets code be written anywhere, including by an agent on a remote machine like
[Claude Duet](../../../ai/orchestrators/claude_duet/README.md), while you pull the changes and
play-test in Studio.

### Linux and NixOS
* Rojo is a single binary with official `linux-x86_64` and `linux-aarch64` builds
* nixpkgs packages it along with most of the toolchain: `rojo`, `wally`, `selene`, `stylua`,
  `luau-lsp` and `lune`
* Studio itself still needs Wine; see [Roblox Studio](../studio/README.md)

## Getting started

### Install
1. Install Rojo, either from nixpkgs or through ***Rokit***, the toolchain manager Roblox
   recommends so a team pins the same versions in a `rokit.toml`:
   ```toml
   [tools]
   rojo = "rojo-rbx/rojo@7.7.1"
   wally = "upliftgames/wally@0.3.2"
   ```
   ```bash
   $ rokit install
   ```
2. Install the Studio plugin from the Creator Store inside Studio; `rojo plugin install` writes to
   the Windows/macOS plugin folder, which isn't where Vinegar keeps Studio

### Create and serve a project
1. Scaffold a project, which also runs `git init`
   ```bash
   $ rojo init my-game
   $ cd my-game
   ```
2. Build a place to open in Studio
   ```bash
   $ rojo build -o my-game.rbxl
   ```
3. Start the sync server, which listens on port `34872` by default
   ```bash
   $ rojo serve
   ```
4. In Studio open `my-game.rbxl`, open the Rojo plugin and click ***Connect***; edits saved on disk
   now appear in Studio

### Project file
A minimal `default.project.json`:
```json
{
  "name": "my-game",
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": { "Shared": { "$path": "src/shared" } },
    "ServerScriptService": { "Server": { "$path": "src/server" } },
    "StarterPlayer": {
      "StarterPlayerScripts": { "Client": { "$path": "src/client" } }
    }
  }
}
```

* `$path` maps a folder or file; `$properties` sets instance properties; `$className` sets the type
* File names pick the script type: `*.server.luau` → `Script`, `*.client.luau` → `LocalScript`,
  plain `*.luau` → `ModuleScript`, and `init.luau` makes the folder itself the script
* `servePlaceIds` limits which places the plugin may sync into
* `$ignoreUnknownInstances: true` keeps Rojo from deleting things built in Studio that aren't on
  disk

## Studio workflows
How larger teams use Rojo, based on Roblox's own workflow guides. No studio publishes its internal
setup, so the patterns below are what Roblox documents and recommends rather than reports from
named games.

### Workflow types
Roblox describes three ways to work, from least to most git-centred:
* **Studio-native** - Team Create and Script Sync, no Rojo; fine for solo devs and small teams
* **Partially managed** - Roblox's recommendation for "most teams that use Git", and the usual
  shape for teams with several programmers or multi-place games:
  * ***Code*** lives in git and syncs through Rojo; ***art and levels*** stay in Studio as Roblox
    packages edited with Team Create
  * Each developer gets their own place, plus shared `Dev`, `Asset`, `Stable` and `Prod` places
  * A deploy script strips package links and publishes `Stable` through Open Cloud
  * Trade-off: art has no git history, only Roblox place versions, and the editor can't
    autocomplete instances that exist only in Studio
* **Fully managed** - for teams that need review and history on every instance and asset:
  * Code, config, art and level layout all live in git; art and level pieces are `.rbxm` files
    stored with Git LFS or Perforce, merged with `rbx-merge`
  * No Team Create; Studio is only a deployment target and export tool, and places are never edited
    by hand
  * Trade-off: Roblox says most teams don't need it and it "adds significant complexity"; terrain
    is binary and can't live-sync, and art changes need a `rojo build` to see

### Toolchain
The common stack around Rojo, all pinned per project:
* ***Rokit*** - installs and pins the tools below for everyone on the team
* ***Wally*** - package manager; `wally install` fills a `Packages/` folder that the project file
  maps into `ReplicatedStorage`
* ***luau-lsp*** - language server for completion and type checking in VS Code, Neovim etc.; it can
  read a Rojo sourcemap (`rojo sourcemap`) so it knows the game tree
* ***selene*** - linter; ***StyLua*** - formatter
* ***Lune*** - standalone Luau runtime for build and deploy scripts
* ***Tarmac*** - uploads images and maps file paths to asset IDs (fully managed setups)

### CI and deploys
Roblox's suggested pipeline, where every build comes from a commit so any version can be rebuilt:
1. **Every PR** - `rojo build`, `stylua --check` and `selene`; fail the PR on any error
2. **Merge to main** - build and publish to the `Dev` place
3. **Release tag** - publish to `Stable` for testing
4. **Approved release** - publish the same build to `Prod`

Publishing uses an Open Cloud API key with `universe:publish` (plus `universe-places:write` to save
versions), stored as a CI secret. The key must be owned by a user, not a group. Tests can run from
CI through the Open Cloud Luau execution API.

## Gotchas
* Pin versions in `rokit.toml`; plugin and CLI versions need to match
* Without `servePlaceIds`, it's easy to sync code into the wrong place
* Without `$ignoreUnknownInstances`, Rojo removes Studio-built content that isn't on disk
* `syncback` can delete or rewrite repo files, loses terrain, and merges duplicate sibling names
  into one `.rbxm`; run it with `--dry-run --list` first
* Add a `.gitattributes` forcing LF, or Windows clones fail `stylua --check`

### Vinegar
Running [Roblox Studio](../studio/README.md) under the Vinegar flatpak while `rojo` runs natively.
Based on the sandbox permissions of Vinegar `1.9.4`; not all of it is tested yet.

On NixOS all of this can be declared in one module: install the toolchain from nixpkgs, grant the
projects folder with a system `flatpak override --filesystem`, and copy a `Rojo.rbxm` fetched for
the same version as nixpkgs' `rojo` into the plugins folder with a user systemd oneshot at login.

* **Project folder access** - the sandbox only exposes `~/Documents` and `~/Pictures`, so Studio
  can't open a `.rbxl` built under e.g. `~/Projects`. Keep Roblox projects under `~/Documents`, or
  grant the folder:
  ```bash
  $ flatpak override --user --filesystem=~/Projects/roblox org.vinegarhq.Vinegar
  ```
  Syncing code alone doesn't need it: open any place, connect, and Rojo pushes scripts over the
  network
* **Networking** - the sandbox shares the host network, so the plugin inside Wine reaches
  `rojo serve` on `localhost:34872`. Run `rojo` natively, not inside the flatpak
* **Plugin install** - `rojo plugin install` looks for a Windows or macOS Studio and won't find
  Vinegar's. The Creator Store plugin works but auto-updates to the newest Rojo, while nixpkgs can
  lag, and a version mismatch refuses to connect. To pin it, copy the `Rojo.rbxm` from the matching
  GitHub release into the Wine prefix's plugins folder, which should be
  `~/.var/app/org.vinegarhq.Vinegar/data/vinegar/prefixes/studio/drive_c/users/<username>/AppData/Local/Roblox/Plugins/`;
  confirm with **Plugins → Plugins Folder** in Studio
* **Websocket sync** - from 7.7.0 the plugin syncs over websockets through Studio's
  `HttpService:CreateWebStreamClient`, which runs on Wine's networking. If ***Connect*** hangs or
  drops, fall back to a matching 7.6.x CLI and plugin, which use plain HTTP polling
* **HTTP permission** - approve the plugin's HTTP request prompt on first connect
* **One-way sync** - edit code only on disk; Studio edits to synced scripts are overwritten. Don't
  point Studio's built-in Script Sync at the same files

**References**
* [Rojo on GitHub](https://github.com/rojo-rbx/rojo) and [rojo.space](https://rojo.space/docs/v7/)
* [Roblox: Rojo](https://create.roblox.com/docs/projects/rojo)
* [Roblox: File-based workflows](https://create.roblox.com/docs/projects/file-based-workflows)
* [Roblox: Partially managed Rojo](https://create.roblox.com/docs/projects/rojo/partially-managed)
* [Roblox: Fully managed Rojo](https://create.roblox.com/docs/projects/rojo/fully-managed)
* [Roblox: Syncback](https://create.roblox.com/docs/projects/rojo/syncback)
* [Roblox: Third-party tools](https://create.roblox.com/docs/projects/external-tools)

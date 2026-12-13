# Steam <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

Steam is Valve's game store and launcher. On Linux it runs Windows games through ***Proton***, Valve's
Wine-based compatibility layer.

### Quick links
* [.. up dir](..)
* [Overview](#overview)
* [Install on NixOS](#install-on-nixos)
  * [Allow unfree packages](#allow-unfree-packages)
  * [Enable Steam](#enable-steam)
  * [GPU drivers](#gpu-drivers)
* [Install a game](#install-a-game)
  * [Default library shows as /nix](#default-library-shows-as-nix)
  * [Add a library on another drive](#add-a-library-on-another-drive)
* [Run a game](#run-a-game)
  * [Enable Proton](#enable-proton)
  * [Launch options](#launch-options)
* [Remote Play](#remote-play)
  * [How it works](#how-it-works)
  * [Host setup](#host-setup)
  * [Client setup](#client-setup)
  * [Stream a game](#stream-a-game)
  * [Sunshine and Moonlight](#sunshine-and-moonlight)
* [Updates](#updates)
  * [Steam client updates](#steam-client-updates)
  * [Nix package updates](#nix-package-updates)
* [Troubleshooting](#troubleshooting)

## Overview
NixOS doesn't follow the standard Linux filesystem layout (FHS), so Steam runs inside a sandboxed
FHS environment that NixOS builds for it. Enable it with the `programs.steam` module rather than
adding `pkgs.steam` to `environment.systemPackages`. The module also configures the firewall,
32-bit graphics libraries and controller udev rules for you.

**Resources**
* [NixOS Wiki - Steam](https://wiki.nixos.org/wiki/Steam)
* [ProtonDB](https://www.protondb.com)
* [Steam Remoteplay](https://store.steampowered.com/remoteplay)
* [Steam Stream Server on Linux](https://steamcommunity.com/sharedfiles/filedetails/?id=680514371)

## Install on NixOS

### Allow unfree packages
Steam is unfree. Allow just the Steam packages instead of setting `nixpkgs.config.allowUnfree = true`:
```nix
{ lib, ... }:
{
  nixpkgs.config.allowUnfreePredicate = pkg: builtins.elem (lib.getName pkg) [
    "steam"
    "steam-unwrapped"
    "steam-original"
    "steam-run"
  ];
}
```

### Enable Steam
```nix
{ pkgs, ... }:
{
  programs.steam = {
    enable = true;                                  # also enables 32-bit graphics libs
    remotePlay.openFirewall = true;                 # Steam Remote Play
    localNetworkGameTransfers.openFirewall = true;  # copy games between LAN machines
    extraCompatPackages = [ pkgs.proton-ge-bin ];   # optional: community GE-Proton build
  };

  # Optional: CPU governor and GPU tuning while a game is running
  programs.gamemode.enable = true;
}
```

Apply the change:
```bash
$ sudo nixos-rebuild switch
```

If your system uses a flake, run `sudo nixos-rebuild switch --flake .#<hostname>` instead.

### GPU drivers
* **AMD / Intel** - Mesa works out of the box; no extra config needed
* **NVIDIA** - enable the proprietary driver. Turing (GTX 16xx / RTX 20xx) and newer cards should use the open kernel modules:
  ```nix
  {
    services.xserver.videoDrivers = [ "nvidia" ];
    hardware.nvidia.open = true;
  }
  ```

## Install a game
Open the game in the ***Library*** and click ***Install***. The dialog lists the available library
folders under ***INSTALL TO***. Pick one and click ***Install***. Windows-only games need Proton
enabled first (see [Enable Proton](#enable-proton)); otherwise Steam shows them as unavailable on Linux.

### Default library shows as /nix
On NixOS the default library is often labeled `/nix` in the install dialog. This is only a label, and
it's safe to install there:
* Steam names each library after a mount point on the same drive. NixOS bind-mounts `/nix/store`
  read-only from the root partition, so Steam may choose that name for the root drive
* Games actually install to `~/.local/share/Steam/steamapps` in your home directory
* The free space shown is the root partition's free space

To confirm where the library really is:
```bash
$ cat ~/.local/share/Steam/steamapps/libraryfolders.vdf
"libraryfolders"
{
	"0"
	{
		"path"		"/home/<username>/.local/share/Steam"
...
$ findmnt -T ~/.local/share/Steam
TARGET SOURCE         FSTYPE OPTIONS
/      /dev/nvme0n1p2 ext4   rw,relatime
```

### Add a library on another drive
To keep games off the system drive, add a library folder on a second drive. The drive must be:
* **Local** - not a network share (CIFS/SMB or NFS); Proton breaks on network filesystems
* **Linux-formatted** - ext4 or btrfs; Proton has problems with NTFS
* **Writable by your user**

1. Create the folder and give your user ownership:
   ```bash
   $ sudo mkdir -p /mnt/storage/SteamLibrary
   $ sudo chown $USER: /mnt/storage/SteamLibrary
   ```
2. In the install dialog, click the ***gear*** next to ***INSTALL TO***, or open ***Settings > Storage***
3. Add `/mnt/storage/SteamLibrary` as a new library folder
4. Select it in the install dialog. To make it the default, open ***Settings > Storage***, select the
   library and choose ***Make Default***

## Run a game

### Enable Proton
Native Linux games run as-is. Windows games need Proton enabled:
1. Launch Steam from the app menu or with `steam` and log in
2. Open ***Settings > Compatibility*** and enable ***Enable Steam Play for all other titles***
3. Choose ***Proton Experimental***, or ***GE-Proton*** if you added `proton-ge-bin`
4. Install a game from the library and press ***Play***

To force a specific Proton version for one game, right-click it and choose
***Properties > Compatibility***.

### Launch options
Set per-game launch options under ***Properties > General > Launch Options***. `%command%` stands for
the game's own command line.

* `gamemoderun %command%` - turns on gamemode tuning while the game runs
* `PROTON_LOG=1 %command%` - writes a Proton log to `~/steam-<appid>.log`
* `DXVK_HUD=fps %command%` - shows an FPS overlay in DirectX games

## Remote Play
***Steam Remote Play*** streams a game from a host with a GPU to another machine on the LAN. The host
does all the rendering, so the client doesn't need a discrete GPU.

***Big Picture*** is a different feature: Steam's full-screen interface for TVs and controllers (the
same UI as the Steam Deck). It doesn't stream anything itself, but it's a good front end on a client
connected to a TV.

### How it works
* **Host** - runs the game, captures the screen and encodes it as H.264/HEVC video with the GPU's
  hardware encoder (NVENC on NVIDIA, VAAPI on AMD/Intel), then streams it over the network
* **Client** - decodes the video and sends keyboard, mouse and controller input back to the host.
  Integrated graphics with hardware decoding is ideal; CPU-only decoding also works at 1080p60 on most
  modern CPUs, with some extra latency and CPU load
* **Network** - matters more than either machine's hardware. Use wired Ethernet if possible, or
  5 GHz Wi-Fi

### Host setup
Open the Remote Play ports on the host:
```nix
{
  programs.steam.enable = true;
  programs.steam.remotePlay.openFirewall = true;
}
```

This opens UDP 27036 for discovery, plus TCP 27036 and UDP 27031-27035 for streaming. The host must
stay logged into a desktop session with Steam running. An X11 desktop captures most reliably.

### Client setup
The client can be either:
* The full Steam client, which runs fine on integrated graphics
* The lightweight ***Steam Link*** app (Flatpak, Android, iOS, Raspberry Pi)

On a NixOS client running the full Steam client, open UDP 27036 so the client can hear the host
announcing itself. Without this, the host doesn't appear in the client's list. The stream itself
arrives as replies on a connection the client opened, so no other ports are needed:
```nix
{
  programs.steam.enable = true;
  networking.firewall.allowedUDPPorts = [ 27036 ];
}
```

### Stream a game
1. Log into the same Steam account on both machines
2. Start Steam on the host and leave it running
3. On the client, open the game in the library. The ***Install*** button changes to ***Stream***
   when the host is found and has the game installed
4. Click ***Stream***. The game launches on the host and its video appears on the client

### Sunshine and Moonlight
If Steam Remote Play is unreliable, ***Sunshine*** (host) with ***Moonlight*** (client) is an
alternative. It generally has lower latency and can stream any app or the whole desktop, not just
Steam games.
```nix
# Host
{
  services.sunshine = {
    enable = true;
    openFirewall = true;
    capSysAdmin = true;   # needed for KMS screen capture on Wayland
  };
}

# Client
{ pkgs, ... }:
{
  environment.systemPackages = [ pkgs.moonlight-qt ];
}
```

**References**
* [Sunshine](https://github.com/LizardByte/Sunshine)
* [Moonlight](https://moonlight-stream.org)

## Updates
On NixOS, Steam is updated in two separate layers: Steam updates its own client and content, and
NixOS updates the package that launches it. Both work normally, and you should allow both.

### Steam client updates
The Steam client, games, Proton and the Steam Linux Runtimes all update through Steam itself. They're
downloaded into `~/.local/share/Steam` rather than the Nix store, so they work the same as on any
other distro.

* Allow these updates; an outdated client soon fails to log in or download games
* The beta client (***Settings > Interface > Client Beta Participation***) is optional; stay on the
  stable client unless you need a fix that's only in the beta

### Nix package updates
`pkgs.steam` is only a small bootstrap launcher plus the sandboxed FHS environment that provides the
system libraries Steam runs on. It updates only when you update nixpkgs and rebuild:
```bash
$ nix flake update
$ sudo nixos-rebuild switch --flake .#<hostname>
```

If Steam stops starting right after a client update, the client usually needs newer libraries than
the FHS environment provides. Update nixpkgs and rebuild to fix it.

## Troubleshooting
* **Steam won't start after a client update** - update nixpkgs and rebuild (see
  [Nix package updates](#nix-package-updates)). As a stopgap, delete Steam's bundled runtime and
  relaunch; Steam downloads it again and installed games aren't touched:
  ```bash
  $ rm -rf ~/.local/share/Steam/ubuntu12_32/steam-runtime
  ```
* **A Windows game won't start** - look it up on [ProtonDB](https://www.protondb.com) for known
  working Proton versions and launch options, then try a different Proton version
* **Steam won't install or start** - check that the Steam packages are allowed as unfree and that
  you used `programs.steam.enable` rather than adding the package directly
* **A second library drive fails** - format it as ext4 or btrfs; Proton has problems with NTFS
* **Running a Linux game from outside Steam** - use `steam-run ./game` to run the binary in the same
  FHS environment Steam uses

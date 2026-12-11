# Roblox Studio <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

***Roblox Studio*** is the editor used to build Roblox games and experiences. Roblox's Wine block
only affects the Roblox player, so Studio still runs on Linux under Wine via ***Vinegar***, which
bundles a tuned Wine build (`kombucha`) and DXVK.

### Quick links
- [.. up dir](..)
- [Installation](#installation)
  - [Install Vinegar](#install-vinegar)
  - [First run - configure Vinegar](#first-run---configure-vinegar)
  - [Second run - install Wine and Studio](#second-run---install-wine-and-studio)
- [Troubleshooting](#troubleshooting)
  - [NVIDIA](#nvidia)
  - [No sound](#no-sound)

## Installation
Install Vinegar, run it once to configure it, then run it again to let it install Wine and Studio.

### Install Vinegar
1. Ensure flatpak is installed
2. Install Vinegar
   ```bash
   $ flatpak install flathub org.vinegarhq.Vinegar
   ```

### First run - configure Vinegar
Launch Vinegar and set the options below before starting Studio, then close Vinegar.
```bash
$ flatpak run org.vinegarhq.Vinegar
```

The defaults are mostly right. These were tested on a single NVIDIA GPU (GTX 1660, open driver)
driving one monitor under XFCE/X11:

- **Web Pages** - `on`, Studio needs it to sign in and for some UI panels
- **Wine Installation** - leave the default `kombucha`; only change it if a Studio update breaks
- **Graphics Mode** - `DXVK`, the best tested path on NVIDIA; try `Vulkan` only if the 3D viewport
  flickers or crashes
- **Virtual Desktops** - `off`, Studio's many popups and docked panels behave better as normal
  windows
- **Graphics Card** - `System Default` unless the machine has more than one GPU
- **Launcher Command** - leave empty; gamescope adds nothing for an editor
- **Share Activity on Discord** - `off` unless Discord is running and you want status shared
- **GameMode** - `off` unless the host runs the `gamemoded` daemon, otherwise it does nothing
- **Debug** - `off`; enable only to capture Wine logs for a bug
- **Fast Flags** and **Deployment Overrides** - leave empty

Close the configuration editor

### Second run - install Wine and Studio
When you launch Vinegar for the second time it will automatically download Wine `kombucha` and Roblox
Studio using the settings from the first run.

1. Sign in to Studio once it opens
2. 

## Troubleshooting

### NVIDIA
Flatpak apps need an `org.freedesktop.Platform.GL.nvidia-*` runtime matching the host driver
version. `flatpak update` normally pulls it in; check with:
```bash
$ flatpak list | rg GL.nvidia
```

### No sound
If Studio is silent on a PipeWire host, add an Environment Variable in Vinegar:
`PULSE_SERVER` = `unix:/run/user/<uid>/pulse/native`, replacing `<uid>` with the output of `id -u`

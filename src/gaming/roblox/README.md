# Roblox <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

Roblox, created in 2006, is a platform for many different types of games and experiences. You can 
create or consume games on the platform. Robux is a way to spend and earn real currancy on the 
platform. You interact with the Roblox platform via your avatar which appears in the games and 
experiences you play or interact with. You can earn items to customize your avatar or spend currancy 
to buy them.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Parental Controls](#parental-controls)
  - [Scams](#scams)
- [Installation](#installation)
  - [Waydroid](#waydroid)
  - [Sober](#sober)
  - [Wine](#wine)
  - [Roblox Studio](#roblox-studio)
- [Games](#games)
  - [Arsenal](#arsenal)
  - [Rivals](#rivals)

### Linked pages
- [Roblox Studio](studio/README.md)
- [Rojo](rojo/README.md)

## Overview
Roblox is free to create an account but avatar items, in-game perks, passes and more cost real money 
via Robux purchases their in game currancy.

### Parental Controls
Age requirements and restrictions are enforced.

### Scams
Its easy to get scammed on Roblox by clicking links where people are saying you get free Robuxs. Be 
careful to not click any links.

## Installation
NixOS is not officially supported by Roblox however there are a few different packages that can be 
installed for NixOS to provide third party support for Roblox with mixed success.

### Waydroid
***Waydroid*** runs the Android version of Roblox in a containerized environment with the community 
reporting some success

### Sober
***Sober*** is an Android emulator that has been configured specifically to be able to run Roblox. It
is a community effort because Roblox hasn't invested in the Linux space.

1. Ensure flatpak is installed
2. Install Sober
   ```bash
   $ flatpak install flathub org.vinegarhq.Sober
   ```
3. Run Roblox
   ```bash
   $ flatpak run org.vinegarhq.Sober
   ```

### Wine
There are several Wine based approaches using vanilla ****Wine**** or with custom configuration via
***Grapejuice*** or ***Vinegar*** but they are not reliable as Roblox has deliberately blocked
Wine-based solutions due claiming anti-cheat concerns. Community feedback confirms that by early
2024 Roblox stopped working via Wine based methods.

### Roblox Studio
The Wine block only affects the Roblox player. ***Roblox Studio*** still runs under Wine via
***Vinegar***; see [Roblox Studio](studio/README.md). To write the code outside Studio and keep it
in git, see [Rojo](rojo/README.md).

## Games
Many different games are available on Roblox. Some you have to pay for access using currancy others 
are free to play. Creators have the option of charging for play. It has become quite lucrative with 
so many kids playing and paying for games.

### Arsenal

### Rivals

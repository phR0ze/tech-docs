# eero <img style="margin: 6px 13px 0px 0px" align="left" src="../../data/images/logo_36x36.png" />

Setting up and hardening an ***eero*** mesh Wi-Fi system (written against the eero 6), including
device access control and a guest network.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Limitations](#limitations)
- [Initial setup](#initial-setup)
  - [Gateway eero](#gateway-eero)
  - [Adding mesh nodes](#adding-mesh-nodes)
- [Network settings](#network-settings)
  - [Security mode](#security-mode)
  - [Software updates](#software-updates)
  - [DNS](#dns)
  - [UPnP and port forwarding](#upnp-and-port-forwarding)
- [Device access control](#device-access-control)
  - [New device notifications](#new-device-notifications)
  - [Unassigned device control](#unassigned-device-control)
  - [Profiles](#profiles)
  - [Blocking a device](#blocking-a-device)
- [Guest network](#guest-network)
  - [Enable guest access](#enable-guest-access)
  - [Client isolation caveats](#client-isolation-caveats)
- [Separate guest router](#separate-guest-router)
- [eero Plus](#eero-plus)

## Overview
The eero 6 (model `N010001`) is a Wi-Fi 6 (AX1800) dual-band mesh system. Each unit can act as the
***gateway*** (plugged into the modem) or as a mesh ***node*** extending the network. It is managed
entirely through the eero mobile app and receives firmware updates automatically.

### Limitations
- ***Cloud managed only*** — there is no local web admin UI; an eero/Amazon account is required
- No VLANs and very limited firewall control, so you can't build a custom-segmented guest subnet
- Many filtering features (content filters, app blocking, ad/threat blocking) require ***eero Plus***

## Initial setup

### Gateway eero
1. Install the `eero` app (iOS/Android) and sign in or create an account
2. Power off the modem, connect it to one of the eero's Ethernet ports, then power both on
3. In the app tap `Start setup` and follow the prompts; the app finds the eero over Bluetooth
4. Choose the network name (SSID) and a strong password
   - If you're replacing an old router, reusing the old SSID/password lets existing devices
     reconnect without changes — but only do this if the old password wasn't shared widely
5. Let the eero install any pending firmware update before continuing

**Bridge mode** — if another device must stay the router (e.g. an ISP gateway you can't bypass),
`Settings > Network settings > DHCP & NAT > Bridge`. In bridge mode most eero features (profiles,
guest network, blocking, eero Plus) are disabled, so prefer `Automatic` (router mode).

### Adding mesh nodes
1. `Home > + (Add or replace devices) > Add eero devices`
2. Place nodes no more than about two rooms apart, in the open, off the floor
3. ***Wired backhaul*** — if you can run Ethernet between units, connect them; the eeros detect it
   automatically and free the wireless bands for clients
4. Check each node's connection quality in the app; move any node reporting a weak signal closer

## Network settings
All under `Settings > Network settings` unless noted.

### Security mode
- Enable `WPA3` — eero runs WPA2/WPA3 transition mode so older clients still connect
- Use a unique, long passphrase; avoid reusing the password from a previous router

### Software updates
- `Settings > Software updates` — updates install automatically; set the update window to a time
  the network is idle (e.g. overnight)
- Confirm periodically that your hardware model is still receiving updates; an end-of-life router is
  the single biggest risk to the network

### DNS
- `DNS` — defaults to the ISP; switch to a custom resolver if desired (e.g. `1.1.1.1` / `9.9.9.9`)
- Note eero Plus's ad/threat blocking works through eero's own DNS and is bypassed by custom DNS

### UPnP and port forwarding
- `UPnP` — turn ***off*** unless a specific device (game console, etc.) requires it; it lets any
  device on the LAN open inbound ports without your involvement
- `Reservations & port forwarding` — add explicit forwards only for services you actually expose,
  and review the list occasionally

## Device access control
eero has no MAC allow-list, but notifications plus ***Unassigned Device Control*** give you an
approve-before-access workflow.

### New device notifications
`Settings > Notifications` — enable ***New device***. You're alerted whenever an unrecognized device
joins, even if it knows the Wi-Fi password.

### Unassigned device control
Any device not assigned to a profile lands in the ***Unassigned*** profile. Its controls are off by
default.

1. `Home` tab, tap the `Unassigned` profile icon
2. Enable `Unassigned Device Controls`
3. ***Pause*** the Unassigned profile — new devices now join Wi-Fi but get no internet access
4. When the new-device notification arrives, assign the device to a profile to approve it, or block it

**WARNING:** assign all your existing devices to profiles ***before*** pausing Unassigned, or they
will lose internet access too.

### Profiles
- `Home > Profiles > Add a profile` — group devices per person or purpose (e.g. `Kids`, `IoT`)
- Profiles support pausing and scheduled pauses for free; content filtering per profile needs eero Plus

### Blocking a device
`Devices > <device> > ⋯ > Block device`. The device is disconnected and can't rejoin, even with the
correct password. Blocked devices are listed under `Settings > Network settings > Blocked devices`.

## Guest network

### Enable guest access
1. `Settings > Guest access` (also on the Home tab) and toggle it on
2. Set a guest SSID and a password ***different*** from the main network
3. Use `Share` to send guests the credentials or a QR code
4. Toggle it off when not in use, and rotate the password after visits

Guests get internet access but can't see or reach devices on the main network.

### Client isolation caveats
The ***AirSnitch*** research (NDSS 2026) showed that Wi-Fi client/guest isolation could be bypassed on
every router tested, consumer and enterprise alike, by a client already connected to the network. It
doesn't break WPA2/WPA3 encryption; instead it abuses shared group keys, routing traffic back through
the gateway, and internal switching behaviour.

Practical takeaways:
- Treat the guest network as a convenience, not a hard security boundary
- Only hand the guest password to people you'd trust on the network anyway
- Keep sensitive LAN services (NAS, printers, admin UIs) password protected and on encrypted protocols
- For real separation use separate hardware — see [Separate guest router](#separate-guest-router)

**References**
- [AirSnitch](https://www.airsnitchattacks.com/)
- [AirSnitch NDSS 2026 paper](https://www.cs.ucr.edu/~zhiyunq/pub/ndss26_airsnitch.pdf)

## Separate guest router
If you have a second router and want physical separation from guests, chain it ***in front of*** the
eero:

```
modem ──> guest router (guest Wi-Fi) ──> eero gateway (router mode) ──> main network
```

- Guests on the outer router only see the eero's WAN address; the eero's NAT/firewall blocks
  unsolicited inbound connections to the main network
- Downsides: double NAT (can affect gaming, VPNs and port forwarding) and all main-network traffic
  passes through the outer router — only do this if that router still receives security updates
- ***Never*** chain it the other way (`modem ──> eero ──> guest router`); guests would then route out
  through the main network and be able to reach its devices

## eero Plus
Paid subscription (monthly or yearly) adding:
- Content filters and `Block & Allow Sites` per profile
- App blocking
- Ad and threat blocking (DNS based)
- Extra controls for the Unassigned profile
- Bundled VPN, password manager and identity protection (varies by region)

**References**
- [eero: Unassigned Device Control](https://support.eero.com/hc/articles/38272218181403-Unassigned-Device-Control)
- [eero: Block unwanted devices](https://support.eero.com/hc/articles/115001613323)
- [eero: Managing notifications](https://support.eero.com/hc/en-us/articles/360036384771-How-do-I-manage-notifications-in-the-eero-App)
- [eero Plus guide](https://blog.eero.com/eero-plus-guide)

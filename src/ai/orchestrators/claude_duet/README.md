# Claude Duet <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Claude Duet is Anthropic's ***proactive agent*** app. It checks connected tools like email and
calendar, picks up tasks without being asked, works in the background on its own cloud computer,
and checks with you before it acts on your behalf. Unlike [OpenBot](../openbot/README.md) or
[T3 Code](../t3code/README.md) it doesn't drive other agents' CLIs; it is a single Claude agent
built for everyday work rather than coding.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Availability](#availability)
  - [How it works](#how-it-works)
  - [Workspace](#workspace)
- [Safety and privacy](#safety-and-privacy)
  - [Approvals](#approvals)
  - [Data](#data)
  - [Payments](#payments)

## Overview

### Availability
* **Status** - research preview by waitlist on 2026-10-21; out of preview with no waitlist on
  2026-12-10
* **Plans** - Pro, Max, Ultra and Team; on Team it turns on 2026-12-17 unless an owner changes it
* **Regions** - everywhere Claude is supported except the EEA, the UK and Switzerland
* **Platforms** - iOS, Android, Mac and the web
* **Cost** - no separate price; it uses the same usage limits as the rest of Claude

### How it works
* Carries over your ***memory***, ***skills*** and ***connected apps*** from your Claude account,
  with access to the 6,000+ connectors and plugins in the Claude Marketplace
* Runs on a cloud virtual machine with its own browser, so your laptop or phone doesn't need to be
  on; it can use your own computer instead if you allow it
* Sends a ***morning brief*** and checks connected accounts every few hours; tell it what you want
  to hear about and how often
* Notifies you when a task is done or needs review; you can watch its browser and take over at any
  time

### Workspace
As described by Duet itself in December 2026, not by Anthropic's docs:
* Each workspace is an Ubuntu 24.04 machine with 4 cores and about 15 GB of memory
* Installs common packages with `apt`, `pip` or `npm` as a job needs them, and asks before
  anything less common
* Runs command-line tools, scripts, builds and tests, chained together
* **Not always on** - it shuts down after a quiet spell, so long-running services and saved files
  don't last between sessions
* No Windows or macOS desktop apps, e.g. [Roblox Studio](../../../gaming/roblox/studio/README.md)
  won't run there

## Safety and privacy

### Approvals
* Before sending an email, making a purchase and similar actions it shows the action, the
  destination and the content, including every recipient, then waits for approval
* "Don't ask me again" rules never cover paying or sending money, deleting an order or creating an
  account
* Scheduled routines don't always ask first
* **Off-limits** even with approval: trading securities, moving money between accounts, and
  accessing someone else's account
* It is designed not to see passwords typed into its sign-in form, browser cookies or sign-in
  tokens

### Data
* Conversation history and memory are kept until you delete your Claude Duet data from the app's
  settings
* Disconnecting an app stops new access and deletes Claude's copy of its sign-in token; revoke
  Claude in the service's own settings to cut access at the source
* Its browser sends a distinct User-Agent header and comes from published IP addresses

### Payments
Duet can pay for purchases you approve through ***Link***, Stripe's wallet (US, with a US payment
method). Each payment uses a one-time card limited to that merchant and amount, approved in the
Link app or at `app.link.com`, so your real card number is never shared.

**References**
* [Introducing Claude Duet](https://claude.com/resources/articles/claude-duet)
* [Claude Duet is out of research preview](https://claude.com/changelog/claude-duet-out-of-research-preview)
* [Claude Duet Safety, Privacy, and Security](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security)
* [Claude Duet can now pay with Link](https://claude.com/changelog/claude-duet-pays-with-link)

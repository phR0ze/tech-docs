# Pangolin Monitoring <img style="margin: 6px 13px 0px 0px" align="left" src="../../../../data/images/logo_36x36.png" />

[Pangolin](../README.md) records every login, admin change, HTTP request and client session in
its own audit logs, but those logs only live in the dashboard and expire with the org's retention
setting. To alert on them or keep them longer, send them to a receiver you control. This page covers
the webhook side: getting Pangolin to POST its events to a receiver on the VPS.

This page assumes the NixOS deployment from the main doc (`services.oci.pangolin`). The receiver in
this setup is the `oversight` agent (`apps.security.oversight` in
[nixos-config](https://github.com/phR0ze/nixos-config)), but the Pangolin side is the same for any
HTTP receiver.

### Quick links
- [.. up dir](..)
- [Two Kinds of Webhooks](#two-kinds-of-webhooks)
- [Event Streaming Webhook](#event-streaming-webhook)
  - [Log Types](#log-types)
  - [How Delivery Works](#how-delivery-works)
  - [Prepare the Receiver](#prepare-the-receiver)
    - [Listen on the Bridge Gateway](#listen-on-the-bridge-gateway)
    - [Open the Firewall to Pangolin Only](#open-the-firewall-to-pangolin-only)
    - [Generate the Bearer Token](#generate-the-bearer-token)
  - [Create the Destination](#create-the-destination)
  - [Payload Format](#payload-format)
  - [Verify Delivery](#verify-delivery)
  - [Receiver Requirements](#receiver-requirements)
- [Alert Rule Webhooks](#alert-rule-webhooks)
- [Troubleshooting](#troubleshooting)

## Two Kinds of Webhooks
Pangolin has two unrelated features that POST JSON to a URL. Both are
***[Enterprise Edition](../README.md#enterprise-edition) or Pangolin Cloud only***.

|               | Event Streaming                   | Alert Rules                              |
| ------------- | --------------------------------- | ---------------------------------------- |
| What it sends | Audit log rows, batched           | One event per state change               |
| Use it for    | Security and audit trail          | Uptime - sites, resources, health checks |
| Dashboard     | `LOGS & ANALYTICS >Streaming`     | `ALERTING >Alert rules`                  |
| Body          | `[{event, timestamp, data}, ...]` | `{event, timestamp, data}`               |

Event Streaming is the one to start with - it's the full record of who did what. Alert rules are
covered [at the end](#alert-rule-webhooks).

## Event Streaming Webhook

### Log Types
Each destination picks which log types it receives. The `event` field in every item names its type:

| `event`      | Dashboard log       | Contents                                                            |
| ------------ | ------------------- | ------------------------------------------------------------------- |
| `request`    | HTTPS Request Logs  | Every HTTP request through Traefik, allowed or denied - high volume |
| `access`     | Authentication Logs | Resource logins, allowed or denied                                  |
| `action`     | Admin Action Logs   | Dashboard and API changes, by user or API key                       |
| `connection` | Network Logs        | Private resource sessions from Pangolin clients                     |

SSH and AI session logs aren't streamable.

### How Delivery Works
Upstream documents only part of this; the rest is from reading Pangolin's source (`1.26.0`):
* **Polled, not pushed** - Pangolin checks its log tables every 30 seconds and sends up to 250 rows
  per request, so an event shows up at the receiver within about 30 seconds
* **At-least-once** - the destination's position only advances after a `2xx`. A timeout (30
  seconds), connection error or any other status resends the same batch later
* **Back-off** - after consecutive failures it waits 1, 2, 5, 10, then 30 minutes between attempts.
  The back-off resets when Pangolin restarts; the position doesn't
* ***Backlog dropped after 24 hours*** - a destination failing for a full day is skipped ahead to
  the newest row and everything in between is lost
* **No backfill** - a new destination starts at the newest row; history is never replayed
* **Independent destinations** - each destination and log type has its own position, so one dead
  receiver doesn't hold up another
* **Every row carries its ID** - `data.id` is the row's auto-increment key in its log table, which
  is what makes duplicates and gaps detectable

### Prepare the Receiver

#### Listen on the Bridge Gateway
Pangolin runs in a container on the stack's podman bridge (`podman-pangolin`), so the receiver only
needs to be reachable from that bridge - never from the internet. Listen on the bridge's gateway
address, the host's side of the bridge:
```bash
$ ip -4 -br addr show podman-pangolin      # e.g. podman-pangolin UP <gateway-ip>/24
```
The module's addressing is fixed: the gateway is `.1` and the pangolin container is `.2` of the
stack's `subnet`. `oversight` listens on `<gateway-ip>:9872` by default and binds with
`IP_FREEBIND`, so it can start before podman has created the bridge.

Use the gateway IP in the destination URL, not `host.containers.internal` - that name can resolve to
another host address, where nothing is listening.

#### Open the Firewall to Pangolin Only
Allow the port only from the pangolin container on the bridge, the same way the module opens the
host's CrowdSec LAPI to its agent:
```nix
networking.firewall.extraInputRules = ''
  iifname "podman-pangolin" ip saddr <pangolin-ip> tcp dport 9872 accept
'';
```
`apps.security.oversight` adds this rule itself on a Pangolin host.

#### Generate the Bearer Token
The receiver should reject anything without the shared token. Generate one and put it in the VPS's
`secrets.enc.yaml`:
```bash
$ openssl rand -hex 32
```
```yaml
oversight:
    pangolinToken: <token>
```
Keep a copy at hand for the destination form - Pangolin and the receiver must hold the same value.

### Create the Destination
1. Switch into the org whose logs you want (top-left org switcher) - destinations are per org
2. Navigate to `LOGS & ANALYTICS >Streaming` and click `Add destination`
3. Choose `HTTP webhook`
4. On the `Settings` tab:
   * `Name` e.g. `oversight`
   * `URL` `http://<gateway-ip>:9872` - plain HTTP is fine, the traffic never leaves the host
   * `Authentication` `Bearer token`, then paste the token
5. Leave the `Headers` tab at its defaults
6. Leave `Custom body template` **off** on the `Body` tab - receivers like `oversight` expect the
   default `{event, timestamp, data}` items
7. Set `Payload format` to `JSON array`
8. Select the log types to stream - all four for a complete audit trail
9. Save

***Only events recorded after this point are sent***, so generate one before checking the receiver
(see [Verify Delivery](#verify-delivery)).

### Payload Format
With `JSON array`, each request is a POST with `Content-Type: application/json` and
`Authorization: Bearer <token>`, carrying a batch of items:
```json
[
  {
    "event": "access",
    "timestamp": "2026-01-15T12:34:56.789Z",
    "data": {
      "id": 1042,
      "orgId": "example",
      "action": false,
      "resourceId": 7,
      "ip": "203.0.113.50",
      "userAgent": "Mozilla/5.0 ..."
    }
  }
]
```
* `timestamp` is ISO 8601 in UTC
* `data` is the complete stored log row, so its fields differ per log type
* `headers`, `query` and `metadata` on request rows arrive as JSON *strings*, not nested objects
* The other formats are `NDJSON` (one item per line, `application/x-ndjson`) and
  `One event per request` - pick whichever the receiver parses; `oversight` accepts all three
* A custom body template can only use `{{event}}`, `{{timestamp}}` and `{{data}}` (unquoted, it's
  inlined as raw JSON) - field paths like `{{data.orgId}}` don't work

### Verify Delivery
1. Confirm the receiver is up and rejects unauthenticated requests, from the VPS:
   ```bash
   $ curl -s -o /dev/null -w '%{http_code}\n' -X POST http://<gateway-ip>:9872/   # 401
   ```
2. Generate an event: open a protected resource in a private browser window and log in, or change
   any setting in the dashboard
3. Within about 30 seconds the receiver should log the batch. With `oversight`:
   ```bash
   $ journalctl -u oversight -f      # "received N item(s): ..."
   $ oversight events -f             # the mapped events
   ```
4. Back in `LOGS & ANALYTICS >Streaming`, the destination should show no last error

### Receiver Requirements
When writing or choosing a receiver, Pangolin's delivery model puts these on it:
* **Acknowledge only what's stored** - return `2xx` after the batch is durable, and an error
  (e.g. `503`) if storing failed, so Pangolin resends it
* **Answer within 30 seconds** - a slower reply counts as a failure and the batch comes again
* **Deduplicate** - key on org, log type and `data.id`; at-least-once means repeats happen
* **Detect gaps** - `data.id` is sequential per log table, so a jump after a long outage means
  Pangolin dropped rows. With more than one org, IDs skip legitimately, since orgs share the tables
* **Check the token first** - before reading the body, with a constant-time compare
* **Redact before storing** - request rows carry the full original URL, which can hold tokens
* **Expect volume** - `request` rows include every allowed request; `oversight` only counts those
  and stores denied ones as events, capped per hour

## Alert Rule Webhooks
Alert rules watch sites, resources and health checks, and fire on state changes: a site going
online or offline, a resource or health check turning healthy or unhealthy, or either direction
(the `toggle` triggers). A rule can have several actions - email, a webhook, or integrations like
PagerDuty and Opsgenie. Create them under `ALERTING >Alert rules`, or with `Create alert rule` next
to the uptime graph on a site or resource page.

A webhook action POSTs one JSON object per event:
```json
{
  "event": "site_offline",
  "timestamp": "2026-01-15T12:34:56.789Z",
  "data": { "orgId": "example", "siteId": 42, "siteName": "homelab" }
}
```
`data` always includes `orgId`, plus the subject:
* `site_online`, `site_offline`, `site_toggle` - `siteId`, `siteName`
* `resource_healthy`, `resource_unhealthy` - `resourceName`; `resource_toggle` adds `resourceId`
* `health_check_healthy`, `health_check_unhealthy` - `healthCheckName`; `health_check_toggle` adds
  `healthCheckId`

Upstream doesn't yet document the action's auth options, so check the form for what it offers
before pointing it at a receiver that requires a token.

**References**
* [Event Streaming - Pangolin Docs](https://docs.pangolin.net/manage/analytics/streaming)
* [HTTP Webhook Destination - Pangolin Docs](https://docs.pangolin.net/manage/analytics/streaming/http)
* [Alert Rules - Pangolin Docs](https://docs.pangolin.net/manage/alerting/alert-rules)

## Troubleshooting
| Symptom                                | Cause / fix                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Destination's last error is a timeout  | The container can't reach the receiver - wrong address in the URL, receiver not on the gateway, or no firewall rule |
| Destination's last error is `401`      | Token mismatch between the destination and the receiver's secret - re-paste it in both                              |
| No error, but nothing arrives          | No new rows since the destination was created - generate an event                                                   |
| The same rows arrive twice             | Expected with at-least-once delivery - the receiver must deduplicate on `data.id`                                   |
| A jump in `data.id` between batches    | The receiver was down for over 24 hours and Pangolin skipped the backlog, or another org used the IDs               |
| Works with the gateway IP, not by name | `host.containers.internal` resolved to an address the receiver doesn't listen on - use the gateway IP               |

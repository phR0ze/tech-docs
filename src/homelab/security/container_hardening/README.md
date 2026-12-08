# Container Hardening <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Guidelines for hardening a podman-run, internet-exposed homelab service on NixOS, taken from
hardening OneUp for public access through Pangolin. The goal is to make every layer ***assume the
one in front of it has failed***. A break-in to the app shouldn't be able to run dropped binaries,
write outside its data dir, or dial anywhere, the LAN included. A container escape should land as
an unprivileged host user that is still under the egress rule. And the app should be reachable
only through the reverse proxy, seeing the real client address.

The reference implementation is
[nixos-config/modules/services/oci/oneup.nix](https://github.com/phR0ze/nixos-config/blob/main/modules/services/oci/oneup.nix).
Copy from it rather than from older `services.oci.*` modules, which still run rootful on a podman
network.

### Quick links
- [.. up dir](..)
- [Prerequisites](#prerequisites)
- [Image](#image)
- [Container Runtime](#container-runtime)
- [Rootless Podman](#rootless-podman)
- [Network Ingress](#network-ingress)
- [Client Addresses](#client-addresses)
- [Network Egress](#network-egress)
- [Application](#application)
- [Operations](#operations)
- [Checklist](#checklist)
- [Verifying After Deploy](#verifying-after-deploy)
- [Known Gaps](#known-gaps)

## Prerequisites
These steps assume the image:
* runs as a fixed non-root user (e.g. the distroless `65532`), with no root-then-drop-privileges
  entrypoint (PUID/PGID style) that needs `CAP_SETUID`/`CAP_CHOWN` at startup
* writes only to its declared data volume and `/tmp`, never to its own rootfs at startup
* makes no outbound connections, or only to a short, known list (see
  [Network Egress](#network-egress))
* is a single container. A service with its own database needs a rootless pod instead

Check each before turning a setting on: see the `capDropAll`/`readOnlyRootfs` notes in
`modules/types/service.nix`.

## Image
* ***Pin by digest, fetch with Nix.*** Use
  `imageFile = pkgs.dockerTools.pullImage { imageDigest; hash; }` and `pull = "never"`. Nix checks
  the hash at build time, the unit `podman load`s it from the store, and nothing is pulled at
  runtime, so a tag can't change under you. A floating tag (`latest`) is fine once pinned this way;
  `tag` then only names what gets loaded.
* Get both values with:
  ```bash
  $ nix run nixpkgs#nix-prefetch-docker -- --image-name <image> --image-tag <tag>
  ```
* ***Register for update alerts*** in `services.native.alerts.imageUpdates.images.<name>`. A
  versioned tag is compared against upstream releases; a floating tag with `digest` set reports a
  new build when the tag moves.
* Prefer minimal images: no shell or package manager, everything bundled (no CDN fetches at
  runtime).

## Container Runtime
`extraOptions` for the container:
* `--read-only --read-only-tmpfs=false` - read-only rootfs, without the exec-able `/run` and
  `/var/tmp` tmpfs podman otherwise adds
* `--tmpfs=/tmp:rw,noexec,nosuid,nodev,size=16m` - the only writable scratch space,
  non-executable
* data volume mounted `:rw,noexec,nosuid,nodev`, so nothing written there can be run either
* `--cap-drop=ALL` and `--security-opt=no-new-privileges`
* `--memory=<cap>` and `--pids-limit=<cap>`, sized to the app's real peak (OneUp: 256 MiB fits two
  concurrent 64 MiB Argon2 hashes; 128 pids)

## Rootless Podman
* Run it under the service's own user: `podman.user = cfg.user.name`, with `linger = true` on the
  user so its manager and `/run/user/<uid>` exist at boot. A container escape then lands as that
  unprivileged user rather than root.
* `--userns=keep-id:uid=<image uid>,gid=<image gid>` maps the image's user onto the service's host
  user. The data dir stays owned by `user.uid` on the host, so backups and restores (`chown`)
  don't change. Drop `user = "uid:gid"` from the container; the image's own user is used.
* Pin the subordinate id range rather than using NixOS's automatic one, so the egress rule can
  name it: `autoSubUidGidRange = false` plus `subUidRanges`/`subGidRanges` starting at
  `2000000000 + (uid - 2000) * 65536`, above the automatic ranges (which end below 1.91e9).
* Extend the unit with `f.extendContService { name; rootless = true; }`. It skips the
  `podman-network-<name>` dependency and leaves `ProtectHome` off, which would hide `/run/user`.
* A rootless container can't join a rootful podman network, so it gets no `subnet`/`ip`. Remove
  them from the module's options and from its `ociForward` call in `modules/default.nix`.

## Network Ingress
* ***No podman network.*** Rootless pasta only lets traffic in through published ports. Publish on
  loopback only (`127.0.0.1:<port>:<container port>`) when fronted by Caddy, and open no firewall
  port. Then only host processes (Caddy) can reach the app.
* Front it with Caddy (`caddy = true`), which terminates TLS and adds HSTS. Internet traffic comes
  Pangolin -> Newt -> Caddy -> app; LAN traffic comes straight to Caddy.
* Add `noStore = true` for apps serving static assets without an ETag (e.g. Nix-built images with
  a 1980 `Last-Modified`).

## Client Addresses
* If the app rate limits or logs by client address, have it trust `X-Forwarded-For` (OneUp:
  `TRUST_PROXY`) only when fronted by Caddy, and only because loopback publishing means nothing
  else can reach it.
* Set `forwardClientIp = true` on its Caddy proxies. By default Caddy appends the hop it received
  from, so behind Newt the last address is Newt's and every Pangolin client looks the same. With
  it, Caddy sends only the client address it resolved through `trustedProxies`
  (`trusted_proxies_strict`, right to left), via `header_up X-Forwarded-For {client_ip}`.
* Never trust an app that reads the ***leftmost*** `X-Forwarded-For` address this way: that one is
  client-supplied.

## Network Egress
* Add a per-service nftables table on the `output` hook matching
  `meta skuid { <uid>, <subid range> }`. Rootless pasta turns the container's connections into host
  sockets owned by that user, and an escaped process runs as those ids too, so the rule still holds
  after an escape (short of a kernel exploit to root). The subordinate range is included because an
  escaped process could switch to those ids with `newuidmap`.
* Default: accept `ct state established,related` (replies to Caddy) and reject everything else.
  Reject rather than drop (`tcp reset`, `icmpx admin-prohibited`) so blocked dials fail at once:
  ```nix
  networking.nftables.tables."${cfg.name}-egress" = {
    family = "inet";
    content = ''
      chain output {
        type filter hook output priority filter; policy accept;
        meta skuid { ${toString cfg.user.uid}, ${toString subIdStart}-${toString subIdEnd} } jump egress
      }

      chain egress {
        ct state established,related accept
        meta l4proto tcp reject with tcp reset
        reject with icmpx admin-prohibited
      }
    '';
  };
  ```
* An app that needs outbound access gets an ***allowlist***, never a blocklist of LAN ranges alone:
  * always reject anything local to the host (`fib daddr type { local, broadcast, multicast }`),
    the private, CGNAT, loopback and link-local ranges, and all of IPv6 (LAN hosts' global IPv6
    addresses can't be told apart from the internet's)
  * then allow only the specific destinations and ports it needs, plus DNS to systemd-resolved's
    stub (`127.0.0.53:53`) if it resolves names
* Assert `networking.nftables.enable`, since the containment is nftables-only.

## Application
Not enforced by the module, but expected of any app exposed this way:
* authentication on by default, with no open setup step once the first admin exists
* rate limits on every endpoint that checks a guessable secret, per client and globally
* strict security headers (CSP `'self'`), cookies `HttpOnly; Secure; SameSite=Strict`
* no secrets in logs, even at debug level

## Operations
* Nightly backup of the data dir, stopping the container for a consistent copy (see the
  `backup-<name>` unit in `oneup.nix`).
* Document in the module header how to get status, back up, restore, and read the egress table.

## Checklist
- [ ] Image pinned by `digest` and `hash`, loaded from the store, registered for update alerts
- [ ] Read-only rootfs with `--read-only-tmpfs=false`; `/tmp` and data volume `noexec,nosuid,nodev`
- [ ] All caps dropped, `no-new-privileges`, memory and pids capped
- [ ] Rootless under its own lingering user, `keep-id` onto the image's user, pinned subids
- [ ] No podman network; published on loopback only, no firewall port, fronted by Caddy
- [ ] `forwardClientIp` set if the app trusts `X-Forwarded-For`
- [ ] Egress table rejecting all new connections, or an explicit allowlist
- [ ] Backups and a module header covering status, backup, restore and debugging

## Verifying After Deploy
* `sudo -u <user> podman ps` shows the container running rootless
* `sudo nft list table inet <name>-egress` lists the rule
* `curl` to `<host-lan-ip>:<port>` from another machine fails; the app works through Caddy
* the app's logs show real client addresses, not Newt's or Caddy's

## Known Gaps
Deferred for OneUp, and likely to apply to the next service too:
* ***Private resources can set `X-Forwarded-For`.*** Caddy trusts it from Newt's address, but
  `*-vpn` resources are raw TCP that Newt relays with the client's own headers. Any Pangolin
  account holder can make Caddy believe a fake client address, which defeats per-client rate
  limits and pollutes logs, for every Caddy-fronted app. Fix: give public resources their own
  Caddy listener that trusts Newt, and leave private ones on 443, which doesn't.
* ***No edge ban for app brute force.*** If a public resource drops Pangolin SSO (`sso = false`),
  add a CrowdSec scenario on Traefik's logs that bans repeated 401/429 responses on the app's
  login endpoints. See [CrowdSec](../../../security/crowdsec/README.md).
* ***No request timeout in the app.*** OneUp has none; a timeout layer (about 30s) keeps stuck
  requests from piling up against the memory and pids caps.
* ***Pangolin SSO is a per-resource choice.*** Keeping it on puts a second, independent login in
  front of the app, but native clients can't get through it and must use a private resource with
  the Pangolin client. See [Pangolin](../../../networking/reverse_tunnel/pangolin/README.md).

**References**
* [Podman rootless networking (pasta)](https://docs.podman.io/en/latest/markdown/podman-run.1.html#network-mode-net)
* [Caddy reverse_proxy defaults](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#defaults)
* [Caddy trusted_proxies](https://caddyserver.com/docs/caddyfile/options#trusted-proxies)
* [nftables meta expressions](https://wiki.nftables.org/wiki-nftables/index.php/Matching_packet_metainformation)

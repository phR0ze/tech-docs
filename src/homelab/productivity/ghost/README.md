# Ghost <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Ghost is an open-source publishing platform for blogs and newsletters. It's a focused alternative to
WordPress: a fast Node.js app with a clean editor, built-in memberships and email newsletters, and no
plugin sprawl to keep patched.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Compared to WordPress](#compared-to-wordpress)
  - [Architecture](#architecture)
- [Getting Started](#getting-started)
  - [Prepare Secrets](#prepare-secrets)
  - [Deploy Ghost](#deploy-ghost)
  - [Front with Caddy](#front-with-caddy)
  - [Expose through Pangolin](#expose-through-pangolin)
  - [First run experience](#first-run-experience)
- [Configure Ghost](#configure-ghost)
  - [Email](#email)
  - [Themes](#themes)
- [Maintenance](#maintenance)
  - [Backup](#backup)
  - [Upgrade Ghost](#upgrade-ghost)
- [Troubleshooting](#troubleshooting)

## Overview

**References**
* [Ghost Docs](https://ghost.org/docs/)
* [Ghost Docker image](https://hub.docker.com/_/ghost)
* [Ghost configuration options](https://ghost.org/docs/config/)

There is no `services.ghost` module in nixpkgs, so Ghost is deployed as two OCI containers with
`virtualisation.oci-containers`: the official `ghost` image and the `mysql` database it requires in
production.

### Compared to WordPress
**Pros**
* ***Fast*** - Node.js app serving mostly static pages, no PHP or caching plugins to tune
* ***Batteries included*** - memberships, paid subscriptions, newsletters, SEO metadata, and
  structured data are built in rather than bolted on with plugins
* ***Smaller attack surface*** - no third-party plugin ecosystem to keep patched
* ***Modern editor*** - card-based Markdown-friendly editor

**Cons**
* ***Less extensible*** - customization is done through themes and integrations, not plugins
* ***MySQL only*** - SQLite is supported for development only
* ***Needs SMTP*** - member sign-ups and newsletters depend on a working mail provider

See [Blog software](../../../development/web/blog_software/README.md) for the WordPress notes.

### Architecture
| Component     | Image              | Purpose                                              |
| ------------- | ------------------ | ---------------------------------------------------- |
| `ghost`       | `ghost:6-alpine`   | Web app and admin UI, listens on `2368`              |
| `ghost-db`    | `mysql:8.0`        | Content, members, and settings                       |

* Both containers share a dedicated podman network `ghost` so Ghost reaches the database by name
* Ghost publishes `2368` on `127.0.0.1` only; [Caddy](../../../networking/reverse_proxy/caddy/README.md)
  terminates TLS in front of it
* Persistent state lives under `/var/lib/ghost`:
  * `/var/lib/ghost/content` - images, themes, and logs (`/var/lib/ghost/content` in the container)
  * `/var/lib/ghost/mysql` - database files

## Getting Started

### Prepare Secrets
Keep passwords out of the Nix store by passing them through an environment file readable only by root.

1. Create the directories
   ```bash
   $ sudo mkdir -p /var/lib/ghost/{content,mysql}
   ```
2. Create `/var/lib/ghost/db.env` for the database container
   ```bash
   MYSQL_ROOT_PASSWORD=<root-password>
   MYSQL_DATABASE=ghost
   MYSQL_USER=ghost
   MYSQL_PASSWORD=<db-password>
   ```
3. Create `/var/lib/ghost/ghost.env` for the Ghost container
   ```bash
   database__connection__password=<db-password>
   mail__options__auth__pass=<smtp-password>
   ```
4. Lock both down
   ```bash
   $ sudo chmod 600 /var/lib/ghost/*.env
   ```

### Deploy Ghost
1. Add the containers to the host's configuration
   ```nix
   { pkgs, ... }:
   {
     virtualisation.oci-containers.backend = "podman";
     virtualisation.oci-containers.containers = {
       ghost-db = {
         image = "mysql:8.0";
         environmentFiles = [ "/var/lib/ghost/db.env" ];
         volumes = [ "/var/lib/ghost/mysql:/var/lib/mysql" ];
         extraOptions = [ "--network=ghost" ];
       };

       ghost = {
         image = "ghost:6-alpine";
         dependsOn = [ "ghost-db" ];
         ports = [ "127.0.0.1:2368:2368" ];
         environment = {
           url = "https://blog.<your-domain>";
           database__client = "mysql";
           database__connection__host = "ghost-db";
           database__connection__user = "ghost";
           database__connection__database = "ghost";
           mail__transport = "SMTP";
           mail__from = "Blog <noreply@<your-domain>>";
           mail__options__host = "smtp.example.com";
           mail__options__port = "587";
           mail__options__auth__user = "<smtp-user>";
         };
         environmentFiles = [ "/var/lib/ghost/ghost.env" ];
         volumes = [ "/var/lib/ghost/content:/var/lib/ghost/content" ];
         extraOptions = [ "--network=ghost" ];
       };
     };

     # Create the shared podman network before either container starts
     systemd.services.podman-network-ghost = {
       wantedBy = [ "multi-user.target" ];
       before = [ "podman-ghost-db.service" "podman-ghost.service" ];
       requiredBy = [ "podman-ghost-db.service" "podman-ghost.service" ];
       serviceConfig.Type = "oneshot";
       serviceConfig.RemainAfterExit = true;
       script = ''
         ${pkgs.podman}/bin/podman network exists ghost || \
           ${pkgs.podman}/bin/podman network create ghost
       '';
     };
   }
   ```
2. Rebuild the host
   ```bash
   $ sudo nixos-rebuild switch
   ```
3. Verify both containers are up and Ghost connected to the database
   ```bash
   $ sudo podman ps
   $ journalctl -u podman-ghost -f | rg -i 'ghost booted|error'
   ```

**WARNING** the `url` must exactly match the public address including `https://`. Ghost uses it to
build every link, redirect, and email; a mismatch causes redirect loops or broken admin logins.

### Front with Caddy
Route the blog's hostname to the loopback port
```nix
services.caddy.virtualHosts."blog.<your-domain>".extraConfig = ''
  reverse_proxy 127.0.0.1:2368
'';
```

Ghost trusts `X-Forwarded-Proto` from the proxy, so it knows the request arrived over HTTPS and
doesn't redirect back to itself.

### Expose through Pangolin
A blog is meant to be public, but the admin UI at `/ghost` shouldn't be.

1. Create a public resource `blog` following
   [Expose a Caddy-fronted service](../../../networking/reverse_tunnel/pangolin/README.md#expose-a-caddy-fronted-service)
2. Keep Pangolin's SSO on for the resource, then open the resource's `Rules` tab and enable rules
3. Add rules so readers bypass SSO while the admin path still requires it
   * `Pass to Auth` - Path `/ghost/*`
   * `Always Allow` - Path `/*`
4. Verify in a private window that `https://blog.<your-domain>` loads without a login prompt and
   `https://blog.<your-domain>/ghost` asks for Pangolin SSO first

**Note** the `/members/*` paths must stay public so readers can sign up and log in to subscriptions.
The `/*` rule covers them.

### First run experience
1. Open `https://blog.<your-domain>/ghost`
2. Fill in the site title, your name, email, and a strong password to create the ***Owner*** account
3. Skip or complete the onboarding checklist
4. Navigate to `Settings >General` and confirm the site title, description, timezone, and
   publication language

## Configure Ghost

### Email
Ghost sends two kinds of email, and they're configured in different places:
* ***Transactional*** - staff invites, password resets, member sign-in links. Uses the SMTP settings
  from [Deploy Ghost](#deploy-ghost). Any SMTP provider works
* ***Bulk newsletters*** - only supported through Mailgun, configured under
  `Settings >Email newsletter >Mailgun settings`

Verify transactional mail by navigating to `Settings >Staff`, inviting a test address, and checking it
arrives.

### Themes
1. Navigate to `Settings >Design & branding >Customize`
2. `Change theme` to browse the official themes, or `Upload theme` with a `.zip`
3. Uploaded themes land in `/var/lib/ghost/content/themes`


## Maintenance

### Backup
Everything needed to restore lives in two places:
* ***Database*** - dump it rather than copying the live files
  ```bash
  $ sudo podman exec ghost-db sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" ghost' > ghost.sql
  ```
* ***Content*** - copy `/var/lib/ghost/content` (images and themes)

`Settings >Advanced >Import/Export` also exports posts and settings as JSON, which is useful for
migrating but doesn't include images.

### Upgrade Ghost
The `ghost:6-alpine` tag follows the latest `6.x` release. Ghost runs its database migrations on start.

1. Take a [backup](#backup) first; migrations can't be rolled back
2. Pull the new image and restart
   ```bash
   $ sudo podman pull ghost:6-alpine
   $ sudo systemctl restart podman-ghost
   ```
3. Watch the migration finish
   ```bash
   $ journalctl -u podman-ghost -f
   ```

**WARNING** don't jump across a major version (e.g. `5` → `6`) without reading the
[Ghost changelog](https://ghost.org/changelog/) first. Pin to an exact version like `ghost:6.x.y` if
you'd rather upgrade deliberately.

## Troubleshooting

**Ghost restarts with `ECONNREFUSED` to the database**
* MySQL takes several seconds to initialize on its first start; Ghost retries and normally recovers
* Check the database container is on the same network
  ```bash
  $ sudo podman network inspect ghost
  ```

**Admin login loops back to the sign-in page**
* `url` doesn't match the address in the browser, or it uses `http://` while the site is served over
  HTTPS

**Member sign-up emails never arrive**
* Transactional mail is misconfigured; check `journalctl -u podman-ghost | rg -i mail` for SMTP errors

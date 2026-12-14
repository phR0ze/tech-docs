# Gitea <img style="margin: 6px 13px 0px 0px" align="left" src="../../../../data/images/logo_36x36.png" />

[Gitea](https://about.gitea.com/) is a lightweight self-hosted Git forge written in Go. This page covers
running it on NixOS. See [Self-Hosted Git](../README.md) for how it compares to the alternatives.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [SQLite or Postgres](#sqlite-or-postgres)
- [Install Gitea](#install-gitea)
  - [Install via NixOS](#install-via-nixos)
  - [Create the admin user](#create-the-admin-user)
- [Configure Gitea](#configure-gitea)
  - [SSH access](#ssh-access)
  - [Mirroring](#mirroring)
  - [Other useful settings](#other-useful-settings)
- [Gitea Actions](#gitea-actions)
  - [Add a runner](#add-a-runner)
  - [Run a workflow](#run-a-workflow)
- [Backup and restore](#backup-and-restore)
  - [Back up](#back-up)
  - [Restore](#restore)
- [Upgrade Gitea](#upgrade-gitea)
  - [Version 28 changes](#version-28-changes)
  - [Migrating to Forgejo](#migrating-to-forgejo)

## Overview
Tested with ***Gitea 28.4.0*** from the `nixos-26.11` channel in a NixOS VM, including SSH pushes, an Actions
job and a full backup and restore. In that test Gitea used about 90 MB of RAM with a single small repo.

- Web UI and API listen on port 3000, with a reverse proxy in front for TLS
- Git over SSH goes through the host's own `sshd` on port 22
- With SQLite all state, including repos, database and generated secrets, lives in `/var/lib/gitea`

**References**
- [Gitea docs](https://docs.gitea.com/)
- [Gitea configuration cheat sheet](https://docs.gitea.com/administration/config-cheat-sheet)
- [Gitea - NixOS wiki](https://wiki.nixos.org/wiki/Gitea)
- [NixOS services.gitea options](https://search.nixos.org/options?query=services.gitea)

### SQLite or Postgres
Postgres isn't required. SQLite is built in and is the default on NixOS.

- ***SQLite***: use it for yourself or a few people. There's no database service to run and the database is
  the single file `/var/lib/gitea/data/gitea.db`.
- ***Postgres***: use it for many users, busy CI or heavy automation, since SQLite handles concurrent writes
  poorly. Set `services.gitea.database.type = "postgres";` and NixOS creates the local database and user.

**WARNING** decide before you install. Gitea's docs warn that converting from one database type to another
[is not a well-tested process](https://docs.gitea.com/installation/database-prep).

## Install Gitea

### Install via NixOS
This uses SQLite, with Caddy terminating TLS in front. Replace `git.example.com` with your own domain, which
must resolve to this host.

```nix
{ config, pkgs, ... }:
{
  services.gitea = {
    enable = true;
    lfs.enable = true;
    settings = {
      server = {
        ROOT_URL = "https://git.example.com/";
        HTTP_ADDR = "127.0.0.1";  # Defaults to 0.0.0.0
      };
      session.COOKIE_SECURE = true;
    };
  };

  # Puts the gitea CLI on the PATH for admin commands
  environment.systemPackages = [ config.services.gitea.package ];

  services.openssh.enable = true;
  services.caddy = {
    enable = true;
    virtualHosts."git.example.com".extraConfig = ''
      reverse_proxy 127.0.0.1:3000
    '';
  };
  networking.firewall.allowedTCPPorts = [ 80 443 ];
}
```

If the server isn't reachable from the internet, Caddy can't get a public certificate with its default
challenges. Either use a DNS challenge or add `tls internal` to `extraConfig` and trust Caddy's root
certificate on your clients.

### Create the admin user
Self-registration is off by default, so create the first user from the CLI. This prints a random password.

```bash
$ sudo -u gitea GITEA_WORK_DIR=/var/lib/gitea gitea admin user create \
    --admin --username someuser --email user@example.com --random-password
```

Log in at `https://git.example.com` and change the password. Create other users under
`Site Administration`.

## Configure Gitea

### SSH access
Clone URLs use the `gitea` system user rather than the usual `git` e.g.
`gitea@git.example.com:someuser/project.git`.

1. Generate a key on your client
   ```bash
   $ ssh-keygen -t rsa -b 4096 -f ~/.ssh/gitea
   ```
2. Add the contents of `~/.ssh/gitea.pub` in Gitea under `Settings >SSH / GPG Keys`
3. Tell SSH to use it in `~/.ssh/config`
   ```
   Host git.example.com
     User gitea
     IdentityFile ~/.ssh/gitea
     IdentitiesOnly yes
   ```
4. Check that it works, Gitea should greet you by username
   ```bash
   $ ssh -T gitea@git.example.com
   ```

**Post-quantum keys**
- Gitea 28.4 rejects OpenSSH's post-quantum hybrid `ssh-mldsa44-ed25519` keys with `Invalid key content`,
  even with `SSH_KEYGEN_PATH` set. RSA 4096 and ECDSA P-384 both work.
- The connection itself is still protected. The host's `sshd` negotiated the hybrid `mlkem768x25519-sha256`
  key exchange by default, so recorded traffic stays safe even though the login key is classical.

### Mirroring
**Pull mirror**: keep a synced copy of a repo hosted elsewhere
1. Select `New Migration` from the create menu in the top right
2. Choose the service, enter the URL and any credentials
3. Check `This repository will be a mirror` then select `Migrate repository`

You can only choose this at creation, an existing repo can't be turned into a pull mirror.

**Push mirror**: publish a Gitea repo elsewhere, such as GitHub
1. Create an empty repo and an access token on the remote
2. In Gitea open the repo's `Settings >Repository >Mirror Settings`
3. Enter the remote URL with the token as the password then select `Add Push Mirror`

**WARNING** push mirrors force push, overwriting anything that only exists on the remote.

**References**
- [Repository mirroring](https://docs.gitea.com/usage/repo-mirror)

### Other useful settings
All of these go under `services.gitea.settings` and map directly to sections in Gitea's `app.ini`.

| Setting                        | Effect                                                    |
|--------------------------------|-----------------------------------------------------------|
| `service.REQUIRE_SIGNIN_VIEW`  | `true` hides everything from visitors without an account  |
| `service.DISABLE_REGISTRATION` | `false` lets anyone who can reach the server sign up      |
| `actions.RUN_RETENTION_DAYS`   | Days to keep finished Actions runs, 400 by default        |
| `audit.RECORD_OUTPUT`          | `"database"` turns on the audit log, which is off         |

**WARNING** `settings` ends up world-readable in the Nix store. Use the module's file options for secrets,
such as `services.gitea.mailerPasswordFile`.

## Gitea Actions
Actions is Gitea's built-in CI and uses workflow files similar to GitHub's. Gitea only schedules the jobs, a
separate runner executes them.

**WARNING** a runner executes whatever code a workflow contains. Ideally run it on a different machine than
Gitea, and don't let untrusted users trigger jobs.

### Add a runner
1. Generate a registration token on the Gitea host, or copy one from `/-/admin/actions/runners`
   ```bash
   $ sudo -u gitea GITEA_WORK_DIR=/var/lib/gitea gitea actions generate-runner-token
   ```
2. Save just the token to a file outside the Nix store on the runner host e.g. with
   [sops-nix](../../../../system/nixos/secrets/sops_nix/README.md)
3. Configure the runner
   ```nix
   {
     virtualisation.podman.enable = true;
     services.gitea-actions-runner.instances.default = {
       enable = true;
       name = "runner1";
       url = "https://git.example.com/";
       tokenFile = "/run/secrets/gitea-runner-token";
       labels = [ "ubuntu-latest:docker://node:current" ];
     };
   }
   ```
4. Check that it registered
   ```bash
   $ systemctl status gitea-runner-default
   ```

`labels` maps a workflow's `runs-on` value to where the job runs. The example runs `ubuntu-latest` jobs in a
Node container, which is far smaller than GitHub's image, so some GitHub workflows will be missing tools. A
label like `native:host` runs jobs directly on the runner without a container.

### Run a workflow
Commit this as `.gitea/workflows/ci.yaml`, push, then check the repo's `Actions` tab.

```yaml
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello from Gitea Actions"
```

**References**
- [Gitea Actions quick start](https://docs.gitea.com/usage/actions/quickstart)
- [Differences from GitHub Actions](https://docs.gitea.com/usage/actions/comparison)

## Backup and restore
Gitea's docs say the service
[must be shut down](https://docs.gitea.com/administration/backup-and-restore) for a consistent backup, or the
database and repos can disagree. The module's `services.gitea.dump` option doesn't do that. It also never
deletes old dumps, and Gitea has no command to restore one.

With SQLite it's simpler to stop Gitea and archive the whole state directory.

### Back up
Runs nightly at 04:00 with a brief outage, restarts Gitea even if the backup fails and keeps 4 weeks.

```nix
{ pkgs, ... }:
{
  systemd.services.gitea-backup = {
    description = "Back up Gitea while it's stopped";
    startAt = "04:00";
    path = [ pkgs.gnutar pkgs.zstd ];
    serviceConfig.Type = "oneshot";
    script = ''
      umask 077
      mkdir -p /srv/backup/gitea
      trap 'systemctl start gitea' EXIT
      systemctl stop gitea
      tar --zstd -cpf "/srv/backup/gitea/gitea-$(date +%F).tar.zst" -C /var/lib gitea
      find /srv/backup/gitea -name 'gitea-*.tar.zst' -mtime +28 -delete
    '';
  };
}
```

Run one on demand with:
```bash
$ sudo systemctl start gitea-backup
```

**WARNING**
- Archives contain your private repos and Gitea's secret keys. Copy them to another machine, encrypted.
- With Postgres this misses the database. Add a `pg_dump` while Gitea is stopped.

### Restore
1. Deploy the same NixOS configuration, using the same Gitea version or newer
2. Replace the state directory with the archive
   ```bash
   $ sudo systemctl stop gitea
   $ sudo mv /var/lib/gitea /var/lib/gitea.old
   $ sudo tar --zstd -xpf gitea-2026-01-01.tar.zst -C /var/lib
   $ sudo chown -R gitea:gitea /var/lib/gitea
   $ sudo systemctl start gitea
   ```
3. Log in and clone a repo to verify, then delete `/var/lib/gitea.old`

If `tar` can't find `zstd`, run the command inside `nix-shell -p gnutar zstd`.

## Upgrade Gitea
Gitea upgrades along with your nixpkgs channel or flake input and migrates its database on the next start.

1. Read the [release notes](https://blog.gitea.com/) for breaking changes
2. Run a [backup](#back-up)
3. Rebuild the system
4. Check that it started
   ```bash
   $ systemctl status gitea
   ```

**WARNING** rolling back NixOS doesn't roll back the database. If a new version has already migrated it,
restore the backup along with the old generation.

### Version 28 changes
Gitea dropped the leading `1.` from its versions, so 28.0 directly follows 1.27. When coming from 1.x:

- `settings.server.DOMAIN` was removed and `settings.server.ROOT_URL` is now required
- Self-registration is disabled unless you turn it on
- Finished Actions runs are deleted after 400 days, set `settings.actions.RUN_RETENTION_DAYS = 0` to keep them
- Mirrors and migrations go through a new proxy with stricter rules, so review any custom allow or block lists

**References**
- [Gitea 28.0.0 release notes](https://blog.gitea.com/release-of-28.0.0/)

### Migrating to Forgejo
**WARNING** there is no supported in-place path from current Gitea versions. Forgejo only upgrades from Gitea
1.22 or older, going through Forgejo 10.0 first. From anything newer, set up a new Forgejo instance and import
the repos one by one.

**References**
- [Forgejo upgrade guide](https://forgejo.org/docs/latest/admin/upgrade/)
- [Gitea 1.22 is the last version to allow a transparent upgrade](https://forgejo.org/2024-12-gitea-compatibility)

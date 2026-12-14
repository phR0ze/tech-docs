# Self-Hosted Git <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

The popular open source options for hosting your own Git server, limited to those packaged in
[nixpkgs](https://github.com/NixOS/nixpkgs) with a NixOS module.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Recommendation](#recommendation)
  - [Comparison](#comparison)
- [Why not just Git over SSH](#why-not-just-git-over-ssh)
  - [Git over SSH on NixOS](#git-over-ssh-on-nixos)
- [Full forges](#full-forges)
  - [Forgejo](#forgejo)
    - [Install Forgejo](#install-forgejo)
    - [Create the admin user](#create-the-admin-user)
    - [Add a CI runner](#add-a-ci-runner)
  - [Gitea](#gitea)
  - [GitLab CE](#gitlab-ce)
    - [Install GitLab](#install-gitlab)
- [Code review](#code-review)
  - [Gerrit](#gerrit)
- [Lightweight options](#lightweight-options)
  - [Gitolite](#gitolite)
  - [cgit](#cgit)
- [Packaged but not recommended](#packaged-but-not-recommended)
- [Not packaged](#not-packaged)

### Linked pages
- [Gitea](gitea/README.md)

## Overview
Versions are from the `nixos-26.11` channel as of 2026-12-14. Every Nix example on this page
evaluates against that channel, but test them in a VM before relying on them. Replace the
`git.example.com` and `/run/secrets` values with your own.

### Recommendation
- **Most homelabs and small teams**: ***Forgejo***. It does nearly everything GitLab does that a small
  team needs, on a fraction of the hardware, and a nonprofit stewards it.
- **Only you, syncing and backing up**: plain Git over SSH, plus ***cgit*** if you want to browse.
- **Several users but no need for a web UI**: ***Gitolite***.
- **Compliance or heavy CI/CD**: ***GitLab CE***, if you can spare the memory.

### Comparison

| Project   | Package       | Version | Module              | License    | Pull requests | CI              | Memory           |
|-----------|---------------|---------|---------------------|------------|---------------|-----------------|------------------|
| Forgejo   | `forgejo-lts` | 15.0.13 | `services.forgejo`  | GPL-3.0+   | Yes           | Forgejo Actions | About 1 GB       |
| Gitea     | `gitea`       | 28.4.0  | `services.gitea`    | MIT        | Yes           | Gitea Actions   | About 1 GB       |
| GitLab CE | `gitlab`      | 19.5.10 | `services.gitlab`   | MIT        | Yes           | GitLab CI/CD    | 16 GB            |
| Gerrit    | `gerrit`      | 3.15.0  | `services.gerrit`   | Apache-2.0 | Per commit    | External        | 1 GB heap and up |
| Gitolite  | `gitolite`    | 3.6.15  | `services.gitolite` | GPL-2.0    | No            | No              | Negligible       |
| cgit      | `cgit`        | 1.3.1   | `services.cgit`     | GPL-2.0    | No            | No              | Negligible       |

- Gitea's docs call 2 CPU cores and 1 GB of RAM typically sufficient for small teams. Forgejo shares its
  codebase history, so expect similar.
- GitLab's 16 GB is the documented single node baseline, see [GitLab CE](#gitlab-ce) for running on less.
- Gerrit's 1 GB is only the NixOS module's default JVM heap (`jvmHeapLimit`), larger repos need more.

## Why not just Git over SSH
Any machine with `git` and `sshd` is already a Git server, including push, pull, branches and hooks. A
***forge*** adds the collaboration layer around it:

- **Access control**: per user, repo and branch permissions without managing Unix accounts
- **Protected branches**: block force pushes, require reviews or passing checks
- **Pull requests**: inline review and discussion
- **Web UI**: browse, search and diff without cloning
- **Project tracking**: issues, wiki and releases
- **Automation**: CI/CD, webhooks, API and package registries
- **Mirroring**: scheduled sync to or from other Git hosts

The cost is a service and database to patch, monitor and back up. Issues, pull requests and settings live
in that database, so `git clone --mirror` is no longer a complete backup.

### Git over SSH on NixOS
The baseline to compare everything else against. `git-shell` limits the account to Git operations.

```nix
{ pkgs, ... }:
{
  services.openssh.enable = true;
  users.groups.git = { };
  users.users.git = {
    isSystemUser = true;
    group = "git";
    home = "/srv/git";
    createHome = true;
    shell = "${pkgs.git}/bin/git-shell";
    openssh.authorizedKeys.keys = [ "<your-ssh-public-key>" ];
  };
}
```

Create a repo on the server then clone it. Every key listed has full access to every repo.
```bash
$ sudo -u git git init --bare /srv/git/project.git
$ git clone git@git.example.com:project.git
```

## Full forges

### Forgejo
[Forgejo](https://forgejo.org/) is a Go based forge that started as a fork of Gitea in 2022, after Gitea's
domains and trademark moved to a for-profit company. It became a hard fork in early 2024. It sits under the
nonprofit Codeberg e.V. and powers [Codeberg](https://codeberg.org).

**Pros**
- Pull requests, issues, wiki, packages, LFS, mirroring and Actions in one light service
- Entirely free software with no paid edition
- LTS releases, which the NixOS module uses by default

**Cons**
- Actions workflows resemble GitHub's but aren't fully compatible, so expect to adjust some
- Smaller contributor and integration ecosystem than GitLab

**Choosing a package**
- `forgejo-lts`: 15.x, supported until 2027-07-15. Use this unless you need a newer feature.
- `forgejo`: 17.x, supported until 2027-01-28. Stable releases only get about three months of support, so
  you must keep upgrading.

**References**
- [Forgejo docs](https://forgejo.org/docs/latest/)
- [Forgejo releases and support dates](https://forgejo.org/releases/)
- [Forgejo - NixOS wiki](https://wiki.nixos.org/wiki/Forgejo)

#### Install Forgejo
Listens only on localhost with Caddy terminating TLS in front. Git SSH traffic uses the host's `sshd` on
port 22, so any hardening you apply there covers Git too.

```nix
{ config, pkgs, ... }:
{
  services.forgejo = {
    enable = true;
    package = pkgs.forgejo-lts;
    database.type = "postgres";  # Defaults to sqlite3, which is fine for a single user
    lfs.enable = true;
    dump.enable = true;          # Daily backup to /var/lib/forgejo/dump, kept for 4 weeks
    settings = {
      server = {
        DOMAIN = "git.example.com";
        ROOT_URL = "https://git.example.com/";
        HTTP_ADDR = "127.0.0.1";  # Defaults to 0.0.0.0
        HTTP_PORT = 3000;
      };
      service.DISABLE_REGISTRATION = true;
    };
  };

  # Puts the forgejo CLI on the PATH for admin commands
  environment.systemPackages = [ config.services.forgejo.package ];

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

**WARNING** dumps land on the same disk as the data by default. Copy them to another machine, or they
won't survive a disk failure.

#### Create the admin user
With registration disabled the first user has to be created from the CLI. This prints a random password.

```bash
$ sudo -u forgejo GITEA_WORK_DIR=/var/lib/forgejo forgejo admin user create \
    --admin --username someuser --email user@example.com --random-password
```

#### Add a CI runner
Forgejo schedules Actions jobs but a separate runner executes them. As of 26.11 use the new
`services.forgejo-runner` module, since `services.gitea-actions-runner` no longer works with Forgejo's
runner.

1. Create a runner in Forgejo at `/admin/actions/runners`, which shows its UUID and token
2. Save the token in a file outside the Nix store e.g. with [sops-nix](../../../system/nixos/secrets/sops_nix/README.md)
3. Configure the runner with its UUID, ideally on a different machine than Forgejo
   ```nix
   {
     virtualisation.podman.enable = true;
     services.forgejo-runner.instances.default = {
       enable = true;
       settings = {
         runner.labels = [ "debian-latest:docker://node:current" ];
         server.connections.default = {
           url = "https://git.example.com/";
           uuid = "<runner-uuid>";
         };
       };
       secrets.server.connections.default.token_url = "/run/secrets/forgejo-runner-token";
     };
   }
   ```

**WARNING** a runner executes whatever code a workflow contains. Don't let untrusted users trigger jobs on
a machine you care about.

### Gitea
[Gitea](https://about.gitea.com/) is the project Forgejo forked from and still the more widely known of the
two. It's developed on GitHub under the MIT license and backed by a company that also sells an enterprise
edition.

**Pros**
- Nearly the same features and footprint as Forgejo
- Larger install base, so more third-party guides and integrations
- Commercial support is available

**Cons**
- Open core, so some features only ship in the paid edition
- No LTS release

**WARNING** choose between Gitea and Forgejo up front, since there's no supported in-place move from current
Gitea versions to Forgejo.

See [Gitea](gitea/README.md) for installing, SSH, CI runners, backups and upgrades on NixOS.

### GitLab CE
[GitLab](https://about.gitlab.com/) is the most complete option and the heaviest. The `gitlab` package is
the MIT licensed Community Edition. `gitlab-ee` is also packaged but is unfree.

**Pros**
- Most mature built-in CI/CD of the group
- Container registry, pages, environments and fine-grained roles
- Widely used at work, so skills and pipelines carry over

**Cons**
- Documented baseline is 8 vCPU and 16 GB of RAM for a single node
- Runs many services: Rails, Sidekiq, Gitaly, Workhorse, PostgreSQL and Redis
- Monthly releases with required upgrade stops, so you can't fall far behind
- Advanced security, compliance and approval features are paid only

GitLab documents a [memory constrained setup](https://docs.gitlab.com/omnibus/settings/memory_constrained_envs/)
for up to 5 developers on as little as 2 GB of RAM plus swap. It's written for the Omnibus package, so the
settings have to be translated to the NixOS module.

**References**
- [GitLab installation requirements](https://docs.gitlab.com/install/requirements/)
- [GitLab - NixOS wiki](https://wiki.nixos.org/wiki/Gitlab)
- [GitLab notes](../gitlab/README.md)

#### Install GitLab
PostgreSQL and Redis are enabled automatically. GitLab 19 needs PostgreSQL 17 or newer, so check your
version before upgrading an older system. GitLab only listens on a Unix socket, so a reverse proxy is
required.

```nix
{
  services.gitlab = {
    enable = true;
    host = "git.example.com";
    port = 443;
    https = true;
    initialRootPasswordFile = "/run/secrets/gitlab/root_password";
    secrets = {
      secretFile = "/run/secrets/gitlab/secret";
      dbFile = "/run/secrets/gitlab/db";
      otpFile = "/run/secrets/gitlab/otp";
      jwsFile = "/run/secrets/gitlab/jws";
      activeRecordPrimaryKeyFile = "/run/secrets/gitlab/ar_primary";
      activeRecordDeterministicKeyFile = "/run/secrets/gitlab/ar_deterministic";
      activeRecordSaltFile = "/run/secrets/gitlab/ar_salt";
    };
  };

  services.openssh.enable = true;
  services.caddy = {
    enable = true;
    virtualHosts."git.example.com".extraConfig = ''
      reverse_proxy unix//run/gitlab/gitlab-workhorse.socket
    '';
  };
  networking.firewall.allowedTCPPorts = [ 80 443 ];
}
```

Generate the secrets once, readable only by the `gitlab` user. `jwsFile` must be an RSA private key and the
others are random strings of at least 32 characters.
```bash
$ tr -dc A-Za-z0-9 < /dev/urandom | head -c 128 > secret
$ openssl genrsa 4096 > jws
```

**WARNING** back up these secrets with your data. GitLab encrypts parts of its database with them, so a
restore without them loses that data.

## Code review

### Gerrit
[Gerrit](https://www.gerritcodereview.com/) is a review server rather than a full forge, used by Android and
Go. Each commit is reviewed on its own and amended until approved, instead of grouping commits in a pull
request.

**Pros**
- Strict review with per-label voting and very fine-grained permissions
- Handles very large repos, with replication available as a plugin

**Cons**
- No issues, wiki or built-in CI, you integrate those separately
- The push to `refs/for/<branch>` workflow takes getting used to

```nix
{
  services.gerrit = {
    enable = true;
    serverId = "<uuid>";  # Generate with uuidgen and never change it
    listenAddress = "127.0.0.1:8080";
    settings.gerrit.canonicalWebUrl = "https://review.example.com/";
  };
}
```

**WARNING** configure `settings.auth` before exposing Gerrit, and put a TLS reverse proxy in front as with
[Forgejo](#install-forgejo).

## Lightweight options

### Gitolite
[Gitolite](https://gitolite.com/gitolite/) adds per user, repo and branch permissions to Git over SSH. There
is no web UI or database. You configure it by pushing to a special `gitolite-admin` repo.

```nix
{
  services.openssh.enable = true;
  services.gitolite = {
    enable = true;
    user = "git";
    group = "git";
    adminPubkey = "<your-ssh-public-key>";  # Only used on first start
  };
}
```

Clone the admin repo, add public keys as `keydir/<username>.pub`, edit the rules, then commit and push.
```bash
$ git clone git@git.example.com:gitolite-admin
$ cat gitolite-admin/conf/gitolite.conf
repo project
    RW+     =   someuser
    R       =   otheruser
```

### cgit
[cgit](https://git.zx2c4.com/cgit/about/) is a fast read-only web viewer written in C, used by kernel.org. It
doesn't host anything itself, so pair it with Git over SSH or Gitolite. The module sets up nginx for you.

```nix
{
  services.cgit."git.example.com" = {
    enable = true;
    scanPath = "/srv/git";
    gitHttpBackend.checkExportOkFiles = true;
    settings = {
      root-title = "My repositories";
      strict-export = "git-daemon-export-ok";
    };
  };
}
```

With these settings only repos you opt in are visible. The `cgit` user also needs read access to them.
```bash
$ sudo -u git touch /srv/git/project.git/git-daemon-export-ok
```

**WARNING** with `checkExportOkFiles = false` anyone who can reach the server can clone every repo under
`scanPath`, even ones hidden in cgit's own settings. cgit has no login of its own.

## Packaged but not recommended
- ***Soft Serve*** (`soft-serve`): a Git server with a terminal UI over SSH. Charm sunset it in October 2026
  and [no further security updates](https://github.com/charmbracelet/soft-serve) will be applied. It's still in
  nixpkgs with no warning, so don't start using it.
- ***Radicle*** (`radicle-node`): peer-to-peer forge with no central server. nixpkgs marks it insecure because
  [traffic between nodes is neither encrypted nor authenticated](https://radicle.dev/2026/09/23/disclosure-of-vulnerability-in-network-protocol),
  so private repos can leak. Wait for the fixed protocol release.

## Not packaged
These are popular but have no nixpkgs package, so you'd run them as containers or package them yourself:
- ***OneDev***: forge with strong built-in CI and code search
- ***Gogs***: the project Gitea forked from
- ***GitBucket***: GitHub-like forge on the JVM
- ***Harness Open Source***: formerly Gitness, successor to Drone CI
- ***SourceHut***: email-driven forge, removed from nixpkgs in 2025 as broken and unmaintained

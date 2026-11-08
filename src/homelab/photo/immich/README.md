# Immich <img style="margin: 6px 13px 0px 0px" align="left" src="../../../data/images/logo_36x36.png" />

Immich is a self-hosted, open-source photo and video management solution. They aim to make backing 
up, organizing and managing photos on your own server easy and private.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [Module options](#module-options)
  - [Caddy and Pangolin](#caddy-and-pangolin)
  - [CUDA machine learning and NVENC](#cuda-machine-learning-and-nvenc)
  - [Nightly backup](#nightly-backup)
- [Getting Started](#getting-started)
  - [Deploy Immich](#deploy-immich)
  - [Expose through Pangolin](#expose-through-pangolin)
  - [First run experience](#first-run-experience)
  - [Create a family user](#create-a-family-user)
  - [Configure Immich](#configure-immich)
- [Features](#features-1)
  - [Partner Sharing](#partner-sharing)
    - [Configure Partner Sharing](#configure-partner-sharing)
  - [Cluster Groups](#cluster-groups)
    - [Configure Cluster Groups](#configure-cluster-groups)
  - [External Libraries](#external-libraries)
    - [Configure new External Library](#configure-new-external-library)
    - [Deduplicate External Library](#deduplicate-external-library)
  - [Folder View](#folder-view)
- [Storage Template](#storage-template)
  - [Configure Storage Template](#configure-storage-template)
- [Correct Meta Data](#correct-meta-data)
  - [Missing Exif Date](#missing-exif-date)
- [Mobile App](#mobile-app)
  - [Server URL](#server-url)
  - [Mobile backup](#mobile-backup)
  - [General Experience](#general-experience)
- [Maintenance](#maintenance)
  - [Backup](#backup)
    - [Nightly backup in nixos-config](#nightly-backup-in-nixos-config)
    - [Restore](#restore)
    - [Disable Automatic Daily Backup](#disable-automatic-daily-backup)
  - [Wipe Immich](#wipe-immich)
  - [Upgrade](#upgrade)
    - [Upgrade Immich](#upgrade-immich)
    - [Roll back an upgrade](#roll-back-an-upgrade)

## Overview

**References**
* [Immich Options](https://github.com/NixOS/nixpkgs/blob/nixos-unstable/nixos/modules/services/web-apps/immich.nix)
* [Immich on NixOS discussion](https://github.com/immich-app/immich/discussions/12920)

I deploy Immich through my own wrapper module in `nixos-config` at
`modules/services/native/immich/default.nix` rather than using `services.immich` directly. The
wrapper adds the pieces I'd otherwise repeat on every host: Caddy fronting, Pangolin-friendly
subdomains, an optional CUDA build and a nightly backup.

Upstream's `services.immich` still provisions everything else: a local `PostgreSQL` with the
`pgvector` and `VectorChord` extensions and a dedicated `Redis`, both reached over Unix sockets so
there is no database password to manage.

What the wrapper does beyond upstream:
* ***Tracks unstable*** - replaces the stable `services.immich` module with the one from 
  `nixpkgs-unstable` and pins the `immich` package to unstable as well (overlay in 
  `modules/nixpkgs.nix`), so the module and package always move together
* ***Leaves settings in the UI*** - `services.immich.settings` stays `null`. Setting it makes Immich 
  read its whole config from a file and locks the admin UI, so all system settings are done by hand 
  (see [Configure Immich](#configure-immich))
* ***Wires in the host*** - `domains` and `backupDir` are forwarded from the host's 
  `host.network.domains` and `host.backupDir`, so the per-host config only lists what's different

### Module options
| Option        | Default        | Purpose                                                                 |
| ------------- | -------------- | ----------------------------------------------------------------------- |
| `enable`      | `false`        | Enable Immich                                                           |
| `port`        | `2283`         | Port the web/API server listens on                                      |
| `caddy`       | `true`         | Front with Caddy; `false` listens on all interfaces and opens `port`    |
| `subdomains`  | `[ "immich" ]` | One Caddy hostname per entry, all routed to the same backend            |
| `whichDomains`| primary zone   | `"all"` serves the subdomains on every zone in `domains`                |
| `cuda`        | `false`        | CUDA machine learning and NVIDIA device access for NVENC                |
| `backupDir`   | `null`         | Parent dir for the nightly copy, stored at `<backupDir>/immich`         |
| `backupTime`  | `03:00`        | systemd `OnCalendar` expression for the nightly copy                    |

### Caddy and Pangolin
With `caddy = true` (the default) Immich binds to `127.0.0.1:<port>` only and is reached through 
[Caddy](../../../networking/reverse_proxy/caddy/README.md)'s TLS at `<subdomain>.<your-domain>` for 
each `subdomains` entry. `IMMICH_TRUSTED_PROXIES` is set to `127.0.0.1` so only Caddy over loopback 
may set `X-Forwarded-For`. The host is pinned to `127.0.0.1` rather than Immich's default 
`localhost`, which can resolve to `::1` only while Caddy proxies to `127.0.0.1`. With
`caddy = false` Immich listens on all interfaces and opens `port` on the LAN instead, plain HTTP.

For remote access the two subdomains map to two [Pangolin](../../../networking/reverse_tunnel/pangolin/README.md) 
resources, set up the same way as Vaultwarden:
* `immich` - ***public*** resource for browsers, sitting behind Pangolin's SSO
* `immich-vpn` - ***private*** resource reached over the Pangolin client

The split exists because the mobile app can't get through Pangolin's SSO, so the app uses the
`immich-vpn` name (see [Server URL](#server-url)) and browsers use the public name. If the Pangolin
server lives under a different zone than the host's primary one, `whichDomains = "all"` plus that
zone in `host.network.domains` makes Caddy serve the subdomain there too.

### CUDA machine learning and NVENC
`cuda = true` does two things:
1. Runs the machine learning service (smart search, faces, OCR) on onnxruntime's CUDA execution 
   provider. Only onnxruntime is rebuilt with `cudaSupport` and swapped into the ML service's Python 
   set, rather than importing nixpkgs with a global `cudaSupport` which would rebuild far more
2. Gives both services the NVIDIA device nodes (`/dev/nvidia0`, `/dev/nvidiactl`, 
   `/dev/nvidia-modeset`, `/dev/nvidia-uvm`, `/dev/nvidia-uvm-tools`) via 
   `services.immich.accelerationDevices` and adds `immich` to the `video` and `render` groups. 
   Upstream's default of `[ ]` sets `PrivateDevices` which hides the GPU entirely

**WARNING**
* Requires a ***Turing or newer*** card (e.g. GTX 1660) on the current, non-legacy driver. cuDNN 
  9.11+ dropped Maxwell, Pascal and Volta, so a GTX 1050 won't work. The module asserts 
  `devices.gpu.nvidia.enable` and no legacy driver
* onnxruntime with CUDA isn't in the public binary cache, so the first build compiles it locally and 
  takes a long time

### Nightly backup
Setting `host.backupDir` (forwarded as `services.native.immich.backupDir`) adds a `backup-immich` 
oneshot service and timer that copies `mediaLocation` to `<backupDir>/immich` at `backupTime` 
(default `03:00`, after Immich's own 02:00 database dump so each copy carries that night's dump).

* ***Copied*** - the originals (`library`, `upload`), `profile` and the database dumps in `backups`
* ***Skipped*** - `thumbs` and `encoded-video` are regenerable, so only their `.immich` marker files 
  are copied, which Immich checks for on start
* ***No downtime*** - the services aren't stopped; originals are write-once and the database is 
  covered by Immich's own dump
* ***Alerts*** - `services.native.alerts` is enabled and watches the `immich` backup
* `rsync -rlt --delete` runs as root and skips ownership and modes, since a CIFS backup share forces 
  its own anyway
* The timer has no boot trigger for the service itself, so it never runs against an unmounted share

**WARNING** each run overwrites the last, so it's a single copy with no history. Pair it with 
something that keeps history off-box.

## Getting Started

### Deploy Immich
1. Enable the [nixos-config module](#overview) in the host's `configuration.nix`
   ```nix
   services.native.immich = {
     enable = true;
     port = 2283;
     subdomains = [ "immich" "immich-vpn" ];
     cuda = true;
   };
   ```
2. Rebuild the host
   ```bash
   $ ./clu update system
   ```
3. With `cuda = true`, verify CUDA is in use while a machine learning job is running
   ```bash
   $ journalctl -u immich-machine-learning | rg -i CUDAExecutionProvider
   $ nvidia-smi    # should list the immich python process
   ```

### Expose through Pangolin
1. Create a public resource `immich` following
   [Expose a Caddy-fronted service](../../../networking/reverse_tunnel/pangolin/README.md#expose-a-caddy-fronted-service)
2. Create a private resource `immich-vpn` in `Host` mode targeting `host.containers.internal` port
   `443`, as in the [Vaultwarden Example](../../../networking/reverse_tunnel/pangolin/vault_example/README.md#host-mode-resource-solution)

### First run experience
1. Open your browser to `https://immich.<your-domain>`
2. Click `Getting Started` and setup your new account
3. Login with the new account
4. Walk through the setup wizard
   * Note: the `Storage Template` can be used to auto-organizing files based on filename patterns but 
     will make changes to your files for you. Don't enable it
5. Navigate to `Administration >Settings >Server Settings` and set `External Domain` to 
   `https://immich.<your-domain>` so share links use the public name

### Create a family user
My main purpose in experimenting with Immich is to simply expose the family photo collection locally 
in my home network to the family.

1. Navigate to the user icon and select `Administration`
2. Then click `Users` in the menu on the top left
3. Then click `+ Create user` near the top right
4. Fill out the shared account ***without concerns for security***
   1. Email e.g. `family@local`
   2. Set the `Password` something simple e.g. `family`
   3. Disable the `Require user to change password on first login`
   4. Set the `Name` to e.g. `Family`
   5. Click `Create`

**WARNING** only do this when Immich is LAN-only. Once it's exposed through Pangolin give the shared 
account a real password.

### Configure Immich
Immich can consume a ton of space with its default settings approximately 12.5% extra for thumbnails 
and encoded video.

Launch the `Administration` options
1. Navigate to `Settings >Image Settings`
   1. Change `Thumbnail Settings >Resolution` to `200p`
   2. Change `Preview Settings >Format` to `WebP`
   3. Change `Preview Settings >Resolution` to `720p`
2. Navigate to `Settings >Job Settings`
   1. Change `Generate Thumbnails concurrancy` to `20`
3. Navigate to `Settings >Video Transcoding Settings`
   1. Change `Accepted video codecs` to check all
   2. Change `Encoding Options >Video Codec` to `hevc`
      * Turing NVENC can't encode `av1`, that needs an Ada (RTX 40) or newer card
   3. Change `Encoding Options >Audio Codec` to `mp3`
   4. Change `Transcode policy` to `Don't transcode any videos, may break playback on some clients`
   5. Change `Hardware Acceleration >Acceleration API` to `NVENC` (with `cuda = true`) or 
      `Quick Sync` on an Intel iGPU
   6. Change `Hardware Acceleration >Hardware decoding` to `on`

## Features

### Partner Sharing
This shares all your photos and videos with your partner and new ones adde later except for those in
the archive or locked.

#### Configure Partner Sharing
1. Share your photos and videos with partner
   1. Click your user profile and then `Account Settings`
   2. Scroll down to `Sharing` then `Partners` and click `Add partner`
   3. Then choose the account you'd like to partner with and click `Add`
5. Configure the viewing of partner share
   1. Login with the partner account
   2. Click your user profile and then `Account Settings`
   3. Scroll down to `Partner Sharing`
   4. Toggle the option to `Show in timeline`
   5. Finally do the same thing back the other direction so your both sharing

### Cluster Groups
Partner sharing shares assets but not faces: people belong to the asset owner, so a partner's 
`Explore >People` never shows them. Cluster groups (Immich `v3.2+`) fix the recognition side by 
clustering faces across trusted users, so each member's people are recognized in assets shared by 
the others. Shared people management (`v3.3+`) then lets one member share named people with another.

**References**
* [Immich v3.2.0 release - cluster groups](https://github.com/immich-app/immich/releases/tag/v3.2.0)
* [Immich v3.3.0 release - shared people](https://github.com/immich-app/immich/releases/tag/v3.3.0)
* [People sharing feedback discussion](https://github.com/immich-app/immich/discussions/32196)

* ***Cluster group*** - users on the same instance who trust each other; joined by invite and accept
* ***Shared clustering*** - faces are grouped across all members, which also tends to improve 
  accuracy since the pool of faces is bigger
* ***Shared people*** - a shared person shows up in both users' people list (web and mobile) and in 
  the asset viewer on owned and shared assets. Both can edit only the name and birth date
* ***Directional*** - sharing a person is one way; each user shares back for edits to sync both ways
* ***Names are per user*** - edits apply to the group by default, but the web `Edit person` modal 
  has an `Only me` option, and `Sharing settings` has a preference to make that the default
* ***Same group only*** - people can only be shared with users in your cluster group

**WARNING** joining a cluster group ***requires resetting facial recognition*** for every user in 
the group so it applies to existing assets. Names and birth dates on ML-detected faces are lost and 
results may vary slightly. Set up the group ***before*** naming people.

#### Configure Cluster Groups
There's no Explore specific toggle. `Explore >People` simply reflects the group's shared clustering 
once it's set up. Clustering only reaches assets the other members can see, so set up
[Partner Sharing](#configure-partner-sharing) between the members first. Try it on a test VM before 
the real server since the reset is destructive.

1. Create the group
   1. Click your user profile and then `Account Settings`
   2. Open `Sharing` then `Peopl cluster group` section
   3. Click `Add user` and select the other users you want to add to the group
   4. Finally click the group and toggle `Share everyone` and click `Save`
2. Join the group
   1. Login with each invited account
   2. Click your user profile and then `Account Settings`
   3. Open the same `Sharing` then `People cluster group`
   4. Click `View group` then `Accept` 
   5. Finally click the group and toggle `Share everyone` and click `Save`
3. Reset facial recognition for the group using the button in the `Cluster group` section. Any 
   member can do it, not only admins
4. Wait for the `Face Detection` and `Facial Recognition` jobs to finish under 
   `Administration >Job Queues`, then name people

### External Libraries
External libraries track assets stored in the filesystem outside of Immich. When an external library 
is scanned, Immich will load videos and photos from disk and create the corresponding assets. These 
assets will then be shown in the main timeline, and they will look and behave like any other asset, 
including viewing on the map, adding to albums, etc... Later if a file is modified outside of Immich, 
you need to scan the library for the changes to show up. If an external asset is deleted from disk, 
Immich will move it to the trash on rescan. To restore the asset, you need to restore the original 
file. After 30 days the file will be removed from the trash and any metadata within Immich will be 
lost.

**References**
* [Immich docs - external library](https://docs.immich.app/guides/external-library/)

Note: any changes to metadata for external libraries will only be available in Immich and will not be 
persisted in the asset file. If you move the asset to another location all custom metadata will be 
lost during the rescan and you will need to re-add it.

* By default all files in the import path will be added to the library.
* Exclusion glob patterns can be used to skip some files
* Thumbnails are generated from the files at `/var/lib/immich/thumbs`

#### Configure new External Library
1. First mount your photos as a read only share
2. Navigate to `Administration >External Libraries`
3. Click `Create Library`
4. Select the library owner user
5. Set import paths
   1. Select from the library menu `Edit Import Paths`
   2. Enter the path e.g. `/mnt/Pictures`
6. Set a library name
   1. Select from the library menu `Rename`
7. Click `Scan All Libraries`

#### Deduplicate External Library
Immich finds duplicates with machine learning, but it can't remove them from a read-only external 
library. Trashing a duplicate in Immich leaves the file on disk, so the next scan imports it again. 
Instead use Immich to find the duplicates, delete the extra copies on the share yourself, then rescan.

**References**
* [Immich docs - duplicates utility](https://docs.immich.app/features/duplicates-utility/)

* ***Stack instead*** - if you only want a tidy timeline, keep all copies with stacking on. It's 
  database only, so it's safe on a read-only mount and can be undone with `Unstack`
* ***No metadata merge*** - Immich merges albums, tags, ratings and descriptions into the kept copy 
  only when it does the trashing itself. Deleting on disk skips that, so move anything you've added 
  in Immich to the copy you keep first

1. Find the duplicates
   1. Navigate to `Utilities >Review duplicates`
   2. If it's empty for a newly imported library, run `Duplicate Detection` from 
      `Administration >Job Queues` once `Smart Search` has finished
2. For each duplicate group, decide which copy to keep. Immich preselects it by larger file size, 
   then more EXIF metadata
3. Note where the extra copies are
   1. Open each extra copy and open the info panel with `i`
   2. Note its file name and folder on the share
4. Move any albums, tags, faces or descriptions from the extra copies to the copy you keep
5. Delete the extra copies from the share, using a machine with write access to it, not through 
   Immich
6. Rescan the library
   1. Navigate to `Administration >External Libraries`
   2. Select from the library menu `Scan`
   3. Immich moves the deleted copies to the trash as missing files
7. Optionally, empty the trash from `Trash >Empty trash` rather than waiting 30 days

### Folder View
An optional folder view can be enabled to add folder browing as a top level view. This is useful for 
highly organized libraries.

1. Navigate to `Account Settings >Features >Folders`
2. Toggle `Enable` and `Sidebar`
3. Click `Save` at the bottom of the section

## Storage Template
Immich allows the admin user to set the uploaded filename pattern at the directory and file level as 
well as the storage label for a user. When using a storage template all assets will be stored in
`/var/lib/immich/library`. When it is off they will be stored instead at `/var/lib/immich/upload`.

**References**
* [Storage Template - Immich docs](https://docs.immich.app/administration/storage-template/)

* Each user has a unique string id by default but can be overridden with a custom storage label
  * This value is used to store in `/var/lib/immich/library/<userID>`
  * You can find your ID and Storage Label in `Account Settings >Account > User ID`
* Behavior
  * Immich provides a set of variables that can be used in constructing the template along with 
  custom text
  * Files with the same name won't be overwritten as a sequence will be appended to them
* Default template
  * `Year/Year-Month-Day/Filename.Extension`

### Configure Storage Template
During the setup process or later in settings you can enable the `Storage Template` feature

## Correct Meta Data

### Missing Exif Date
Correcting missing Exif dates can be done with:

1. Using `exiftool` to find missing creation dates
   ```bash
   $ exiftool -r -if 'not $DateTimeOriginal' -filename /path/to/your/folder
   ```
2. Correct missing Exif creation date with `xnviewmp`
   1. Select the photos you want to change
   2. Right click and select `Metadata >Change timestamp...`

## Mobile App
The mobile app browses the server's library and can back up the phone's camera roll to it.

### Server URL
Pangolin's SSO blocks the app on the public `immich` name, so it needs a name it can reach directly 
(see [Caddy and Pangolin](#caddy-and-pangolin)):

1. Set the server URL to `https://immich-vpn.<your-domain>` and connect through the Pangolin client 
   when away from home
2. Optionally, under `Settings >Networking` enable `Automatic URL switching` with the home Wi-Fi name 
   and the LAN URL, so the app goes direct while at home

### Mobile backup
* Original assets are uploaded to `/var/lib/immich/upload` and renamed to hashes, or into 
  `/var/lib/immich/library` when the [Storage Template](#storage-template) is enabled
* There is no option to back up to a custom location

### General Experience
* Very snappy, loads and scroll quickly without lag
  * Synology photos lags on initial load while the NAS comes out of sleep mode
  * Synology has some lag when scrolling through viewing full sized images as well
* Video thumbnails show
  * Synology does not show thumbnails in mobile app for videos

## Maintenance

### Backup
Immich writes its own database dumps daily at 02:00, keeping the last 14, but backing up the media 
is left to you. Immich provides a [Borg](https://www.borgbackup.org/) template for that, or see the 
simpler rsync copy my [nixos-config module](#nightly-backup) uses.

**References**
* [Immich Backup and Restore - docs](https://docs.immich.app/administration/backup-and-restore)
* [Backup Borg template - docs](https://docs.immich.app/guides/template-backup-script)

The NixOS deployment of Immich uses the following paths under `mediaLocation` (`/var/lib/immich`):
* `backups` - Immich's daily automatic database dumps
* `encoded-video` - transcoded videos, regenerable
* `library` - original assets when using the storage template
* `profile` - user profile images
* `thumbs` - thumbnails and previews generated for each upload, regenerable
* `upload` - original assets end up here unless using the storage template

#### Nightly backup in nixos-config
See [Nightly backup](#nightly-backup) for what gets copied.

1. Set `host.backupDir` in the host config and rebuild
2. Trigger a backup manually to check it
   ```bash
   $ sudo systemctl start backup-immich
   ```

#### Restore
The backup share doesn't preserve ownership or modes, so the restore copies content only and then 
resets ownership recursively.

1. Stop the services
   ```bash
   $ sudo systemctl stop immich-server immich-machine-learning
   ```

2. Restore the media
   ```bash
   $ sudo rsync -rlt <backupDir>/immich/ /var/lib/immich/
   ```

3. Reset ownership
   ```bash
   $ sudo chown -R immich:immich /var/lib/immich
   ```

4. Restore the newest `backups/immich-db-backup-*.sql.gz` into the `immich` database following 
   [Immich's restore guide](https://docs.immich.app/administration/backup-and-restore), then start 
   the services
   ```bash
   $ sudo systemctl start immich-server immich-machine-learning
   ```

5. Regenerate thumbnails and encoded video from `Administration >Jobs`

#### Disable Automatic Daily Backup
When testing or if you are using the Borg backup script you'll want to disable the automatic built-in 
database backups to save space as they won't be needed.

**WARNING** don't do this with the nixos-config nightly backup, it relies on these dumps for the 
database.

1. Navigate to `Administration >Settings >Backup Settings`
2. Toggle the `Enable database backups`
3. Click `Save`

### Wipe Immich
Follow the steps below to wipe immich

1. Stop the services
   ```bash
   $ sudo systemctl stop immich-server immich-machine-learning
   ```

2. Drop and recreate the PostgreSQL database
   ```bash
   $ sudo -u postgres psql -c 'DROP DATABASE immich;'
   $ sudo -u postgres psql -c 'CREATE DATABASE immich OWNER immich;'
   $ sudo systemctl stop postgresql
   ```

3. Clear the Redis cache
   ```bash
   $ sudo redis-cli -s /run/redis-immich/redis.sock FLUSHALL
   $ sudo systemctl stop redis-immich
   ```

4. Remove all uploaded media
   ```bash
   $ sudo rm -rf /var/lib/immich/*
   ```

5. Start the services, `postgresql` recreates the vector extensions on start
   ```bash
   $ sudo systemctl start postgresql redis-immich
   $ sudo systemctl start immich-server immich-machine-learning
   ```

### Upgrade
With nixos-config the module and package both come from `nixpkgs-unstable`, so moving that input 
upgrades Immich. The input is pinned to a commit in `flake.nix`, so `clu update` (a plain 
`nix flake update`) does ***not*** move it. Bump the commit by hand.

**References**
* [Immich releases](https://github.com/immich-app/immich/releases)
* [nixpkgs Immich package](https://github.com/NixOS/nixpkgs/blob/nixos-unstable/pkgs/by-name/im/immich/package.nix)
* [Immich postgresql upgrade](https://wiki.nixos.org/wiki/Immich#Upgrading_pgvecto.rs)

What happens on the first start after an upgrade:
* ***Migrations*** - `immich-server` applies the database migrations in order, so skipping releases 
  (e.g. `3.1` straight to `3.3`) is fine
* ***One way*** - migrations can't be reversed. Rolling back the NixOS generation alone leaves a 
  database the older server can't use, so going back means restoring the pre-upgrade dump
* ***VectorChord*** - upstream's NixOS module reindexes `face_index` and `clip_index` when the 
  VectorChord extension version changes. Postgres and its extensions come from the stable `nixpkgs` 
  input, so an unstable-only bump doesn't trigger this
* ***Side effects*** - everything else taken from unstable in `modules/nixpkgs.nix` (vaultwarden, 
  vscode, zed-editor, yt-dlp, ...) moves too
* ***CUDA*** - with `cuda = true` the CUDA onnxruntime is rebuilt locally against the new unstable, 
  which takes a long time

#### Upgrade Immich
1. Read the [release notes](https://github.com/immich-app/immich/releases) for every version being 
   skipped, looking for breaking changes and manual steps (e.g. `v3.2.0`'s cluster groups require a 
   facial recognition reset)
2. Find the current nixos-unstable commit and the Immich version it ships
   ```bash
   $ curl -s https://api.github.com/repos/NixOS/nixpkgs/branches/nixos-unstable | jq -r .commit.sha
   $ nix eval --raw github:nixos/nixpkgs/<commit>#immich.version
   ```
3. Take a database dump on every host running Immich. The newest automatic one in 
   `/var/lib/immich/backups` works if it's from today, otherwise make one
   ```bash
   $ sudo -u immich pg_dump immich | gzip > ~/immich-pre-upgrade.sql.gz
   ```
4. Set the new commit on `nixpkgs-unstable.url` in `flake.nix`, update its comment, and refresh just 
   that input in `flake.lock`
   ```bash
   $ nix flake lock
   $ nix eval --raw .#nixosConfigurations.<host>.pkgs.immich.version
   ```
5. Rebuild the host and watch the migrations run
   ```bash
   $ ./clu update system
   $ journalctl -fu immich-server -u immich-machine-learning
   ```
6. Update the mobile app to match the server version. Play Store and Obtainium both follow the 
   latest release, which can be ahead of nixpkgs
7. Run any follow-up jobs the release notes call for from `Administration >Job Queues`, e.g. 
   `Generate Thumbnails >All` to apply `v3.3.0`'s better resampling to existing thumbnails

#### Roll back an upgrade
1. Switch back to the previous generation
   ```bash
   $ sudo nixos-rebuild switch --rollback
   ```
2. Stop the services, then drop and recreate the database as in [Wipe Immich](#wipe-immich) step 2 
   so no newer migrations are left behind
3. Restore the pre-upgrade dump following [Restore](#restore) step 4, then start the services

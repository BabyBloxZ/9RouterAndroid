![9RouterAndroid banner](banner.png)

# BabyBloxZ 9Router

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version: 1.0.1](https://img.shields.io/badge/Version-1.0.1-blue.svg)](#)
[![Platform: Android aarch64](https://img.shields.io/badge/Platform-Android%20aarch64-orange.svg)](#requirements)

Magisk / KernelSU / APatch module to run 9Router on a rooted Android phone.
Branded fork by **BabyBloxZ**, based on 9RouterAndroid by **OmmniDevv**.

> Fork note: this project is a fork of
> [OmmniDevv/9RouterAndroid](https://github.com/OmmniDevv/9RouterAndroid).
> All original work and credit belong to OmmniDevv (MIT). This fork adds
> out-of-the-box Cloudflare Tunnel support, Tailscale Funnel support, a
> dashboard password reset, an Update button in the WebUI, and BabyBloxZ
> branding.

## About

9Router is an LLM gateway compatible with the OpenAI API. One local
endpoint can route requests to many providers, with automatic fallback
when a provider fails or hits a limit. BabyBloxZ 9Router installs 9Router
as a service on the phone, without Termux and without proot.

After installation you get:

- Dashboard at `http://127.0.0.1:20128/dashboard`
- OpenAI-compatible API at `http://127.0.0.1:20128/v1`
- The root command `9router` for start, stop, status, update, and rollback
- A standalone runtime: glibc bundled in the module zip, plus Node.js
  22 LTS reused from HermesAndroid when present, or downloaded officially
  from nodejs.org when absent
- A hybrid WebUI on `http://127.0.0.1:20129/` (also reachable from the
  KernelSU WebUI button) with an **Update 9Router** card
- Cloudflare Tunnel that works out of the box: the module overlay ships
  `/etc/resolv.conf` and `/etc/ssl/certs/ca-certificates.crt`, so the
  bundled `cloudflared` binary can resolve DNS and verify TLS
- Tailscale Funnel support: the module bundles the official static arm64
  Tailscale build plus wrappers, so the dashboard's Tailscale toggle works
  without Termux and without a manual install

## Requirements

- **aarch64** Android phone (ARM 64-bit). Other architectures are
  rejected at flash time.
- Rooted with Magisk, KernelSU, or APatch.
- Internet during flashing, because Node.js and the 9Router package are
  downloaded at that time. After installation, 9Router runs locally and
  does not need Termux.
- At least 500 MB free on `/data` at flash time. Usage after installation
  is about 120 MB when Node.js is reused, or about 300 MB at peak when
  Node.js also has to be downloaded.

## Installation

1. Download `9RouterAndroid-v1.0.1.zip` from the Releases page.
2. Flash that zip in Magisk, KernelSU, or APatch Manager while online.
3. Wait for the flash log to finish. The module runs a one-time
   self-test by booting 9Router on a spare port to prove the runtime
   works on that phone.
4. Reboot, or run `su -c '9router start'`.
5. Press the Action button in the manager, or open
   `http://127.0.0.1:20128/dashboard` in the phone browser.
6. Log in with the initial password shown in the flash log and in
   `su -c '9router password'`, then **change that password in the
   dashboard as soon as possible**.

## Usage

### Dashboard and API

- Dashboard: `http://127.0.0.1:20128/dashboard`
- API base: `http://127.0.0.1:20128/v1`
- For any OpenAI-compatible client: base URL
  `http://127.0.0.1:20128/v1`, API key taken from the dashboard, model
  chosen from the model list in the dashboard.

Add providers and create API keys in the dashboard as usual. Do not
share your 9Router API key with others, and do not expose the dashboard
to another network unless you understand the risk.

### WebUI (port 20129)

The WebUI is terminal-style: quick buttons for `status`, `start`, `stop`,
`restart`, `log`, `url`, `password`, `reset-password`, `version`,
`doctor`, `models`, a command input for any `9router <command>`, and a
terminal output box.

The **Dashboard Password** card runs `9router reset-password` for you,
with an optional new password typed in the box.

The **Update 9Router** card adds:

- **Update Now** — runs `9router update` directly from the page (asks for
  confirmation first).
- **Check for Update** — runs `9router update --check`.
- **Copy Termux Command** — copies `su -c '9router update'` to the
  clipboard so you can paste it in Termux.

### CLI commands

All commands run as root, for example `su -c '9router status'`.

| Command | Purpose |
| --- | --- |
| `9router status` | Show status, version, bind address, and autostart |
| `9router start` | Start 9Router |
| `9router stop` | Stop 9Router |
| `9router restart` | Stop and start again |
| `9router log` | Show the log, add `-f` to follow it |
| `9router url` | Show dashboard and API URLs |
| `9router password` | Show the initial dashboard password |
| `9router reset-password [NEW]` | Clear the stored dashboard hash so login falls back to `initial_password` (optionally set a new one), then restart |
| `9router config` | Show configuration |
| `9router config set KEY VALUE` | Change one key, then `9router restart` |
| `9router update` | Update 9Router from npm, with automatic rollback if the new release fails to start |
| `9router update --check` | Check for an update without installing |
| `9router update --version X` | Install a specific 9Router version |
| `9router rollback` | Return to the previous 9Router release |
| `9router doctor` | Diagnose runtime, disk, and service health |
| `9router selftest` | Boot once on a spare port for testing |
| `9router version` | Show the 9Router version and the module version |
| `9router models` | List models |
| `9router models <filter>` | List models matching the filter |

### Configuration

The configuration file is `/data/adb/9router/settings.ini`. Change it
with `9router config set KEY VALUE`, then `9router restart`.

| Key | Default | Meaning |
| --- | --- | --- |
| `port` | `20128` | Dashboard and API port |
| `host` | `127.0.0.1` | Loopback only. Change to `0.0.0.0` only if you know the dashboard becomes reachable from the local network, and change the password first |
| `autostart` | `true` | Start automatically on every boot |
| `max_old_space` | `768` | V8 heap limit in MB, tuned for a phone |
| `initial_password` | random per device | Initial dashboard password until you change it in the dashboard |
| `doh` | `auto` | DNS-over-HTTPS inside the Node process, `off` to disable |
| `hermes_dir` | `/data/adb/hermes` | Location of HermesAndroid when present |

### Cloudflare Tunnel

Open the 9Router dashboard, go to Endpoint, and press **Enable** under
Tunnel. The tunnel is handled by a bundled `cloudflared` binary that is
a static Go program, so it reads the system resolver and CA store
directly:

- `/etc/resolv.conf` — missing on Android by default, so Go falls back to
  `[::1]:53` and the tunnel dies immediately. The module overlay now
  provides `nameserver 1.1.1.1` / `8.8.8.8`.
- `/etc/ssl/certs/ca-certificates.crt` — missing on Android as well, so
  TLS verification fails with `x509: certificate signed by unknown
  authority`. The module builds this bundle from the Android CA store at
  flash time (falling back to `https://curl.se/ca/cacert.pem`).

Both files are written into the module overlay by `customize.sh` during
flash, so they persist across reboots without any manual setup.

### Tailscale Funnel

The Tailscale row in **Endpoint** publishes a stable public URL
(`https://<node>.<tailnet>.ts.net`) instead of a random Cloudflare
quick-tunnel hostname. The dashboard's own *Install Tailscale* button
cannot work on Android — it pipes `tailscale.com/install.sh` through
sudo, and Android has neither apt nor sudo — so the module installs
Tailscale itself:

- the official static arm64 build (`tailscale_<ver>_arm64.tgz`, 1.104+
  which carries `feature/androidbin` and `feature/androiddns`) is
  downloaded at flash time into `/data/adb/9router/bin/.ts/`;
- `bin/tailscale` is a wrapper that clears `PATH` first, because Go's
  `faccessat2` is killed by Android seccomp (SIGSYS) when a PATH is set;
- `bin/tailscaled` appends `--tun=userspace-networking`, so the daemon
  never touches Android's TUN device or routing table;
- `bin/sudo` is a shim, because 9router starts the daemon with
  `sudo -S ...` while the module already runs as root;
- `service.sh` starts `tailscaled` at boot on the same socket and state
  directory 9router 0.6.x uses (`/data/adb/9router/data/tailscale`).

One-time setup in the Tailscale admin console (`console.tailscale.com`):

1. **DNS** page → turn on **MagicDNS** and **HTTPS Certificates**.
2. Dashboard → Endpoint → **Tailscale** → Connect, finish the login in
   the browser. If Funnel is not enabled for the tailnet yet, the console
   shows an enable URL — opening it adds the funnel attribute for you.
3. On first enable 9router runs `tailscale cert` and the certificate
   lands in `/data/adb/9router/data/tailscale/certs/` (the module creates
   that folder; without it the provisioning call fails).

Then share `https://<node>.<tailnet>.ts.net/v1` plus an API key. Anyone
on the internet can reach it — the other side does **not** need Tailscale
installed. Funnel also exposes `/dashboard`, so keep **Require API key**
on and change the dashboard password first. For a private alternative,
invite the other person to the tailnet and use Tailscale *serve* instead.

### Connecting HermesAndroid (optional)

If HermesAndroid is installed and you want Hermes to use 9Router as a
provider, run:

```sh
su -c '9router models'
su -c '9router link-hermes --model <provider/model>'
su -c 'hermes.service restart'
```

`link-hermes` creates an API key named `hermes-android` in 9Router,
writes the base URL and key into the Hermes configuration, and keeps
the original Hermes configuration files with a `.routerandroid.bak`
suffix. This step is optional and only changes the Hermes configuration
when you run it yourself.

## Updates and versioning

- Every module update **must** raise `version` in `module.prop` and
  raise `versionCode` by 1.
- The first upstream version is **1.0.0** with `versionCode` **100**.
- Every release zip is named `9RouterAndroid-v<version>.zip`.
- The changelog for each release is on the Releases page.

To update 9Router inside the module without updating the module itself,
use `su -c '9router update'` (or the **Update Now** button in the WebUI).
If a new release fails to start, the module automatically restores the
previous release. To roll back manually, use `su -c '9router rollback'`.

To update the module to a newer version, flash the new zip in the
manager like a normal install. Data in `/data/adb/9router/data` and
`settings.ini` are kept on update.

## Uninstallation

Remove the module from Magisk, KernelSU, or APatch Manager as usual.
The 9Router process is stopped and re-downloadable runtime files are
removed, but the following are kept so a reinstall can pick up where
you left off:

- `/data/adb/9router/data` (database, provider credentials, API keys)
- `/data/adb/9router/settings.ini`

If you want a full wipe, delete both locations manually as root after
removing the module.

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Flash fails, unsupported architecture | The phone is not aarch64. This module is aarch64 only |
| Flash fails, not enough space | Free `/data` until at least 500 MB is available, then flash again |
| Flash fails, no internet | Node.js and the 9Router package are downloaded at flash time. Connect to the internet and flash again |
| Self-test fails at flash time | See `/data/adb/9router/selftest.log` and `/data/adb/9router/install.log`, then run `su -c '9router doctor'` after reboot |
| Dashboard does not open | Check the service with `su -c '9router status'`, then `su -c '9router start'` and `su -c '9router log'` |
| Password forgotten | Run `su -c '9router reset-password'` — it clears the stored hash and restarts, so login falls back to `initial_password` (`su -c '9router reset-password newpass'` sets a new one first). `su -c '9router password'` only prints the initial password |
| Tailscale row says "Tailscale is not installed" | The flash-time download failed. Reflash with internet, then check `ls -l /data/adb/9router/bin/.ts/` |
| `tailscale cert` provisioning failed | `mkdir -p /data/adb/9router/data/tailscale/certs`, then toggle Tailscale off and on again |
| 9Router update fails to start | The module rolls back automatically. Check with `su -c '9router status'` and `su -c '9router rollback'` if needed |
| Tunnel shows `cloudflared killed` | DNS or CA bundle missing: check `cat /etc/resolv.conf` and `ls -l /etc/ssl/certs/ca-certificates.crt`, then reflash the module |
| Tunnel fails with `x509: certificate signed by unknown authority` | The CA bundle is empty. Reflash the module with internet on so `customize.sh` can rebuild it |
| Phone aggressively kills background processes | Exempt the root manager and this process from battery optimization if needed |

## Security

- The service binds to loopback `127.0.0.1` by default. Do not change
  it to `0.0.0.0` without changing the dashboard password first.
- The initial password is random per device and stored in
  `/data/adb/9router/settings.ini` with mode 600. Still change it in
  the dashboard after the first login.
- This module does not change iptables and does not install a system
  proxy. DNS-over-HTTPS runs only inside the 9Router Node process, and
  can be disabled with `doh=off`.
- The only system-wide files this fork adds are `/etc/resolv.conf` and
  `/etc/ssl/certs/ca-certificates.crt`, both needed for `cloudflared`.
- Tailscale Funnel publishes `/v1` and `/dashboard` to the public
  internet. Keep **Require API key** on, hand out a separate key per
  person, and change the dashboard password before enabling it.
- This module does not send user data to any server except downloads
  at flash time (nodejs.org, the npm registry, and curl.se as a CA
  bundle fallback) and provider connections you configure yourself in
  the 9Router dashboard.

## Files on the phone

```text
/data/adb/9router/
  bin/9router            control script, also linked into /data/adb/ksu/bin or /data/adb/ap/bin
  bin/.ts/               static tailscale + tailscaled binaries
  bin/tailscale          wrapper: empty PATH (Android seccomp safe)
  bin/tailscaled         wrapper: forces --tun=userspace-networking
  bin/sudo               shim: module already runs as root
  node/bin/node          wrapper to the glibc loader, node.real is the real Node binary
  glibc/lib/             glibc loader and libraries
  releases/<ver>/        npm 9Router package, current points to the active release
  current -> releases/<ver>
  data/                  9Router DATA_DIR, kept on uninstall
  data/tailscale/        tailscale socket, state and certs/ (9router 0.6.x)
  tailscaled.log         tailscaled daemon log
  settings.ini           configuration, kept on uninstall
  9router.log            service log
  install.log            flash log
```

## Credits and license

- **BabyBloxZ 9Router** — this fork, MIT license.
- **9RouterAndroid** — original module by **OmmniDevv**, MIT license.
  This project is a fork of it; see
  [OmmniDevv/9RouterAndroid](https://github.com/OmmniDevv/9RouterAndroid).
- 9Router is made by decolua, MIT license, downloaded from npm at
  flash time.
- Node.js is made by Node.js contributors, MIT-style license.
- glibc and libstdc++ are LGPL licensed, built from official Debian
  13 trixie aarch64 packages (libc6 2.41, libstdc++6 14.2.0,
  libgcc-s1 14.2.0).
- This module uses the common glibc-loader approach to run a glibc
  Linux binary on Android.

## Changelog

#### v1.0.1 (2026-12-20)

- Tailscale Funnel support: the module downloads the official static
  arm64 Tailscale build at flash time and ships `tailscale`, `tailscaled`
  and `sudo` wrappers in `/data/adb/9router/bin`, so the dashboard's
  Tailscale row works with no Termux and no manual install.
- `tailscaled` is forced into `userspace-networking` mode, so it never
  touches the Android TUN device or routing table, and `service.sh`
  starts it on boot on the same socket and state directory 9router 0.6.x
  uses (`/data/adb/9router/data/tailscale`).
- `customize.sh` pre-creates `data/tailscale/certs`, fixing the non-fatal
  `tailscale cert` failure on first enable.
- New command `9router reset-password [NEW]` and a **Dashboard Password**
  card in the WebUI: clears the stored dashboard hash so login falls back
  to `initial_password`, then restarts 9router.
- `$H/bin` added to the control script PATH so 9router finds the
  Tailscale binaries.

#### v1.0.0 — BabyBloxZ fork (2026-12-18)

- Cloudflare Tunnel fix: `customize.sh` now writes `system/etc/resolv.conf`
  and `system/etc/ssl/certs/ca-certificates.crt` into the module overlay,
  so the bundled `cloudflared` can resolve DNS and verify TLS out of the box.
- WebUI: new **Update 9Router** card with **Update Now**, **Check for
  Update**, and **Copy Termux Command** (copies `su -c '9router update'`).
- Rebranded to **BabyBloxZ 9Router**; all module text translated to English.

#### v1.0.6 (2026-10-28)

- WebUI simplified to only run 9router terminal commands. No separate
  Provider and Settings cards anymore: the page only has quick command
  buttons, a command input, and a terminal-style output box.
- The /api/run endpoint now accepts every 9router terminal subcommand,
  except webui itself and log -f. Shell characters are rejected, update
  and rollback ask for confirmation first, and a typed API key is never
  returned in output.

#### v1.0.5 (2026-10-28)

- Fix for the non-working KernelSU WebUI: the API base is now derived
  from the page port (relative on 20129, otherwise
  `http://127.0.0.1:20129`), so fetch calls no longer hit the KernelSU
  webroot server and return non-JSON.
- WebUI design cleaned up (gradient header, running/stopped badge,
  roomier cards) and every action now has error handling + timeout.

#### v1.0.4 (2026-10-28)

- Fix for the missing KernelSU Action/WebUI buttons: `webroot/index.html`
  is forced to 644 at flash, `action.sh` to 755, and the `webroot` folder
  to 755.
- KernelSU only shows the Action/WebUI buttons when the module is
  ENABLED (toggle on) and after a reboot.

#### v1.0.3 (2026-10-28)

- Hybrid WebUI: the same page opens from the KernelSU WebUI button
  (`webroot/index.html`) and from a browser (`http://127.0.0.1:20129/`).
  The WebUI server starts automatically at flash and at boot.
- From the WebUI you can change/add a provider for Hermes and change
  module settings; settings that need a restart restart 9router
  automatically.
- The built-in 9router dashboard stays separate at
  `http://127.0.0.1:20128/dashboard`, login still uses the 9router
  initial password. This module WebUI is loopback only.

#### v1.0.2 (2026-10-28)

- KernelSU exec like HermesAndroid: `su -c 9router` and
  `su -c 9router.service status` work right after flashing, without
  waiting for a reboot.
- WebUI = the built-in 9router dashboard itself
  (`http://127.0.0.1:20128/dashboard`), not a new server. The Action
  button opens this same dashboard.

#### v1.0.1 (2026-10-28)

- Important fix: the module ID was changed from `9routerandroid` to
  `routerandroid`, because KernelSU rejects IDs that start with a digit
  with "Invalid module ID".
- No other feature changes from v1.0.0.

#### v1.0.0 (2026-10-28)

- First release of 9RouterAndroid by OmmniDevv.
- Standalone module for Magisk, KernelSU, and APatch, aarch64.
- Bundled glibc runtime, Node.js 22 LTS reused from HermesAndroid
  when present or downloaded officially when absent.
- 9Router installed from npm with release management, update,
  rollback, doctor, and flash-time self-test.
- Loopback dashboard by default, random initial password, heap
  limited to 768 MB.
- Full `9router` command set and manager Action button.

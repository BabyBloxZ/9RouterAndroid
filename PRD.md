# PRD: BabyBloxZ 9Router — KernelSU/Magisk module for 9Router (v1.0.0)

## Goal
A single Android root module that installs 9Router (decolua/9router, an
OpenAI-compatible LLM gateway) on a rooted Android phone, with no
dependency on other modules. Branded BabyBloxZ, English README, MIT
license, GitHub banner, and a versioning rule enforced on every release.
This project is a fork of the upstream 9RouterAndroid module; fork credit
is recorded in the README.

## Users and devices
- aarch64 Android phone, rooted with Magisk, KernelSU, or APatch.
- Developed and tested on the phone itself (no PC).

## Functional requirements
1. Flash the module from a root manager, no Termux and no proot.
2. At flash time: check aarch64, check at least 500 MB free space,
   extract glibc from the zip, reuse Hermes' Node.js when present or
   download official Node.js 22 LTS, install 9Router from npm with
   release management, then run a one-time self-test on a spare port.
3. After boot: autostart service runs 9Router on loopback only,
   `http://127.0.0.1:20128/dashboard`, API at
   `http://127.0.0.1:20128/v1`.
4. Manager Action button: status, start when stopped, open dashboard.
5. Full root `9router` command set: start, stop, restart, status, log,
   url, password, config, update, rollback, doctor, selftest, version,
   models, link-hermes (optional).
6. Update 9Router inside the module with automatic rollback if the new
   release fails to start. Update the module by flashing a new zip.
7. Uninstall stops the process and removes re-downloadable runtime
   files, but keeps `/data/adb/9router/data` and `settings.ini`.
8. WebUI on port 20129 (also reachable from the KernelSU WebUI button)
   with glassmorphism theme, quick command buttons, an `Update 9Router`
   card (Update Now / Check for Update / Copy Termux Command), and an
   English-only interface.
9. Cloudflare Tunnel works out of the box: the module overlay provides
   `/etc/resolv.conf` and `/etc/ssl/certs/ca-certificates.crt` for the
   bundled Go `cloudflared` binary.

## Non-functional requirements and security
- Bind loopback only by default. Change to 0.0.0.0 only with awareness
  of the risk and after changing the password.
- Random initial password per device, mode 600, still to be changed in
  the dashboard after the first login.
- DoH runs only inside the Node process and can be disabled.
- No user data ever lands in the repo, release zip, or public logs.

## Versioning rule (hard rule)
- The fork starts at 1.0.0, versionCode 100.
- Every module update bumps version and versionCode +1, updates
  `update.json`, builds a zip named `9RouterAndroid-v<version>.zip`, and
  creates a GitHub Release tagged `v<version>` with that zip attached.

## Acceptance criteria for v1.0.0
- `sh -n` passes for every shell script; `node --check` passes for the
  .cjs helpers.
- The zip contains module.prop, customize.sh, service.sh, action.sh,
  uninstall.sh, META-INF, system/bin/9router, scripts/, glibc.tar.gz.
- module.prop: id routerandroid, version 1.0.0, versionCode 100,
  author BabyBloxZ.
- The GitHub repo contains the English README with the fork note, banner,
  MIT LICENSE, update.json, and the project docs.

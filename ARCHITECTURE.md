# ARCHITECTURE.md (BabyBloxZ 9Router, v1.0.0)

## Overview
Android uses bionic, not glibc, so the official Node.js linux-arm64
binary cannot run directly. This module runs Node through a bundled
glibc loader with a library path pointing at the same glibc libraries.
No proot, no Termux, no runtime dependency on other modules.

## Components
- `glibc.tar.gz` (inside the zip): Debian 13 trixie aarch64 libraries
  built from the official libc6 2.41, libstdc++6 14.2.0, and libgcc-s1
  14.2.0 packages. Contains the loader, libc, libm, libdl, libpthread,
  librt, libanl, libutil, libresolv, libnss_*, libgcc_s, libstdc++.
- `customize.sh`: at flash time, checks aarch64 and free space, stops
  the old instance, extracts glibc, copies helpers and wrappers, reuses
  Hermes' Node when present or downloads official Node 22 LTS with a
  SHA256 check, builds the Android CA bundle for Node
  (NODE_EXTRA_CA_CERTS), writes settings.ini with a random password
  when absent, installs 9Router via `9router update --no-restart`, runs
  a one-time self-test on a spare port, and writes the overlay files
  `system/etc/resolv.conf` and
  `system/etc/ssl/certs/ca-certificates.crt` so `cloudflared` works.
  Writes `.install_state=done` only when every step succeeded.
- `scripts/node-wrapper.sh`: Node wrapper through the glibc loader,
  clears LD_PRELOAD, and has a native escape hatch for testing on a
  normal glibc Linux box.
- `scripts/node-compat.cjs`: preloaded Node fixes process.execPath,
  makes os.networkInterfaces and os.userInfo non-fatal, stops Next.js
  from renaming the process so pgrep works, and provides in-process
  DNS-over-HTTPS to public resolvers when `doh=auto`.
- `scripts/nr-tool.cjs`: dependency-free helper to download 9Router
  releases from the npm registry, probe endpoint health, and create an
  API key through the dashboard.
- `scripts/9router.sh`: main control script installed to
  `/data/adb/9router/bin/9router`. Manages releases in
  `releases/<ver>/` with a `current` symlink and the previous release
  for rollback, an update lock, 60 second health checks, and the full
  command set including doctor and link-hermes.
- `scripts/webui.cjs`: loopback-only WebUI server on port 20129 that
  runs allow-listed `9router` commands and serves the glass UI.
- `service.sh`: on every boot, waits for boot_completed, honours
  autostart=false, links the CLI into /data/adb/ksu/bin or
  /data/adb/ap/bin, then runs `9router start --nowait`.
- `action.sh`: manager Action button — starts if needed, opens the
  dashboard, prints the initial password.
- `system/bin/9router`: Magisk overlay in /system/bin, a wrapper to
  `/data/adb/9router/bin/9router`.
- `uninstall.sh`: stops the process, removes the CLI symlinks, removes
  glibc, node, releases, bin, tmp, home and logs, but keeps data and
  settings.ini.

## Data flow
Phone browser -> http://127.0.0.1:20128/dashboard and /v1 -> 9Router
Node process (custom-server.js directly, not the TUI) -> LLM providers
you configure yourself in the dashboard. No data is sent to any third
party by this module except downloads at flash time (nodejs.org, the
npm registry, and curl.se as a CA bundle fallback) and the provider
connections you set up in 9Router.

## Deliberate decisions
- glibc is rebuilt from official Debian packages so library provenance
  is clear and LGPL licensing is documented.
- Module ID stays `routerandroid` and internal variables use
  ROUTERANDROID_ for consistency.
- Uninstall keeps settings.ini so preferences and the initial password
  survive a reinstall.
- INITIAL_PASSWORD is random, not the upstream default, because even a
  loopback dashboard should not use a publicly known password.
- Node is not bundled in the zip so the zip stays around 2 MB and Node
  is always the latest 22 LTS at flash time. The trade-off is that
  flashing needs internet, which is stated in the README.

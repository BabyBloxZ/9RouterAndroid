# AGENTS.md (BabyBloxZ 9Router project)

## Working rules for this project
- Shell used by the module is POSIX sh (`#!/system/bin/sh`), not bash.
  Do not use arrays, `[[ ]]`, or other bash features, because the
  Magisk/KernelSU install environment does not guarantee bash.
- Never copy another module's scripts verbatim. Only the generic
  Magisk/KernelSU module patterns may be reused (module.prop,
  customize.sh, service.sh, action.sh, uninstall.sh, META-INF stub).
- Do not add system-level DNS redirects, system proxies, or iptables.
  This module only runs 9Router. The deliberate additions are:
  DNS-over-HTTPS inside the Node process only (can be disabled with
  doh=off), an Android CA bundle for Node TLS, and the
  `/etc/resolv.conf` + `/etc/ssl/certs/ca-certificates.crt` overlay
  files that the bundled `cloudflared` binary needs.
- Never commit user data, tokens, API keys, or passwords to the repo.
- Every script change must pass `sh -n` / `node --check` and the zip
  contents must be checked before pushing. Only claim success after
  verifying the remote, not after a local command succeeded.

## Runtime layout on the phone
- `/data/adb/9router/` : root of this module runtime.
- `/data/adb/9router/glibc/lib/` : loader and glibc libraries from the zip.
- `/data/adb/9router/node/` : official Node.js 22 LTS, linux-arm64.
- `/data/adb/9router/bin/` : `node` wrapper and the `9router` control script.
- `/data/adb/9router/releases/` : npm 9Router releases, `current` points
  to the active release, the previous one is kept for rollback.
- `/data/adb/9router/data/` : 9Router data (DATA_DIR), kept on uninstall
  and update.
- `/data/adb/9router/settings.ini` : `autostart=true` by default.
- `/data/adb/9router/.install_state` : holds `done` when the flash
  install finished fully. service.sh refuses to run otherwise.

## Release flow
1. Change module.prop (version and versionCode +1).
2. Build the zip from the contents of `module/` only, not the repo root.
3. Push to GitHub BabyBloxZ/9RouterAndroid.
4. Create a GitHub Release with tag `v<version>` and attach the exact
   zip that was tested.
5. Verify from the remote: fetch the release info and the zip listing,
   then report the release link.

## Additional rules
- Branding: BabyBloxZ. Upstream credit (OmmniDevv) belongs in README only.
- README is English only, with a fork note crediting the upstream module.
- Every update must bump the version: version up, versionCode +1,
  update.json updated, new release zip.
- Mature standard: do not ship half-done releases. All shell scripts
  pass `sh -n`, all .cjs files pass `node --check`, zip contents are
  verified, and the remote result is checked before reporting.
- Repo license: MIT.
- Banner GitHub lives at the repo root as banner.png and shows at the
  top of the README.

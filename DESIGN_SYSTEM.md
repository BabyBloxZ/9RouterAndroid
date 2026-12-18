# DESIGN_SYSTEM.md (BabyBloxZ 9Router)

The visual surface owned by this module is the WebUI on port 20129 (plus
the flash log, Action output and README). The built-in 9Router dashboard
at `http://127.0.0.1:20128/dashboard` is untouched.

## WebUI theme — glassmorphism
- Dark base `#070a18` with soft colour blobs (violet, blue, cyan) behind
  the content.
- Cards: `rgba(255,255,255,.055)` fill, 1px `rgba(255,255,255,.14)`
  border, 18px radius, `backdrop-filter: blur(18px) saturate(140%)`,
  outer shadow plus a 1px inner highlight.
- Buttons: translucent glass; primary buttons use a violet→blue gradient
  with a soft glow. Hover lifts, active scales down slightly.
- Terminal and inputs stay dark translucent so output stays readable;
  input focus gets a violet ring.
- Text is English only and branded BabyBloxZ.

## Terminal messages (flash and Action)
- Prefix info with `- ` and failures with `ERROR: `.
- One line, one fact. No ASCII banners, ANSI colours or emoji in the
  install log, because root manager output gets truncated and re-read.
- Failure messages always name what failed and the log file:
  `/data/adb/9router/install.log` or `/data/adb/9router/service.log`.

## README
- Title, what the module is, requirements (root, aarch64, internet at
  flash time), install, usage, update, uninstall and security notes in
  one README, without unexplained jargon.
- The dashboard password warning sits at the top of the usage section,
  not hidden in a footnote.
- Only official links are listed: the upstream 9Router repo, nodejs.org,
  and this module's release page.

## Naming
- Module ID: `routerandroid` (lowercase, starts with a letter, no
  hyphens — required by module.prop rules in KernelSU and Magisk).
- GitHub repo name: `9RouterAndroid`.
- Release zip name: `9RouterAndroid-v<version>.zip`.

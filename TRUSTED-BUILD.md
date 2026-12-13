# Trusted build

This fork builds Reveal from source on a public CI runner instead of trusting
the hand-built installer attached to upstream releases.

Diff from upstream `steele123/reveal` @ v1.7.0 (39473ca):

1. `.github/workflows/build.yml`: new. Builds on `windows-latest` from the
   pinned `pnpm-lock.yaml` + `Cargo.lock`, prints sha256 of every artifact,
   uploads the NSIS installer and the bare exe. No secrets, no signing key.

2. `src-tauri/tauri.conf.json`: `tauri.updater.active` set to `false`,
   `endpoints` emptied, and the `updater` bundle target dropped (it needs the
   author's private minisign key). Upstream ships `active: true`,
   `dialog: false`, `installMode: "passive"`, so any release signed with that
   key installs itself with no prompt. That is what this fork avoids.

3. `src/reveal.svelte`: the `runUpdater()` call is removed and the status
   starts at `UpToDate`. With the updater disabled, `checkUpdate()` never
   resolves, which would leave the UI stuck on "Checking".

Reviewed in the v1.4.1 → v1.7.0 diff:
- Analytics (`src-tauri/src/analytics.rs`) is now anonymous: region,
  participant count, provider, app version. No Riot IDs or puuids.
- New outbound hosts: stats/counters (u.gg, lolalytics, communitydragon,
  bigbrain), local League APIs (127.0.0.1:2999 live game). ntfy.sh and Discord
  webhooks are opt-in, empty by default.
- New deps: tauri notification/system-tray features, winreg (finds the old
  MSI install to offer removal), tauri-plugin-single-instance, windows-sys.

Updating: branch from the new upstream tag, re-apply 1–3, push. Never merge a
change that re-enables the updater.

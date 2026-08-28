# Trusted build

This fork exists to build Reveal from source on a public CI runner instead of
trusting the hand-built, unsigned MSI attached to upstream releases.

Diff from upstream `steele123/reveal` @ v1.4.1 (aca867d):

1. `.github/workflows/build.yml` — new. Builds on `windows-latest` from the
   pinned `pnpm-lock.yaml` + `Cargo.lock`, prints sha256 of every artifact,
   uploads the MSI/NSIS/exe. No secrets, no signing key.

2. `src-tauri/tauri.conf.json` — `tauri.updater.active` set to `false` and
   `endpoints` emptied. Upstream ships `active: true`, `dialog: false`,
   `installMode: "passive"` against
   `raw.githubusercontent.com/steele123/reveal/main/version.json`, which means
   any future release signed with the author's minisign key installs itself
   with no prompt. That is the whole thing this fork is avoiding, so it is off.

Deliberately NOT changed: the analytics POST to `lobbyreveal.app` in
`src-tauri/src/analytics.rs` fires once per champ select with your Riot ID,
region, and all five teammates' names/tags/puuids. Left in place so behaviour
matches upstream. Delete the `analytics::send_analytics_event(...)` call in
`src-tauri/src/champ_select.rs` to remove it.

Updating: pull upstream, re-apply change 2, push. Never merge a change that
re-enables the updater.

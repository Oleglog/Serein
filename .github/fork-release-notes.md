# Serein fork: frame-path and media-path build

Unofficial fork build of [Serein](https://github.com/ViceVerse-cz/Serein) for Windows x64.
The client itself is upstream code; this build carries a small set of CPU-path changes on the
UI frame path and the screen-share path, plus the fork's own CI, audit and release workflows.

## UI frame path

- **Theme palette memoization** (`crates/ui/src/design.rs`). The palette, including its contrast
  and gamma math, was recomputed at roughly 474 call sites per frame. It is now memoised on the
  complete input set (dark/light, variant, accent, extension theme palettes), so a theme change
  recomputes and an unchanged frame is a cache hit.
- **Message job reuse** (`crates/ui/src/markdown.rs`). Every visible message rebuilt its
  `LayoutJob`, its sections and its inline slots on every frame. The built job is now kept in a
  bounded cache (256 entries / 512 KiB) keyed on the span text and styles, the search query, the
  row height, the style half of the UI and the font metrics the job measures.
- **Avatar upload drain** (`apps/desktop/src/main.rs`). Up to 32 decoded avatars were accepted per
  frame, uploading the same number of textures into one frame after a channel switch. The drain is
  capped at 8 per frame.
- **Preference snapshot throttling** (`apps/desktop/src/main.rs`). The device preference snapshot
  clones keybinds, folders and per-user voice state, and was rebuilt every frame; it is now rebuilt
  at most four times a second.

- **Timeline fingerprint reuse** (`crates/ui/src/timeline.rs`, `crates/session-cache/src/lib.rs`).
  The timeline hashed every visible row whenever any state revision arrived - presence, typing, an
  unrelated channel - and most of that work was re-hashing each message's content, embeds,
  attachments and reactions. A message's revision now moves for every field its row is laid out
  from (the author block, components, the reply target, interactions, the forwarded origin and the
  crosspost flag were missing, and an in-place membership update did not move it at all), so the
  pass can keep each row's layout half next to its revision and recompute it only when the revision
  actually changes. The verdict is unchanged; the repeated hashing is gone.

## Screen share and voice

- **Capture buffer reuse** (`crates/discord-voice/src/screen/capture_windows.rs`). Each captured
  frame allocated a new packed picture and copied it row by row - at 1080p60 roughly 500 MB/s of
  fresh page faults inside the capture callback. The encode loop now hands the picture it displaces
  back, and the capture thread refills that allocation. The pool is bounded to three frames and
  96 MiB.
- **Encoder event wait** (`crates/discord-voice/src/video_encode_windows.rs`). The Media Foundation
  wait polled without blocking and slept 1 ms on every empty poll; with the process timer already
  raised to 1 ms for media, that sleep cost a full millisecond per encoded frame. The wait now spins
  briefly for the transform's own event before falling back to sleeps, with the same 250 ms failure
  deadline.
- **Audio thread class** (`crates/discord-voice/src/timer.rs`, `audio.rs`). The thread that mixes
  and processes captured audio now joins the Windows `Audio` MMCSS class while it runs and reverts
  on exit. A refused request leaves the thread exactly as it was.

## CI

- `fork-checks` (Windows): formatting, Clippy for `ui` and `serein` with `-D warnings`, the UI unit
  tests and a production `cargo check`.
- `fork-audit` (Linux): `cargo audit`, plus `cargo deny` for advisories, bans, wildcard
  requirements and the declared-license policy.
- `fork-release` (Windows): builds the app, the portable zip and the NSIS installer, and publishes
  the GitHub release.

## Considered and not changed

- **Global hotkeys.** The polling in `crates/platform/src/hotkeys/poll.rs` is deliberate: the module
  header documents that registering a plain key would take it from every other application, and
  `RegisterHotKey` reports key presses only, which cannot implement push-to-talk release.
- **Thread pool for the capture conversion.** `std::thread::scope` in `screen/convert.rs` borrows
  the frame without copying; a persistent pool would need `unsafe` or extra copies for a saving of
  roughly one percent of a core during a share.
- **Composer text cache.** Its single entry is tied to the `inlines`/`bidi` state of the same
  layout; widening it would mean snapshotting that state too, for no measurable gain.

## Notes

- Windows x64 only and unsigned: Windows SmartScreen will warn on first launch.
- Version strings stay at upstream `0.1.0`; this fork identifies itself by the release tag.
- Networking, storage, the Discord protocol and the update check are unmodified upstream code. The
  updater still points at the upstream repository, so accepting an update replaces this build.

## Upstream

Everything else is upstream Serein. Report issues that reproduce in upstream code upstream;
report fork-specific problems in this repository.

# Serein fork: frame-path build

Unofficial fork build of [Serein](https://github.com/ViceVerse-cz/Serein) for Windows x64.
The client itself is upstream code; this build carries a small set of CPU-path changes on the
UI frame path plus the fork's own CI and release workflows.

## What this build changes

- **Theme palette memoization** (`crates/ui/src/design.rs`). The palette, including its contrast
  and gamma math, was recomputed at roughly 474 call sites per frame. It is now memoised on the
  complete input set (dark/light, variant, accent, extension theme palettes), so a theme change
  recomputes and an unchanged frame is a cache hit.
- **Avatar upload drain** (`apps/desktop/src/main.rs`). Up to 32 decoded avatars were accepted per
  frame, uploading the same number of textures into one frame after a channel switch. The drain is
  capped at 8 per frame, which spreads the same work over four frames instead of stalling one.
- **Preference snapshot throttling** (`apps/desktop/src/main.rs`). The device preference snapshot
  clones keybinds, folders and per-user voice state, and was rebuilt every frame; it is now rebuilt
  at most four times a second, still far faster than preferences are persisted.

## Considered and not changed

- **Timeline layout fingerprint.** The pass is expensive on every state revision, but no provably
  sound cheap version exists inside `timeline.rs`: the model's `Message::revision` is neither
  necessary nor sufficient for layout, member and role renames change layout with no message
  revision, and a reloaded page resets revisions. Guessing would silently break message updates or
  scroll anchoring. The correct fix needs a layout revision owned by `session-cache`, which is out
  of scope for this fork.
- **Composer text cache.** The single-entry cache is tied to the `inlines`/`bidi` state of the same
  layout; widening it would require snapshotting that state too, for no measurable gain.

## Notes

- Windows x64 only and unsigned: Windows SmartScreen will warn on first launch.
- Version strings stay at upstream `0.1.0`; this fork identifies itself by the release tag.
- Voice, screen share, noise suppression, networking and storage are unmodified upstream code.

## Upstream

Everything else is upstream Serein. Report issues that reproduce in upstream code upstream;
report fork-specific problems in this repository.

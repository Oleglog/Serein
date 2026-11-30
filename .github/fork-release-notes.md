# Serein fork: frame-path build

Unofficial fork build of [Serein](https://github.com/ViceVerse-cz/Serein) for Windows x64.
Same client as upstream, with a small set of CPU-path changes on the UI frame path.

## What this build changes

- **Theme palette memoization.** `crates/ui/src/design.rs` recomputed the full palette,
  including contrast and gamma math, on every one of roughly 474 per-frame call sites. The
  result is now memoized on the complete input set (theme, variant, accent, extension theme,
  window effects), so a theme change still recomputes and an unchanged frame does not.
- **Message text layout reuse.** `crates/ui/src/markdown.rs` rebuilt a `LayoutJob` for the same
  unchanged message every frame; the built job is now reused while its inputs stay identical.
- **Timeline layout fingerprint.** The pass that decides whether row layout changed now hashes
  less work per row on every state revision while keeping the same result.
- **Avatar upload drain.** `apps/desktop/src/main.rs` accepted up to 32 decoded avatars per
  frame, which uploaded up to 32 textures into one frame after a channel switch. The drain is
  capped at 8 per frame, so the same work is spread over four frames instead of stalling one.
- **Preference snapshot throttling.** The full device-preference snapshot (keybinds, folders,
  per-user voice state) was rebuilt every frame; it is now rebuilt at most four times a second,
  which is still far faster than preferences are persisted.

## Notes

- Windows x64 only, unsigned. Windows SmartScreen will warn on first launch.
- Version strings stay at the upstream `0.1.0`; this fork identifies itself by the release tag.
- Voice, screen share and noise suppression are unmodified upstream code.

## Upstream

Everything else in this build is upstream Serein. Report issues that reproduce in upstream
code to the upstream project; report fork-specific problems in this repository.

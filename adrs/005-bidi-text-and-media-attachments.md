# ADR 005: Unicode BiDi Text, Grapheme-Safe Emojis, and Media Attachments

Status: Accepted
Date: 2026-12-20

## Context

Real-world X timelines contain Arabic (RTL) and mixed LTR/RTL posts, multi-codepoint emoji sequences (ZWJ, skin tones, flags), and photo/video/GIF attachments. In v1.0.0:
- `ratatui` rendered Arabic text strictly left-to-right without UAX #9 BiDi reordering.
- Snippet truncation used `.chars().take(72)`, which could split multi-codepoint emoji sequences or Arabic combining marks.
- `OfficialXApiProvider::get_home_feed` did not request `attachments.media_keys` or `includes.media`, so photos and videos were invisible.

## Decision

1. Add **`src/text.rs`** providing:
   - Arabic Unicode block detection (`is_arabic_char`, `contains_arabic`).
   - **Unicode BiDi (UAX #9)** reordering via `unicode-bidi`, controlled by `bidi = true` (default) in `config.toml` so users whose terminal already performs BiDi reordering can disable it.
   - Display-width truncation on **grapheme cluster boundaries** via `unicode-segmentation` + `unicode-width` so emojis and combining marks are never split.
   - Duration formatting (`m:ss`) and compact media badges (e.g., `[📷2 🎬]`).
2. Extend `Post` in `src/provider/mod.rs` with `MediaKind` (`Photo`, `Video`, `AnimatedGif`, `Unknown`), `MediaAttachment` (`media_key`, `kind`, `url`, `preview_image_url`, `alt_text`, `width`, `height`, `duration_ms`), and `media: Vec<MediaAttachment>`.
3. Update `OfficialXApiProvider::get_home_feed` to request `tweet.fields=...attachments`, `expansions=author_id,attachments.media_keys`, and `media.fields=type,url,preview_image_url,alt_text,variants,width,height,duration_ms`, selecting the **highest-bitrate `video/mp4` variant** for videos/GIFs.
4. Add the **`o`** keybinding in the TUI to open the selected post's first media URL (or fall back to `https://x.com/<username>/status/<id>`) in the system viewer/browser.
5. Map HTTP **`402 Payment Required`** cleanly to an actionable message linking to `https://console.x.com`.

## Consequences

- **Positive:** Accurate mixed Arabic/English display, intact emoji rendering, complete photo/video/GIF metadata in both CLI (`--json` and formatted text) and TUI, and one-key media opening.
- **Negative:** Slight increase in JSON payload size from expanded media fields; terminals that perform native BiDi reordering may need `bidi = false` in `config.toml`.

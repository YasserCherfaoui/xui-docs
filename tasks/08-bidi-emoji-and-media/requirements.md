# Requirements: Arabic BiDi, Emojis & Media Attachments

## Goal
Ensure accurate display of Arabic (RTL) and mixed LTR/RTL text, intact multi-codepoint emoji rendering, and complete photo/video/GIF metadata in both CLI and TUI modes.

## Functional Requirements
- Detect Arabic characters and reorder RTL/mixed lines using Unicode BiDi (UAX #9).
- Provide a `bidi = true` (default) toggle in `config.toml`.
- Truncate feed snippets on grapheme cluster boundaries respecting terminal column width so ZWJ emojis, flags, skin tones, and combining marks are never split.
- Extend `Post` with `MediaKind` (`Photo`, `Video`, `AnimatedGif`, `Unknown`) and `MediaAttachment`.
- Expand `attachments.media_keys` and `includes.media` in `OfficialXApiProvider::get_home_feed`, selecting the highest-bitrate `video/mp4` variant for videos/GIFs.
- Render media labels (`📷 Photo`, `🎬 Video (m:ss)`, `🎞 GIF`), resolution, alt text, and URLs in CLI and TUI, plus compact feed badges (e.g., `[📷2 🎬]`).
- Add `o` keybinding in the TUI to open the selected post's first media URL (or fall back to `https://x.com/<username>/status/<id>`).
- Map HTTP `402 Payment Required` to a clean message pointing to `https://console.x.com`.

## Acceptance Criteria
- BiDi leaves pure LTR unchanged and reorders Arabic when enabled.
- Grapheme truncation never splits ZWJ emoji sequences.
- Video variant parser selects the highest-bitrate `video/mp4` URL over HLS or lower-bitrate MP4s.

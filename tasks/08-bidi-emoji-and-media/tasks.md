# Tasks: Arabic BiDi, Emojis & Media Attachments

- [x] Add `unicode-bidi`, `unicode-segmentation`, and `unicode-width` dependencies and `bidi = true` config option
- [x] Implement `src/text.rs` with Arabic detection, UAX #9 BiDi reordering, grapheme truncation, and media formatters
- [x] Add `MediaKind` and `MediaAttachment` to `src/provider/mod.rs` and expand media fields in `src/provider/official.rs`
- [x] Update HTTP `402 Payment Required` handling to link cleanly to `https://console.x.com`
- [x] Update CLI feed output, TUI badges/preview pane, and add `o` open-URL keybinding
- [x] Add unit tests for Arabic BiDi, emoji truncation, media badges/durations, and highest-bitrate MP4 selection

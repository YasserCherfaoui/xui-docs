# Tasks: Inline Terminal Image Previews

- [x] Add `ratatui-image` v8 (`crossterm`), `image` v0.25 (`jpeg`, `png`, `gif`, `webp`), and `tokio` `sync` dependencies
- [x] Add `inline_images = true` toggle to `config.toml` and `thumbnail_url()` to `MediaAttachment`
- [x] Implement `MediaCache` in `src/tui/media.rs` with Warp Kitty/iTerm2 detection, half-block fallback, and async caching
- [x] Integrate `StatefulImage` rendering, protocol header badge, and loading/error states into `src/tui/ui.rs` and `src/tui/mod.rs`

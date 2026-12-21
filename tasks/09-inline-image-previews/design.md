# Design: Inline Terminal Image Previews

## Modules
- `Cargo.toml`: Adds `ratatui-image = { version = "8", default-features = false, features = ["crossterm"] }`, `image = { version = "0.25", default-features = false, features = ["jpeg", "png", "gif", "webp"] }`, and `tokio` `sync` feature.
- `src/config.rs`: Adds `inline_images: bool` (default `true`).
- `src/provider/mod.rs`: Adds `MediaAttachment::thumbnail_url()` (returns `url` for photos, `preview_image_url` for videos/GIFs).
- `src/tui/media.rs`: `MediaCache` holding `picker`, `client`, `cache`, `in_flight`, `failed`, and unbounded `mpsc` channels (`request()`, `poll_ready()`, `get_mut()`, `protocol_name()`).
- `src/tui/ui.rs`: Splits the preview pane vertically when a cached thumbnail exists and renders `ratatui_image::StatefulImage::default()`.
- `src/tui/mod.rs`: Polls `media_cache.poll_ready()` on every loop tick and passes `cfg.inline_images` from `src/main.rs`.

# Requirements: Inline Terminal Image Previews

## Goal
Render photo and video thumbnail previews directly inside the TUI preview pane on modern terminals such as **Warp** (Kitty Graphics Protocol and iTerm2 `OSC 1337`), with graceful fallback everywhere else.

## Functional Requirements
- Auto-detect the terminal's graphics protocol using `ratatui-image` v8 (`Picker::from_query_stdio()`).
- Fall back cleanly to Unicode half-blocks (`Picker::from_fontsize((8, 16))`) when stdio query fails or is unavailable.
- Fetch thumbnails asynchronously without blocking the TUI event loop.
- Decode images (`jpeg`, `png`, `gif`, `webp`) off the main thread (`spawn_blocking`).
- Cache decoded `StatefulProtocol` entries in memory and track in-flight/failed URLs to prevent duplicate downloads or retry storms.
- Display the active graphics protocol in the TUI header (`img: Kitty`, `img: Iterm2`, `img: Halfblocks`, etc.).
- Render `[loading inline preview...]` while downloading and `[preview unavailable — press o to open]` on failure.
- Provide `inline_images = true` (default) in `config.toml`.

## Acceptance Criteria
- Pure-Rust image decoding compiles cleanly on macOS, Linux, and Windows.
- Scrolling stays responsive while thumbnails load asynchronously.
- Disabling `inline_images` skips stdio protocol probing and thumbnail downloads.

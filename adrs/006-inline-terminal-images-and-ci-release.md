# ADR 006: Inline Terminal Images and Push-to-Main Auto-Release CI

Status: Accepted
Date: 2026-12-20

## Context

Users browsing photo- and video-heavy timelines in modern GPU-accelerated terminals such as **Warp** (which natively supports both the **Kitty Graphics Protocol** and **iTerm2 Inline Images (`OSC 1337`)**, though not SIXEL) benefit from seeing thumbnails directly inside the TUI preview pane. Separately, Linux CI/Release builds failed on `libdbus-sys` (`keyring`'s `sync-secret-service` feature), and releases previously only ran on manual `v*` tag pushes.

## Decision

1. **Inline Terminal Images (`src/tui/media.rs`):**
   - Add `ratatui-image` v8 (`crossterm`) and `image` v0.25 (`jpeg`, `png`, `gif`, `webp`) plus `tokio`'s `sync` feature.
   - Auto-detect terminal graphics protocol via `Picker::from_query_stdio()` (picking Kitty/iTerm2 on Warp), falling back to half-blocks via `Picker::from_fontsize((8, 16))` if unsupported or non-TTY.
   - Download thumbnails asynchronously in the background, decode on `tokio::task::spawn_blocking`, and cache `StatefulProtocol` entries in memory (`MediaCache`).
   - Add `inline_images = true` (default) in `config.toml` and display the active protocol badge in the TUI header (`img: Kitty`, `img: Iterm2`, `img: Halfblocks`, etc.).
2. **Linux CI Fix (`ci.yml` and `release.yml`):**
   - Install `libdbus-1-dev` and `pkg-config` via `apt-get` guarded by `if: runner.os == 'Linux'`.
3. **Auto-Release on Push to `main` (`release.yml`):**
   - Trigger the 4-target Release workflow (`aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-unknown-linux-gnu`, `x86_64-pc-windows-msvc` + `.sha256` checksums) on every push to `main`, in addition to `v*` tags and `workflow_dispatch`.
   - When triggered by a push to `main`, compute a collision-free tag `v<Cargo.toml version>-<run_number>-<short_sha>` and publish with `make_latest: "true"`.

## Consequences

- **Positive:** Crisp inline photo/video thumbnail previews in Warp without blocking scrolling; green CI across Ubuntu, macOS, and Windows; every merge/push to `main` produces verified cross-platform release artifacts automatically.
- **Negative:** Adds pure-Rust image decoding crates to `Cargo.lock` (slightly longer cold builds and larger binary, ~3.2–3.9 MB compressed). Every push to `main` creates a new release tag and consumes runner minutes for all 4 targets.

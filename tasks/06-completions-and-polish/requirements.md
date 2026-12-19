# Requirements: Completions and Polish

## Goal
Provide shell completions, cross-platform CI, automated multi-target releases, and clean documentation.

## Functional Requirements
- `xui completions <bash|zsh|fish|powershell>` prints shell completion scripts via `clap_complete`.
- `.github/workflows/ci.yml` runs `cargo test --locked` and `cargo build --release --locked` on Ubuntu, macOS, and Windows.
- `.github/workflows/release.yml` builds 4 targets (`aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-unknown-linux-gnu`, `x86_64-pc-windows-msvc`) with `.sha256` checksums on `v*` tags.
- Zero compiler warnings across `cargo check`, `cargo test`, and `cargo build --release`.

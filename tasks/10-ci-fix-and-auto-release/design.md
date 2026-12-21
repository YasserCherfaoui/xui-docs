# Design: Linux CI Fix & Push-to-Main Auto-Release

## Workflow Changes
- `.github/workflows/ci.yml`: Adds Linux system dependency install (`libdbus-1-dev pkg-config`) before `cargo test --locked` and `cargo build --release --locked`.
- `.github/workflows/release.yml`:
  - Triggers: `push.branches: [main]`, `push.tags: ["v*"]`, and `workflow_dispatch`.
  - Checkout ref: `${{ inputs.tag || github.sha }}`.
  - Tag resolution: Uses `inputs.tag` for manual dispatch, `GITHUB_REF_NAME` for tag pushes, or `v<version>-<run_number>-<short_sha>` for branch pushes.
  - Installs `libdbus-1-dev pkg-config` on Linux before building `x86_64-unknown-linux-gnu`.
  - Publishes 8 release assets (4 archives + 4 `.sha256` files) via `softprops/action-gh-release@v2` with `make_latest: "true"`.
- `Cargo.toml` / `Cargo.lock`: Bumped to `1.1.0`.

## Verified Runs
- CI run: `50564144970` (Ubuntu, macOS, Windows — all green).
- Release run: `50564543419` (published `v1.1.0-2-5824e7b`).

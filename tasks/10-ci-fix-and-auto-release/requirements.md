# Requirements: Linux CI Fix & Push-to-Main Auto-Release

## Goal
Fix cross-platform Linux build failures in GitHub Actions and ensure every push to `main` automatically publishes a cross-platform GitHub Release.

## Functional Requirements
- Install `libdbus-1-dev` and `pkg-config` on Linux runners in both `.github/workflows/ci.yml` and `.github/workflows/release.yml` (required by `libdbus-sys` / `keyring`'s `sync-secret-service` feature).
- Guard the apt-get step with `if: runner.os == 'Linux'` so macOS and Windows jobs remain unaffected.
- Trigger `.github/workflows/release.yml` on every push to `main` (in addition to `v*` tags and `workflow_dispatch`).
- Auto-generate unique tags `v<Cargo.toml version>-<run_number>-<short_sha>` on pushes to `main` and publish with `make_latest: "true"`.
- Bump `Cargo.toml` version to `1.1.0` and keep `Cargo.lock` synchronized.

## Acceptance Criteria
- CI passes on `ubuntu-latest`, `macos-latest`, and `windows-latest`.
- Release workflow builds all 4 targets (`aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-unknown-linux-gnu`, `x86_64-pc-windows-msvc`) + `.sha256` checksums and publishes release `v1.1.0-2-5824e7b`.

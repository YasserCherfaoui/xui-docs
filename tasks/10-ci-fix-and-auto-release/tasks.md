# Tasks: Linux CI Fix & Push-to-Main Auto-Release

- [x] Add `libdbus-1-dev` and `pkg-config` install step (Linux only) to `.github/workflows/ci.yml` and `.github/workflows/release.yml`
- [x] Update `.github/workflows/release.yml` to trigger on pushes to `main` with tag `v<version>-<run_number>-<short_sha>`
- [x] Bump `Cargo.toml` version to `1.1.0` and update `Cargo.lock`
- [x] Verify green CI across Ubuntu/macOS/Windows (`50564144970`) and published release `v1.1.0-2-5824e7b` (`50564543419`)

# Design: Completions and Polish

## Modules
- `src/cli/completions.rs`: Uses `clap_complete::generate` with `Cli::command()`.
- `.github/workflows/ci.yml`: Matrix CI on Ubuntu, macOS, and Windows with `actions/checkout@v7`, `dtolnay/rust-toolchain@stable`, `Swatinem/rust-cache@v2`.
- `.github/workflows/release.yml`: Tag-triggered release pipeline with `actions/upload-artifact@v7`, `actions/download-artifact@v8`, and `softprops/action-gh-release@v2`.

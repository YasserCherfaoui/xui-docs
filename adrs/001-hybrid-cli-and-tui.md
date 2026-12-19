# ADR 001: Hybrid CLI and TUI in a Single Binary

Status: Accepted
Date: 2026-12-19

## Context

Terminal users interact with X in two distinct workflows:

1. Quick, scriptable, one-shot operations (posting from a script, piping JSON feed output to `jq`, liking a specific post ID).
2. Interactive browsing of the home timeline with keyboard navigation and contextual popups.

Shipping two separate binaries duplicates authentication, configuration, provider wiring, and release packaging.

## Decision

Build `xui` as a single Rust binary using `clap` v4 (`derive`) with optional subcommands:

- When invoked with **no subcommand** (`xui`), launch the full-screen `ratatui` + `crossterm` TUI.
- When invoked with a **subcommand** (`xui feed`, `xui post`, etc.), execute the CLI command, print results to stdout, and exit with an appropriate status code.

## Consequences

- **Positive:** One binary to install, release, checksum, and configure. Shared `config`, `secrets`, and `provider` layers guarantee identical behavior across modes.
- **Negative:** Slightly larger binary than a pure CLI tool due to `ratatui`/`crossterm`, though still fast and low-footprint in Rust release builds.

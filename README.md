# xui-docs

Documentation, architecture decision records (ADRs), specifications, and feature task packages for **[`xui`](https://github.com/YasserCherfaoui/xui)** — a fast, low-footprint, cross-platform hybrid CLI + TUI terminal client for X (Twitter) built in Rust.

## Repository Structure

```text
xui-docs/
├── README.md
├── specs/
│   └── overview.md
├── adrs/
│   ├── 001-hybrid-cli-and-tui.md
│   ├── 002-official-x-api-byok-keychain.md
│   └── 003-provider-adapter-pattern.md
└── tasks/
    ├── 01-auth-and-keychain/
    ├── 02-provider-adapter/
    ├── 03-cli-feed-and-post/
    ├── 04-cli-interactions/
    ├── 05-tui-core-loop/
    └── 06-completions-and-polish/
```

## Quick Links

- **Source repository:** <https://github.com/YasserCherfaoui/xui>
- **Overview spec:** [`specs/overview.md`](specs/overview.md)
- **Validation:** Run `spec check --strict` from the root of this repository.

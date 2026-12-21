# xui-docs

Documentation, architecture decision records (ADRs), specifications, and feature task packages for **[`xui`](https://github.com/YasserCherfaoui/xui)** (`v1.1.0`) — a fast, low-footprint, cross-platform hybrid CLI + TUI terminal client for X (Twitter) built in Rust.

## Repository Structure

```text
xui-docs/
├── README.md
├── specs/
│   └── overview.md
├── adrs/
│   ├── 001-hybrid-cli-and-tui.md
│   ├── 002-official-x-api-byok-keychain.md
│   ├── 003-provider-adapter-pattern.md
│   ├── 004-oauth2-pkce-and-auto-refresh.md
│   ├── 005-bidi-text-and-media-attachments.md
│   └── 006-inline-terminal-images-and-ci-release.md
└── tasks/
    ├── 01-auth-and-keychain/
    ├── 02-provider-adapter/
    ├── 03-cli-feed-and-post/
    ├── 04-cli-interactions/
    ├── 05-tui-core-loop/
    ├── 06-completions-and-polish/
    ├── 07-oauth-pkce-login/
    ├── 08-bidi-emoji-and-media/
    ├── 09-inline-image-previews/
    └── 10-ci-fix-and-auto-release/
```

<!-- spec:index:start -->
## Table of Contents

Overall progress: **43/43** tasks (100.0%).

### Specs
- [specs/overview.md](specs/overview.md)

### ADRs
- [ADR 001: Hybrid CLI and TUI in a Single Binary](adrs/001-hybrid-cli-and-tui.md) — `Accepted`
- [ADR 002: Official X API v2 with BYOK and OS Keychain Storage](adrs/002-official-x-api-byok-keychain.md) — `Accepted`
- [ADR 003: Provider Adapter Pattern (`XProvider` Trait)](adrs/003-provider-adapter-pattern.md) — `Accepted`
- [ADR 004: OAuth 2.0 PKCE Browser Login and Automatic Token Refresh](adrs/004-oauth2-pkce-and-auto-refresh.md) — `Accepted`
- [ADR 005: Unicode BiDi Text, Grapheme-Safe Emojis, and Media Attachments](adrs/005-bidi-text-and-media-attachments.md) — `Accepted`
- [ADR 006: Inline Terminal Images and Push-to-Main Auto-Release CI](adrs/006-inline-terminal-images-and-ci-release.md) — `Accepted`

### Features
- [01-auth-and-keychain](tasks/01-auth-and-keychain/requirements.md) — 4/4 (100%)
- [02-provider-adapter](tasks/02-provider-adapter/requirements.md) — 4/4 (100%)
- [03-cli-feed-and-post](tasks/03-cli-feed-and-post/requirements.md) — 3/3 (100%)
- [04-cli-interactions](tasks/04-cli-interactions/requirements.md) — 5/5 (100%)
- [05-tui-core-loop](tasks/05-tui-core-loop/requirements.md) — 4/4 (100%)
- [06-completions-and-polish](tasks/06-completions-and-polish/requirements.md) — 4/4 (100%)
- [07-oauth-pkce-login](tasks/07-oauth-pkce-login/requirements.md) — 5/5 (100%)
- [08-bidi-emoji-and-media](tasks/08-bidi-emoji-and-media/requirements.md) — 6/6 (100%)
- [09-inline-image-previews](tasks/09-inline-image-previews/requirements.md) — 4/4 (100%)
- [10-ci-fix-and-auto-release](tasks/10-ci-fix-and-auto-release/requirements.md) — 4/4 (100%)
<!-- spec:index:end -->

## Quick Links

- **Source repository:** <https://github.com/YasserCherfaoui/xui>
- **Latest release:** <https://github.com/YasserCherfaoui/xui/releases/tag/v1.1.0-2-5824e7b>
- **Overview spec:** [`specs/overview.md`](specs/overview.md)
- **Validation:** Run `spec check --strict` from the root of this repository.

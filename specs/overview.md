# xui — System Overview Specification (v1.1.0)

## 1. Mission

`xui` is a fast, low-footprint, cross-platform (macOS, Linux, Windows) **Rust** terminal client for **X (Twitter)** delivered as a single binary with two operating modes:

- **TUI Mode:** Invoking `xui` with no arguments launches a full-screen interactive terminal UI powered by `ratatui` and `crossterm` featuring a scrollable home feed, Arabic BiDi/emoji-safe rendering, inline photo/video thumbnail previews (`ratatui-image`), a post detail preview pane, compose/reply/quote popups, and single-key actions (`o` opens media or post URLs).
- **CLI Mode:** Invoking `xui <command>` executes fast, scriptable subcommands directly in the terminal (`auth`, `feed`, `post`, `reply`, `like`, `repost`, `quote`, `completions`).

## 2. Architecture

```text
┌───────────────────────────────────────────────────────────┐
│                         xui                               │
│               (Single Rust Binary v1.1.0)                 │
├─────────────────────────────┬─────────────────────────────┤
│          CLI Mode           │          TUI Mode           │
│         (clap v4 +          │    (ratatui + crossterm +   │
│        clap_complete)       │   ratatui-image / image)    │
├─────────────────────────────┴─────────────────────────────┤
│        Text & Media Helpers (src/text.rs)                 │
│   unicode-bidi • unicode-segmentation • unicode-width     │
├───────────────────────────────────────────────────────────┤
│                    XProvider Trait                        │
│                  (src/provider/mod.rs)                    │
├───────────────────────────────────────────────────────────┤
│                 OfficialXApiProvider                      │
│               (src/provider/official.rs)                  │
│           X API v2 over reqwest (rustls-tls)              │
├───────────────────┬───────────────────┬───────────────────┤
│   OAuth 2.0 PKCE  │    Local Config   │    OS Keychain    │
│   (src/oauth.rs)  │  (config.toml via │   (keyring v3:    │
│  + auto-refresh   │  directories v5)  │ xui:<prof>:<key>) │
└───────────────────┴───────────────────┴───────────────────┘
```

## 3. Security & Privacy Model

- **Bring-Your-Own-Keys (BYOK):** Users supply their own X API v2 OAuth 2.0 Client ID (and optional Client Secret for confidential apps) or manual user access token.
- **OAuth 2.0 PKCE + Auto-Refresh:** `xui auth login --oauth` runs a local loopback callback listener (`http://127.0.0.1:8080/callback`), verifies CSRF `state`, resolves `user_id` via `/2/users/me`, and automatically refreshes expired access tokens (60-second leeway).
- **OS Keychain Only:** All tokens and client secrets (`access_token`, `refresh_token`, `expires_at`, `client_id`, `client_secret`, `user_id`, optional `bearer_token`) are stored exclusively in the OS Keychain (`apple-native`, `windows-native`, `sync-secret-service`). Plain-text token files are never written to disk.
- **Non-Secret Config (`config.toml`):**
  - `active_profile = "default"` — active Keychain profile namespace.
  - `default_limit = 20` — default feed fetch size.
  - `bidi = true` — enable Unicode BiDi (UAX #9) reordering for Arabic/mixed RTL text.
  - `inline_images = true` — enable inline photo/video thumbnail previews in the TUI (Kitty/iTerm2 auto-detection on Warp, half-block fallback elsewhere).

## 4. Supported CLI Commands

| Command | Description |
| --- | --- |
| `xui` | Launch interactive TUI mode |
| `xui auth login --oauth [--client-id <id>] [--client-secret <secret>] [--redirect-uri <uri>]` | Interactive OAuth 2.0 PKCE browser login with auto-refresh |
| `xui auth login --access-token <token> --user-id <id>` | Manual credential login |
| `xui auth status` | Inspect credential presence and token expiry for the active profile |
| `xui auth logout` | Remove all stored credentials from OS Keychain |
| `xui feed [--limit <n>] [--json]` | Fetch home timeline (with media metadata) as formatted text or JSON |
| `xui post <text>` | Publish a new post |
| `xui reply <post-id> <text>` | Reply to an existing post |
| `xui like <post-id>` | Like a post |
| `xui repost <post-id>` | Repost (retweet) a post |
| `xui quote <post-id> <text>` | Publish a quote post |
| `xui completions <shell>` | Print shell completions (`bash`, `zsh`, `fish`, `powershell`) |

## 5. Known Operational Notes

- **HTTP `402 Payment Required` (`credits depleted`):** X API v2 requires paid API credits/plan at `https://console.x.com` to read the home timeline (`GET /2/users/{id}/timelines/reverse_chronological`). `xui` surfaces a clear error pointing users to `https://console.x.com`.
- **Auto-Release CI:** Every push to `main` runs 3-OS CI (`ubuntu-latest`, `macos-latest`, `windows-latest`, installing `libdbus-1-dev` and `pkg-config` on Linux) and automatically publishes a 4-target release with `.sha256` checksums (`v<version>-<run_number>-<short_sha>`).

## 6. Non-Goals (v1.1.0)

- Scraping or unofficial cookie/session authentication (deferred to future `XProvider` implementations).
- Direct inline video playback in the terminal (thumbnails render inline; pressing `o` opens the highest-bitrate `video/mp4` URL).
- Streaming/WebSocket real-time firehose.

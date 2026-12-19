# xui — System Overview Specification

## 1. Mission

`xui` is a fast, low-footprint, cross-platform (macOS, Linux, Windows) **Rust** terminal client for **X (Twitter)** delivered as a single binary with two operating modes:

- **TUI Mode:** Invoking `xui` with no arguments launches a full-screen interactive terminal UI powered by `ratatui` and `crossterm` featuring a scrollable home feed, post detail preview pane, compose/reply/quote popups, and single-key actions.
- **CLI Mode:** Invoking `xui <command>` executes fast, scriptable subcommands directly in the terminal (`auth`, `feed`, `post`, `reply`, `like`, `repost`, `quote`, `completions`).

## 2. Architecture

```text
┌─────────────────────────────────────────────┐
│                   xui                       │
│         (Single Rust Binary v1.0.0)         │
├──────────────────────┬──────────────────────┤
│      CLI Mode        │      TUI Mode        │
│    (clap v4 +        │  (ratatui +          │
│   clap_complete)     │    crossterm)        │
├──────────────────────┴──────────────────────┤
│              XProvider Trait                │
│            (src/provider/mod.rs)            │
├─────────────────────────────────────────────┤
│           OfficialXApiProvider              │
│         (src/provider/official.rs)          │
│     X API v2 over reqwest (rustls-tls)      │
├──────────────────────┬──────────────────────┤
│    Local Config      │    OS Keychain       │
│  (config.toml via    │   (keyring v3:       │
│   directories v5)    │ xui:<profile>:<key>) │
└──────────────────────┴──────────────────────┘
```

## 3. Security & Privacy Model

- **Bring-Your-Own-Keys (BYOK):** Users supply their own X API v2 credentials.
- **OS Keychain Only:** Secrets are stored exclusively in the operating system keychain (`apple-native`, `windows-native`, `sync-secret-service`). Plain-text token files are never written to disk.
- **Non-Secret Config:** `config.toml` only stores preferences such as `default_limit` and `active_profile`.

## 4. Supported CLI Commands

| Command | Description |
| --- | --- |
| `xui` | Launch interactive TUI mode |
| `xui auth login` | Store X API credentials in OS Keychain |
| `xui auth status` | Inspect credential presence for the active profile |
| `xui auth logout` | Remove stored credentials from OS Keychain |
| `xui feed [--limit <n>] [--json]` | Fetch home timeline as formatted text or JSON |
| `xui post <text>` | Publish a new post |
| `xui reply <post-id> <text>` | Reply to an existing post |
| `xui like <post-id>` | Like a post |
| `xui repost <post-id>` | Repost (retweet) a post |
| `xui quote <post-id> <text>` | Publish a quote post |
| `xui completions <shell>` | Print shell completions (`bash`, `zsh`, `fish`, `powershell`) |

## 5. Non-Goals (v1.0.0)

- Scraping or unofficial cookie/session authentication (deferred to future `XProvider` implementations).
- Media rendering or video playback in the terminal.
- Streaming/WebSocket real-time firehose.

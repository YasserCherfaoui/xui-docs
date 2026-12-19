# ADR 003: Provider Adapter Pattern (`XProvider` Trait)

Status: Accepted
Date: 2026-12-19

## Context

The X API ecosystem evolves frequently, and future versions of `xui` may support alternative backends (e.g., cookie/session providers, cached offline readers, or mock servers for testing). Tightly coupling HTTP request/response structs to CLI commands and TUI widgets makes testing difficult and locks the UI to one backend.

## Decision

Introduce a clean async trait `XProvider` in `src/provider/mod.rs` defining domain operations:

- `get_home_feed(limit: usize, pagination_token: Option<&str>) -> Result<FeedPage>`
- `create_post(text: &str) -> Result<Post>`
- `reply_to_post(post_id: &str, text: &str) -> Result<Post>`
- `like_post(post_id: &str) -> Result<()>`
- `repost(post_id: &str) -> Result<()>`
- `quote_post(post_id: &str, text: &str) -> Result<Post>`

Shared domain models (`Post`, `Author`, `FeedPage`) live in `src/provider/mod.rs`. The official X API v2 client lives in `src/provider/official.rs` (`OfficialXApiProvider`).

## Consequences

- **Positive:** CLI and TUI layers depend only on `XProvider`, enabling deterministic unit tests using a mock implementation without live X API keys.
- **Negative:** Minor boilerplate for trait boxing/async dispatch (`Pin<Box<dyn Future<...>>>` or explicit async trait pattern without extra dependencies).

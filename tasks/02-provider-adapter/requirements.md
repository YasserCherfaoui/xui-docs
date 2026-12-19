# Requirements: Provider Adapter

## Goal
Decouple CLI and TUI layers from the X API v2 transport using a clean `XProvider` trait.

## Functional Requirements
- Define shared domain structs: `Author`, `Post`, `FeedPage` (all `Serialize`, `Deserialize`, `Clone`, `Debug`).
- Define `XProvider` trait with `get_home_feed`, `create_post`, `reply_to_post`, `like_post`, `repost`, and `quote_post`.
- Implement `OfficialXApiProvider` targeting X API v2 endpoints using `reqwest` with `rustls-tls`.
- Map HTTP `401`/`403` to clear authentication errors and `429` to rate-limit notices (including `retry-after` / `x-rate-limit-reset` when present).

## Acceptance Criteria
- CLI and TUI accept generic/trait-object `XProvider` so tests run against a `MockXProvider`.
- Domain structs serialize cleanly to JSON for `--json` CLI output.

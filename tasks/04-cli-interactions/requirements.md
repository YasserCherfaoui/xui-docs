# Requirements: CLI Interactions

## Goal
Support replying, liking, reposting, and quoting posts from the command line.

## Functional Requirements
- `xui reply <post-id> <text>` calls `XProvider::reply_to_post`.
- `xui like <post-id>` calls `XProvider::like_post`.
- `xui repost <post-id>` calls `XProvider::repost`.
- `xui quote <post-id> <text>` calls `XProvider::quote_post`.

## Acceptance Criteria
- Each command rejects empty post IDs (and empty text for `reply`/`quote`).
- Clear confirmation messages are printed on success.

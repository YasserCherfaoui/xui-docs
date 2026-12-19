# Requirements: CLI Feed and Post

## Goal
Support reading the home timeline and publishing new posts directly from the terminal.

## Functional Requirements
- `xui feed [--limit <n>] [--json]` fetches up to `<n>` posts (defaulting to `config.default_limit`) and renders either formatted human-readable output or valid JSON.
- `xui post <text>` validates non-empty text, creates a post via `XProvider::create_post`, and prints confirmation with the created post ID.

## Acceptance Criteria
- `--json` outputs valid JSON matching `FeedPage`.
- Formatted feed output shows author handle, timestamp (when available), post ID, text, and counts.

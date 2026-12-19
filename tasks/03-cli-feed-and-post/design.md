# Design: CLI Feed and Post

## Modules
- `src/cli/feed.rs`: Calls `provider.get_home_feed(limit, None)` and formats either JSON (`serde_json::to_string_pretty`) or readable text lines.
- `src/cli/post.rs`: Calls `provider.create_post(&text)` and prints confirmation.

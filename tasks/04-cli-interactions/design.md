# Design: CLI Interactions

## Modules
- `src/cli/interactions.rs`: Implements `handle_reply`, `handle_like`, `handle_repost`, and `handle_quote` delegating to `&dyn XProvider`.
- Registered in `src/cli/mod.rs` under `clap` `Commands` enum.

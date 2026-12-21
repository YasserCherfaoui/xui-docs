# Design: Arabic BiDi, Emojis & Media Attachments

## Modules
- `src/text.rs`: `is_arabic_char`, `contains_arabic`, `format_display_line`, `format_display_text`, `truncate_to_display_width`, `format_duration`, `media_summary_badge`, `media_item_label`.
- `src/config.rs`: Adds `bidi: bool` (default `true`).
- `src/provider/mod.rs`: Adds `MediaKind`, `MediaAttachment` (with `best_url()` and `thumbnail_url()`), and `Post::media`.
- `src/provider/official.rs`: Requests `attachments` and `media.fields`, parses `includes.media`, adds `api_media_to_domain()`, and handles `StatusCode::PAYMENT_REQUIRED`.
- `src/cli/feed.rs`: Renders BiDi text and media labels/alt text/URLs; includes `media` in `--json`.
- `src/tui/app.rs`, `src/tui/ui.rs`, `src/tui/mod.rs`: Shows media badges in feed list, full media section in preview pane, and handles `AppAction::Open` on `o`.

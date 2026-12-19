# Design: TUI Core Loop

## Modules
- `src/tui/app.rs`: Pure state machine (`App`, `PopupMode`, `AppAction`, `handle_key_event`) managing feed items, selection index, popup input buffer, help toggle, loading flag, status message, and quit flag.
- `src/tui/ui.rs`: `ratatui` layout rendering header, split feed list + detail preview pane, optional centered popup dialog, optional help overlay/bar, and bottom status bar.
- `src/tui/mod.rs`: `crossterm` raw mode / alternate screen lifecycle, event loop polling, and async action dispatch to `XProvider`.

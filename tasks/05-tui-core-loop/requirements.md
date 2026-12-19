# Requirements: TUI Core Loop

## Goal
Provide an interactive, full-screen `ratatui` + `crossterm` terminal UI when `xui` is launched with no arguments.

## Functional Requirements
- Scrollable home feed list navigated with `j`/`k` or Up/Down arrows.
- Detail/preview pane showing the selected post's full text, author, timestamp, and engagement counts.
- Keybindings:
  - `l`: like selected post
  - `t`: repost selected post
  - `r`: open reply popup
  - `q`: open quote popup
  - `n`: open new post popup
  - `R`: refresh feed
  - `Esc`: cancel active popup or quit app
  - `?`: toggle help bar
- Status bar displaying active profile, loading state, and API errors (e.g., rate-limit notices).
- Restore terminal state cleanly on exit or error.

## Acceptance Criteria
- TUI state transitions are unit-testable without a terminal or live X API keys.

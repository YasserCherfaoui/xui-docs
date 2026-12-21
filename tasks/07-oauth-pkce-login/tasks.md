# Tasks: OAuth 2.0 PKCE Login & Auto-Refresh

- [x] Add `base64`, `getrandom`, `sha2`, `url`, and `tokio` (`net`, `io-util`, `time`) dependencies
- [x] Implement `src/oauth.rs` PKCE generation, loopback callback server, token exchange/refresh, and `/2/users/me` lookup
- [x] Extend `src/secrets.rs` and `src/cli/auth.rs` for OAuth credentials, `--oauth` flag, and expiry status
- [x] Wire 60s-leeway automatic token refresh into `src/main.rs`
- [x] Add unit tests for RFC 7636 PKCE vector, authorize URL encoding, callback validation, and expiry leeway

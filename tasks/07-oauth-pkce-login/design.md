# Design: OAuth 2.0 PKCE Login & Auto-Refresh

## Modules
- `src/oauth.rs`:
  - `generate_pkce_pair()` / `compute_s256_challenge()` using `getrandom`, `sha2`, `base64` (`URL_SAFE_NO_PAD`).
  - `build_authorize_url()` using `url::Url` targeting `https://x.com/i/oauth2/authorize`.
  - `wait_for_callback()` using `tokio::net::TcpListener`, ignoring unrelated paths like `/favicon.ico`, returning HTML status pages.
  - `open_browser()` using `open` (macOS), `xdg-open` (Linux), or `cmd /C start` (Windows).
  - `exchange_code()` and `refresh_access_token()` targeting `https://api.x.com/2/oauth2/token`.
  - `fetch_me_user_id()` targeting `https://api.x.com/2/users/me`.
- `src/secrets.rs`: Adds `KEY_REFRESH_TOKEN`, `KEY_EXPIRES_AT`, `KEY_CLIENT_ID`, `KEY_CLIENT_SECRET`, `is_token_expired()`, and `save_oauth_credentials()`.
- `src/cli/auth.rs` & `src/cli/mod.rs`: Adds `--oauth`, `--client-id`, `--client-secret`, `--redirect-uri` flags and displays refresh/expiry state in `xui auth status`.
- `src/main.rs`: Makes `build_provider()` async and performs transparent token refresh when expired.

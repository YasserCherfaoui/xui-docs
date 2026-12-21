# ADR 004: OAuth 2.0 PKCE Browser Login and Automatic Token Refresh

Status: Accepted
Date: 2026-12-20

## Context

In `xui` v1.0.0, users had to manually perform the OAuth 2.0 PKCE flow with `curl`/Python to mint a user access token and look up their numeric X user ID via `/2/users/me`. Because X authorization codes are single-use and expire in ~30 seconds, and user access tokens expire after ~2 hours, manual setup was error-prone and impractical for everyday use.

## Decision

1. Add `src/oauth.rs` and `xui auth login --oauth` implementing the full **OAuth 2.0 Authorization Code Flow with PKCE (`S256`)** directly in `xui`:
   - Starts a temporary local HTTP loopback listener (`http://127.0.0.1:8080/callback` by default, configurable via `--redirect-uri`).
   - Generates cryptographic `code_verifier`, `S256` `code_challenge`, and CSRF `state`, verifying `state` on callback.
   - Automatically opens the user's default browser (`open` / `xdg-open` / `cmd /C start`) and prints the URL for manual fallback.
   - Exchanges the authorization code at `https://api.x.com/2/oauth2/token` (using HTTP Basic Auth when `client_secret` is provided for confidential apps).
   - Queries `GET https://api.x.com/2/users/me` to automatically resolve the numeric `user_id`.
2. Persist `access_token`, `refresh_token`, `expires_at`, `client_id`, optional `client_secret`, and `user_id` exclusively in the **OS Keychain** (`keyring` v3) under `xui:<profile>:<key>`.
3. Automatically refresh expired access tokens (with a **60-second leeway**) in `main.rs` before constructing `OfficialXApiProvider`, saving rotated tokens back to the OS Keychain.
4. Retain manual `xui auth login --access-token <token> --user-id <id>` for headless or scripted setups.

## Consequences

- **Positive:** One-command interactive login with zero manual `curl` steps; expired tokens renew seamlessly without re-authorizing; secrets stay exclusively in the OS Keychain.
- **Negative:** Users must register the matching callback URI (e.g., `http://127.0.0.1:8080/callback`) once in `console.x.com`. Adds `base64`, `getrandom`, `sha2`, and `url` crates plus `tokio` `net`/`io-util`/`time` features.

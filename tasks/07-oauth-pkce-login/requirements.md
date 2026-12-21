# Requirements: OAuth 2.0 PKCE Login & Auto-Refresh

## Goal
Replace manual `curl`/Python PKCE token minting with a single-command interactive browser login (`xui auth login --oauth`) and automatic token renewal.

## Functional Requirements
- Support `xui auth login --oauth [--client-id <id>] [--client-secret <secret>] [--redirect-uri <uri>]`.
- Start a local loopback HTTP callback server (`http://127.0.0.1:8080/callback` by default) with a 5-minute timeout.
- Generate cryptographic PKCE `code_verifier`, `S256` `code_challenge`, and CSRF `state`, validating `state` on callback.
- Open the authorization URL automatically in the default browser (with URL printed for manual fallback).
- Exchange the authorization code for `access_token` and `refresh_token` (with HTTP Basic Auth when `client_secret` is provided).
- Automatically resolve the numeric `user_id` via `GET /2/users/me`.
- Store `access_token`, `refresh_token`, `expires_at`, `client_id`, optional `client_secret`, and `user_id` exclusively in the OS Keychain (`keyring` v3).
- Automatically refresh expired access tokens (60s leeway) before constructing `OfficialXApiProvider`, persisting rotated tokens.
- Keep manual `xui auth login --access-token <token> --user-id <id>` working.

## Acceptance Criteria
- RFC 7636 PKCE test vector passes.
- Callback query parser handles valid codes, rejects mismatched `state`, and surfaces OAuth `error`/`error_description`.
- Token expiry helper respects 60-second leeway.

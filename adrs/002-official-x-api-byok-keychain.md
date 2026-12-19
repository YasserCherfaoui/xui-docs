# ADR 002: Official X API v2 with BYOK and OS Keychain Storage

Status: Accepted
Date: 2026-12-19

## Context

Accessing X requires authentication. Embedding shared application credentials in an open-source CLI/TUI risks token revocation, rate-limit exhaustion across users, and terms-of-service violations. Storing user API tokens in plain-text config files exposes sensitive credentials on disk.

## Decision

1. Use the **official X API v2** over HTTPS (`reqwest` with `rustls-tls`).
2. Adopt a **Bring-Your-Own-Keys (BYOK)** model where each user supplies their own OAuth 2.0 user access token (and optional bearer token / user ID).
3. Store all credentials exclusively in the **OS Keychain** via `keyring` v3 (`apple-native`, `windows-native`, `sync-secret-service`), namespaced as `xui:<profile>:<key>`.
4. Store only non-secret settings (`active_profile`, `default_limit`) in `config.toml` via `directories` v5.

## Consequences

- **Positive:** Zero secrets on disk in plain text; works natively with macOS Keychain, Windows Credential Manager, and Linux Secret Service; each user controls their own API quota.
- **Negative:** Users must configure their own X Developer credentials before making live API calls. Headless environments without a secret service daemon must provide one or run in test/mock mode.

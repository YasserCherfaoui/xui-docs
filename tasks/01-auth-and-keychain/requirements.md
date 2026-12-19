# Requirements: Auth & OS Keychain

## Goal
Provide secure, cross-platform credential storage and local non-secret configuration for `xui`.

## Functional Requirements
- Load and save non-secret settings (`active_profile`, `default_limit`) in `config.toml` under `ProjectDirs::from("", "", "xui")`.
- Store, retrieve, and delete X API credentials in the OS Keychain via `keyring` v3.
- Namespace keychain entries as `xui:<profile>:<key>`.
- Support `xui auth login`, `xui auth status`, and `xui auth logout`.
- Never write API tokens or secrets to plain-text files.

## Acceptance Criteria
- Config roundtrips cleanly through TOML serialization.
- Keychain key formatting is deterministic and unit-tested.
- Missing credentials produce clear, actionable error messages guiding users to run `xui auth login`.

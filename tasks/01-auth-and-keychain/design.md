# Design: Auth & OS Keychain

## Modules
- `src/config.rs`: `Config` struct with `active_profile: String` (default `"default"`) and `default_limit: usize` (default `20`), plus `config_path()`, `load()`, `save()`.
- `src/secrets.rs`: `SecretStore` using `keyring::Entry::new("xui", &secret_account(profile, key))` and helper `format_key(profile, key) -> String` returning `xui:<profile>:<key>`.
- `src/cli/auth.rs`: Handles `login` (prompts or accepts flags for `--access-token`, `--user-id`, optional `--bearer-token`), `status` (prints whether each key is present without leaking values), and `logout` (deletes stored keys).

## Error Handling
All errors use `anyhow::Result` with human-readable context.

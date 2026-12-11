# OtterPass

**Local-first, individual-focused, zero-knowledge password manager.**

OtterPass is built around a shared **Rust** security engine (`otter-core`), native clients for **Android** and **Desktop**, and an **optional zero-knowledge sync backend** (`otter-sync`). Your vault is always usable offline with zero account required; optional sync layers end-to-end encrypted multi-device sync on top without trusting the server.

## Repositories

| Repository | Purpose | Stack |
|---|---|---|
| [`specs`](https://github.com/OtterPass/specs) | Authoritative product manifesto, 2SKD cryptography RFC, test vectors, wire schemas, and White Otter brand assets | Markdown / JSON / SVG |
| [`otter-core`](https://github.com/OtterPass/otter-core) | Zero-knowledge crypto, 2SKD keyslots, encrypted storage, TOTP, generators, importers, sync state, and UniFFI bindings | Rust (`Cargo` workspace) |
| [`otter-android`](https://github.com/OtterPass/otter-android) | Native Android Jetpack Compose client, Autofill Service, Biometrics + Keystore sealing, Emergency Kit | Kotlin / Jetpack Compose |
| [`otter-desktop`](https://github.com/OtterPass/otter-desktop) | Native desktop client with OS keychain/TPM integration and browser bridge | Native UI + Rust |
| [`otter-sync`](https://github.com/OtterPass/otter-sync) | Optional blind zero-knowledge sync service (never sees master passwords, secret keys, or vault plaintext) | Rust |

## Security Architecture at a Glance

- **2-Secret Key Derivation (2SKD):** Inspired by 1Password’s dual-secret model, combining a user **Master Password** (via hardware-accelerated `PBKDF2-HMAC-SHA256`) with a client-generated **128-bit Secret Key** (`HKDF-SHA256`) that never leaves user devices or Emergency Kits.
- **Instant, low-memory unlocks:** Fast native SHA-256 verification across mobile, desktop, and constrained autofill contexts without sacrificing offline resistance for synced or backed-up vaults.
- **Hardware-sealed local Secret Key:** Stored inside Android Keystore / OS Keychain rather than plaintext alongside the encrypted SQLite database.
- **Deterministic memory zeroization:** Secret material lives inside Rust types protected with `zeroize` and wiped immediately on drop or lock.

## License

Apache License 2.0 — see individual repositories for `LICENSE`.

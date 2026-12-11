# Contributing to OtterPass

## Core Engineering Rules

1. **Specifications first (`OtterPass/specs` is law):** Cryptographic parameters, keyslot formats, archive headers, and sync API contracts MUST be defined in `OtterPass/specs` before implementing across `otter-core`, `otter-android`, `otter-desktop`, or `otter-sync`.
2. **Separation of concerns:**
   - **No crypto or vault business logic in UI repositories.** `otter-android` and `otter-desktop` handle OS integration (Keystore/Keychain, Biometrics, Autofill, UI) and delegate all vault/crypto operations to `otter-core`.
   - **No network or UI assumptions in `otter-core`.**
3. **Sibling local-dev layout:** Keep all repositories checked out side-by-side under one parent directory (e.g. `~/Projects/OtterPass/`):
   ```text
   OtterPass/
     .github/
     specs/
     otter-core/
     otter-android/
     otter-desktop/
     otter-sync/
   ```
   Client repos support local path overrides for rapid iteration against `../otter-core`, while CI builds against tagged releases.
4. **Zero plaintext secrets in tests or logs:** Never commit real credentials or assert/log decrypted secrets in plaintext diagnostics.

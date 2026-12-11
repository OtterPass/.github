# Contributing to Otter

## Core Engineering Rules

1. **Specifications first:** Cryptographic parameters, keyslot formats, archive headers, and sync API contracts MUST be specified and test-vectored before implementation across core, clients, or sync services.
2. **Separation of concerns:**
   - **No crypto or vault business logic in UI clients.** Native Android and Desktop apps handle OS integration (Keystore/Keychain, Biometrics, Autofill, UI) and delegate all vault/crypto operations to the shared Rust core.
   - **No network or UI assumptions in core.**
3. **Zero plaintext secrets in tests or logs:** Never commit real credentials or assert/log decrypted secrets in plaintext diagnostics.

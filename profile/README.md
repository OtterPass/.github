<div align="center">
  <img src="https://github.com/OtterPass/.github/blob/main/assets/otter-emblem.svg?raw=true" width="116" height="116" alt="Otter" />
  <h1>Otter</h1>
  <p><strong>Local-first, zero-knowledge password manager built for individuals.</strong></p>
</div>

---

### Why Otter

Most password managers force a trade-off between **polished responsiveness** and **open, user-owned software**.

Otter is engineered from the ground up to combine **1Password-grade speed and dual-secret cryptography** with **Bitwarden-grade open independence**: free, offline-first, Apache-2.0 licensed, and strictly designed for one person managing their own secrets — with zero subscriptions, zero tracking, and zero enterprise bloat.

---

### Security Architecture

- **Two-Secret Key Derivation (`2SKD`):** Vault keys are derived by combining a memorized Master Password (`PBKDF2-HMAC-SHA256`) with a client-generated `128-bit` Secret Key (`HKDF-SHA256`). Because remote sync blobs and external backups never carry an unwrapped Secret Key, unlocks stay fast and low-memory on every platform without exposing synced vaults to offline password brute-forcing.
- **Hardware-Sealed Device Keys:** Local `128-bit` Secret Key material is sealed inside OS hardware security (**Android Keystore**, **macOS Keychain**, **Windows DPAPI**, or **Linux Secret Service / TPM**) rather than stored in plaintext beside the encrypted vault database.
- **Authenticated Envelope Encryption:** Every keyslot, canary check, and vault item record is encrypted with random `256-bit` vault keys under `AES-256-GCM` with domain-separated Associated Data (`AAD`).
- **Shared Rust Core & Memory Hygiene:** Cryptography, keyslots, storage, and sync reconciliation live in a single Rust core compiled cleanly for native clients, using deterministic memory wiping (`zeroize`) rather than garbage-collected heap copies.
- **Offline-First, Blind Sync Optional:** Every vault operation works completely offline with no account required. Optional multi-device sync runs strictly over end-to-end encrypted envelopes so the server never learns passwords, Secret Keys, or vault metadata.

---

### Architecture Overview

| Layer | Responsibility | Status |
|---|---|---|
| **Specifications** | Cryptography RFC, cross-platform JSON test vectors, wire schemas, brand assets | Active foundation *(private)* |
| **Core Engine** | Shared Rust workspace (`crypto`, `vault`, `storage`, `sync`, UniFFI bindings) | Active foundation *(private)* |
| **Android** | Native Kotlin + Jetpack Compose client, Autofill, Biometrics, Android Keystore | Active foundation *(private)* |
| **Desktop** | Native desktop client, OS keychain integration, browser bridge | Planned *(private)* |
| **Sync** | Optional blind zero-knowledge sync backend | Planned *(private)* |

---

### Security & License

- **License:** [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **Vulnerability Disclosure:** See [`SECURITY.md`](https://github.com/OtterPass/.github/blob/main/SECURITY.md)
- **Engineering Standards:** See [`CONTRIBUTING.md`](https://github.com/OtterPass/.github/blob/main/CONTRIBUTING.md)

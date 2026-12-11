# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in any `OtterPass` repository (cryptography, key derivation, Android Keystore handling, Autofill isolation, memory zeroization, or sync protocol):

1. **Do not** open a public issue or disclose details publicly before a fix is released.
2. Report privately via GitHub Security Advisories on the affected repository (`Security` -> `Advisories` -> `Report a vulnerability`), or contact the maintainer (`@Manpreet113`) directly.
3. Include reproduction steps, affected commit/tag, and potential impact.

## Cryptographic & Security Invariants

- Master passwords, 128-bit Secret Keys, DEKs, and decrypted vault fields MUST never be written to logs, analytics, crash reports, or unencrypted disk caches.
- `otter-sync` MUST remain blind to Secret Keys, DEKs, and plaintext vault metadata.
- Cross-platform test vectors in `OtterPass/specs` are authoritative; any deviation is a critical defect.

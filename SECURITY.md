# Security Policy — Arinzu Code

## Official Distribution & Integrity Verification

Official release APKs for **Arinzu Code** are published **exclusively** on this GitHub Releases page:
`https://github.com/neloydev/arinzu-code/releases`

Before installing any APK, verify its **SHA-256** checksum against the `.sha256` file attached to the release:

```bash
sha256sum Arinzu-Code-v1.0.0.apk
```

- **v1.0.0 SHA-256:** `04ba40d8c3993f8b21bdb3236d3908c06e7cda73fc4a58548c0f1cebabbf9611`

Never install modified APKs from unofficial third-party mirrors.

## Security Architecture

- **Private Source & Signing Keys**: Application source code, release signing keystores (`.jks`), `key.properties`, and backend service configs are strictly kept private and never published to this repository.
- **Release Hardening**: Official builds are compiled with Android 16 (API 36), 16 KB page-size alignment, R8 code shrinking/obfuscation, resource shrinking, and stripped verbose/debug logs.
- **Local-Only User Credentials**: Your AI provider API keys and GitHub Personal Access Tokens are stored locally on your device. Android cloud backup is explicitly disabled (`android:allowBackup="false"`).
- **HTTPS-Only Network Policy**: Cleartext HTTP traffic is disabled globally via `network_security_config.xml` (allowed solely for `127.0.0.1` / `localhost` on-device live web preview).
- **Scoped Storage**: Uses Android Scoped Storage without requiring broad `MANAGE_EXTERNAL_STORAGE` or `READ_MEDIA_*` permissions.

## Reporting a Vulnerability

If you discover a security issue in Arinzu Code, please report it responsibly without disclosing it publicly first:

- **Telegram:** [@aura_vibes_itachi](https://t.me/aura_vibes_itachi)
- **GitHub Security Advisories:** Use the private **Security → Report a vulnerability** tab if enabled.

We will acknowledge reports promptly and release a patched build as quickly as possible.

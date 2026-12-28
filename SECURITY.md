# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| **3.4.x** | Yes |
| 3.3.x | Security fixes only |

## Built-In Security Controls (v3.4.0)

- **Transport**: Native **TLS 1.3** (`autocert` Let's Encrypt, corporate PKI / AD CS PEM, password-protected `.pfx`/`.p12` PKCS#12 upload, ECDSA P-384 self-signed generator, zero-downtime hot-reload), HSTS, and strict trusted-proxy CIDR validation.
- **Authentication**: Local **Argon2id** (`64 MiB`, `t=3`, `p=2`) with ANSSI 4-class policy (min 12 chars), `HttpOnly`/`SameSite=Strict`/`Secure` 12h sessions, IP rate limiting, SHA-512 single-use 15m SMTP reset tokens, and CLI emergency reset (`--reset-admin-password`).
- **Enterprise SSO (OIDC)**: **PKCE S256**, `state`, `nonce`, and **3-tier RBAC** (Service `/`, QR Codes/Badges `/badges`, Admin `/settings`) supporting IdP groups and multi-line allowlists.
- **Data Protection**: Optional **AES-256-GCM encryption at rest** (`LENC1` / `enc:v1:...`) with master key outside `data/` (`LITHO_DATA_KEY` or config dir), write-only encrypted secrets (`oidc.client_secret`, `smtp.password`), and anti-AI headers (`X-Robots-Tag: noindex, nofollow, noai, noimageai`, `/robots.txt`).
- **SQL Safety**: 100% parameterized SQL queries across PostgreSQL 19.0 and SQLite 3.55.0.
- **Packaging**: All release artifacts are built and signed locally on the maintainer's workstation with Go 1.26 (`-trimpath -ldflags="-s -w -buildid="`) — no cloud GitHub Actions CI/CD runners are used.

## Reporting a Vulnerability

If you discover a security vulnerability in **Lithotheque Server** (`lithotheque-server`), please report it privately using GitHub's **[Private Vulnerability Reporting](../../security/advisories/new)** form.

**Do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Please include:
- A description of the vulnerability and its potential impact.
- Steps to reproduce the issue.
- Any relevant logs or configuration details.

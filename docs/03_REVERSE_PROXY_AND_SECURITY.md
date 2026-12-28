# Reverse Proxy, Native TLS 1.3 & Enterprise Security Guide

This document details how to secure **Lithotheque Server** (`v3.4.0`) with **native HTTPS (TLS 1.3)**, external reverse proxies (**Nginx, Caddy, Azure, OVHcloud**), **Argon2id + SMTP recovery**, **Enterprise OIDC SSO (3-tier RBAC)**, and **AES-256-GCM at-rest encryption**.

---

## 1. Option A — Native HTTPS (TLS 1.3) Directly in `/settings`

Lithotheque Server supports direct TLS termination with **any certificate authority**:
- **`autocert` (Let's Encrypt)**: automatic certificate issuance & renewal on TCP `:443` (requires `:80` reachable for ACME).
- **`custom` (Any CA / Corporate PKI / AD CS / OVH / DigiCert / Cloudflare)**:
  - **Manual import** via `/settings`: upload `.crt`/`.key`, combined PEM bundle, or password-protected **`.pfx`/`.p12` (PKCS#12)** archives.
  - **Automated renewal**: point directly to PEM file paths (Certbot, HashiCorp Vault, AD CS script).
  - **Internal self-signed**: 1-click **ECDSA P-384** generator.
  - **Zero-downtime TLS hot-reload**: certificate updates apply live without dropping connections.
- **Hardening options**: enforce **TLS 1.3 only**, enable **HSTS**, and optionally redirect HTTP → HTTPS.

---

## 2. Option B — External Reverse Proxy / Cloud (`mode: "off"`)

When terminating TLS upstream (F5, HAProxy, Nginx, Caddy, IIS ARR, Azure App Service, OVH SSL Gateway):
1. Select the **Cloud / Reverse Proxy** profile in `/settings` (`tls.mode = "off"`, bind `127.0.0.1:8080`).
2. Enable **`trust_proxy_headers`** and specify **`trusted_proxies`** CIDRs (e.g. `127.0.0.1/32, 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16`, or `*` for managed PaaS).

### Nginx Example
```nginx
server {
    listen 443 ssl http2;
    server_name lithotheque.company.com;

    ssl_certificate /etc/ssl/certs/lithotheque-server.crt;
    ssl_certificate_key /etc/ssl/private/lithotheque-server.key;
    ssl_protocols TLSv1.3 TLSv1.2;

    client_max_body_size 500M;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }
}
```

### Caddy Example
```caddy
lithotheque.company.com {
    reverse_proxy 127.0.0.1:8080
    request_body { max_size 500MB }
}
```

---

## 3. Admin Authentication: Argon2id + SMTP Recovery

- **Argon2id hashing** (`64 MiB`, `t=3`, `p=2`).
- **ANSSI 4-class password policy**: minimum **12 characters** (uppercase, lowercase, digit, special character).
- **Session cookies**: `HttpOnly`, `SameSite=Strict`, `Secure` (on HTTPS), 12h expiry, IP rate limiting (5 failures / 15 min → `429`).
- **SMTP password reset**: single-use **SHA-512** hashed tokens valid for 15 min. SMTP username/password are optional (supports unauthenticated internal relays on port 25).
- **Emergency CLI reset**: `lithotheque-server --reset-admin-password`.

---

## 4. Enterprise SSO (OpenID Connect / PKCE S256) & 3-Tier RBAC

Compatible with **Microsoft Entra ID, Keycloak, Google Workspace, Okta, and Authentik**:
1. **Tier 1 — Service Access (`/`)**: optional site gate requiring SSO login before opening the website (mobile sync & enrollment APIs remain reachable). Configure via `service_allowed_groups` and/or `service_allowed_user_ids`.
2. **Tier 2 — QR Codes & Badges (`/badges`)**: restrict badge generation & revocation via `qr_allowed_groups` and/or `qr_allowed_user_ids`.
3. **Tier 3 — Administration (`/settings`)**: restrict server settings via `allowed_groups`, `allowed_emails`, and/or `allowed_user_ids` (`oid`/`sub`).
- All allowlists use **multi-line `<textarea>` fields** (1 entry per line; also accepts `,` and `;`) with automatic deduplication and live entry counters.
- **Per-user language isolation**: concurrent SSO users keep independent interface languages stored client-side (`litho_lang_<user_id>`).

---

## 5. At-Rest Encryption & Anti-AI Hardening

- **AES-256-GCM Storage Vault** (`encrypt_at_rest: true`): encrypts stored files (`LENC1`) and secrets (`enc:v1:...` for `oidc.client_secret` and `smtp.password`, strictly write-only in UI). The master key is stored **outside `data/`** (`os.UserConfigDir()/LithothequeServer/vault.key` `0600`) or supplied via `LITHO_DATA_KEY`.
- **Anti-AI & Crawler Protection**: serves `X-Robots-Tag: noindex, nofollow, noai, noimageai` and `/robots.txt` (`Disallow: /`).

---

## 6. Firewall (UFW) Baseline

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 51820/udp
sudo ufw deny 8080/tcp   # when using native :443 or reverse proxy
sudo ufw deny 54329/tcp  # managed PostgreSQL stays loopback-only
sudo ufw enable
```

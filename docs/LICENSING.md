# Commercial Licensing & Activation

**Lithotheque Server** is commercial software developed and distributed by **GeoStratum**. Multi-user field synchronization and enterprise server deployment require an active commercial license.

---

## 1. Editions Overview

- **Personal / Store Editions** (*Microsoft Store*, *Mac App Store*, *Flathub*): designed for **1 single device** (`max_peers = 1`). Server-only enterprise configuration cards and the first-visit admin password modal are automatically hidden.
- **Team & Enterprise Editions** (`.deb`, `.tar.gz`, Windows `.zip`, Docker): multi-user offline server with PostgreSQL 19.0 auto-install, native HTTPS/TLS 1.3, AES-256-GCM storage vault, Argon2id admin security, and OIDC SSO 3-tier RBAC.

| Tier | Concurrent Devices (`max_peers`) | Typical Target Organization | Pricing Model |
| :--- | :--- | :--- | :--- |
| **Team** | Up to **5 devices** | Small geotechnical consultancies, independent exploration geologists | Annual / Perpetual |
| **Base Camp** | Up to **20 devices** | Academic research teams, university field schools | Annual / Perpetual |
| **Promotion** | Up to **50 devices** | University cohorts, large-scale exploration projects | Annual / Perpetual |
| **Site / Enterprise** | **Unlimited devices** | Geological surveys, mining/energy groups, campuses | Annual / Perpetual |

---

## 2. Air-Gapped & Offline Verification Architecture

Lithotheque Server **never contacts external licensing servers** or telemetry endpoints for Team/Enterprise `.key` files. Licensing is verified 100% locally using **digital asymmetric signatures** (Ed25519 / NIST FIPS 204 ML-DSA ready) sealing the organization name, order ID, device quota, and maintenance date.

---

## 3. License Installation

1. Receive your `license.key` file from GeoStratum upon order completion.
2. Deposit the key on the server:
   - **Linux**: `/etc/lithotheque-server/license.key`
   - **Windows**: `C:\ProgramData\Lithotheque Server\license.key`
3. Restart the service (`sudo systemctl restart lithotheque-server` or `Restart-Service LithothequeServer`).
4. The dashboard header reflects your organization name and active peer quota.

---

## 4. Inquiries & Sales

- **Email**: [communication@geostratum.eu](mailto:communication@geostratum.eu)
- **Website**: [https://www.geostratum.eu/en-us/lithotheque/serveur/](https://www.geostratum.eu/en-us/lithotheque/serveur/)

---

## Activation Interface

![License Activation](images/license-activation.webp)

# Lithotheque Server

<p align="center">
  <img src="https://raw.githubusercontent.com/GeoStratum/GeoStratum-logos/main/assets/square/standard/geostratum-logo-1024x1024.png" alt="GeoStratum Logo" width="120" height="120">
</p>

<p align="center">
  <strong>Sovereign, High-Performance Offline Synchronization &amp; Structural Geology Server for Field Expeditions (v3.4.0)</strong>
</p>

<p align="center">
  <a href="#supported-platforms--architectures"><img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20ARM64-f0883e?style=flat-square" alt="Supported Platforms"></a>
  <a href="#quick-start-5-minutes"><img src="https://img.shields.io/badge/Database-PostgreSQL%2019%20%7C%20SQLite%203.55-336791?style=flat-square&logo=postgresql" alt="PostgreSQL 19 & SQLite 3.55"></a>
  <a href="#core-capabilities"><img src="https://img.shields.io/badge/Security-TLS%201.3%20%7C%20OIDC%20SSO%20%7C%20Argon2id-555555?style=flat-square" alt="Security"></a>
  <a href="#core-capabilities"><img src="https://img.shields.io/badge/Network-WireGuard%20P2P-88171a?style=flat-square&logo=wireguard" alt="WireGuard P2P"></a>
  <a href="#export-formats--gis-interoperability"><img src="https://img.shields.io/badge/GIS-GeoPackage%20%7C%20QGIS-589632?style=flat-square&logo=qgis" alt="GIS Interoperability"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GeoStratum%20Commercial-blue?style=flat-square" alt="Commercial License"></a>
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Core Capabilities (v3.4.0)](#-core-capabilities-v340)
- [Enterprise Configuration Console (`/settings`)](#-enterprise-configuration-console-settings)
- [Complete Technical Documentation](#-complete-technical-documentation)
- [Supported Platforms & Architectures](#-supported-platforms--architectures)
- [Quick Start (5 Minutes)](#-quick-start-5-minutes)
- [Export Formats & GIS Interoperability](#-export-formats--gis-interoperability)
- [Release Builds (Local Workstation)](#-release-builds-local-workstation)
- [Accessibility (WCAG 2.2 AA)](#-accessibility-wcag-22-aa)
- [Commercial Licensing & Terms](#️-commercial-licensing--terms)

### Editions & Downloads
- **Team & Enterprise Licensing**: [https://www.geostratum.eu/en-us/lithotheque/serveur/](https://www.geostratum.eu/en-us/lithotheque/serveur/)
- **Personal Edition (1 device, Microsoft Store — 15-day free trial)**: [https://apps.microsoft.com/detail/9NG0MTN8QD4Z](https://apps.microsoft.com/detail/9NG0MTN8QD4Z)

<p>
  <a href="https://get.microsoft.com/installer/download/9NG0MTN8QD4Z?referrer=appbadge" target="_self">
    <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get it from Microsoft" />
  </a>
</p>

---

## 🌍 Overview

**Lithotheque Server** (`lithotheque-server`) is an autonomous, self-hosted edge and enterprise server engineered for geological expeditions, university field geology courses, geotechnical consultancies, and sovereign mining explorations.

Operating directly on an enterprise server, VM, Docker container, Windows host, or headless mini-PC (such as Raspberry Pi 5 or Intel NUC), it centralizes observations, structural measurements (strike, dip, plunge), and high-resolution outcrop photographs from **Lithotheque** mobile clients (Android & iOS) over encrypted WireGuard peer-to-peer links — **with zero cloud dependencies and zero third-party tracking.**

<p align="center">
  <img src="docs/images/dashboard-overview.webp" alt="Lithotheque Server Dashboard & Interactive Map" width="820">
</p>

---

## ⚡ Core Capabilities (v3.4.0)

- **Plug-and-Play PostgreSQL 19.0 & Write Queue**:
  - Automatic PostgreSQL 19.0 download, `scram-sha-256` initialization, and managed loopback startup on Windows & Linux (`auto` mode), with embedded **SQLite 3.55.0** fallback (`modernc.org/sqlite v1.64.0`).
  - Configurable async write queue & worker pool to absorb simultaneous field sync bursts cleanly.
- **CA-Agnostic Native HTTPS (TLS 1.3)**:
  - Built-in **Let's Encrypt (`autocert`)**, **any CA / corporate PKI / AD CS** (`custom`), or **upstream TLS termination** (`off`) behind trusted proxy CIDRs.
  - Direct upload of `.crt`/`.key`, combined PEM bundles, and password-protected **`.pfx`/`.p12` (PKCS#12)** archives, 1-click internal **ECDSA P-384** cert generation, and **zero-downtime TLS hot-reload**.
- **Enterprise Authentication & 3-Tier OIDC SSO**:
  - **Local Admin Password (Argon2id)**: ANSSI 4-class policy (min 12 chars), `HttpOnly`/`SameSite=Strict`/`Secure` 12h sessions, IP rate limiting, SHA-512 single-use 15m SMTP reset tokens (supports optional unauthenticated internal SMTP relay on port 25), and CLI emergency reset (`lithotheque-server --reset-admin-password`).
  - **OpenID Connect (OIDC / PKCE S256)**: Microsoft Entra ID, Keycloak, Google Workspace, Okta, Authentik.
  - **3-Tier RBAC**: separate access rules for **Service Access (`/`)**, **QR Codes & Badges (`/badges`)**, and **Administration (`/settings`)**, with **IdP groups on all 3 tiers** and **multi-line allowlists** (1 entry per line, also accepting `,` and `;`) with live entry counts.
- **Storage Hardening & Anti-AI Protection**:
  - Optional **AES-256-GCM encryption at rest** (`LENC1` / `enc:v1:...`) with master key stored outside `data/` (or via `LITHO_DATA_KEY`).
  - Encrypted-at-rest, **write-only** secrets (`oidc.client_secret`, `smtp.password`).
  - `X-Robots-Tag: noindex, nofollow, noai, noimageai` and `robots.txt` (`Disallow: /`).
- **Asymmetric Device Binding & Master GIS Consolidation**:
  - Hardware-backed ECDSA P-256 pairing (`AndroidKeyStore` / `SecureEnclave.P256`) via long-lived single-use QR codes.
  - Consolidated **GeoPackage (`.gpkg`)**, GeoJSON, CSV, GPX, KML, and full ZIP exports, plus real-time Wulff & Schmidt stereonet projection.
- **Personal vs Enterprise Editions**:
  - Personal/Store builds (`msstore`, `appstore`, `flathub`) automatically hide server-only `/settings` cards and skip the first-visit admin password prompt.

---

## 🛠️ Enterprise Configuration Console (`/settings`)

Available in **43 languages** with RTL support (`ar`, `fa`, `he`, `ur`) and **per-user client-side language isolation** for concurrent SSO sessions:

![Enterprise Settings Overview](docs/screenshots/settings-enterprise-overview.png)

![Enterprise SSO & 3-Tier RBAC](docs/screenshots/settings-sso-rbac.png)

---

## 📚 Complete Technical Documentation

| Document | Description |
| :--- | :--- |
| **[01. Hardware Requirements & Sizing Guide](docs/01_HARDWARE_REQUIREMENTS.md)** | Dimensioning for laptops, Raspberry Pi 5, VMs, PostgreSQL 19 vs SQLite, RAM, and SSD endurance. |
| **[02. Installation & Operations Manual](docs/02_INSTALLATION_AND_OPERATIONS.md)** | Linux (`.deb` / `.tar.gz`), Windows Service (`LithothequeServer`), PostgreSQL 19 auto-install, and `/settings`. |
| **[03. Reverse Proxy, TLS & Hardening Guide](docs/03_REVERSE_PROXY_AND_SECURITY.md)** | Native TLS 1.3 (`.pfx/.p12`, hot-reload), Nginx/Caddy/Cloud proxies, Argon2id, OIDC 3-tier RBAC, and AES-256-GCM vault. |
| **[04. Backup & Disaster Recovery Runbook](docs/04_BACKUP_AND_DISASTER_RECOVERY.md)** | Hot backups for PostgreSQL 19 & SQLite 3.55 WAL, `vault.key` backup, cron automation, and recovery. |
| **[05. Error Codes & Troubleshooting Reference](docs/05_ERROR_CODES_AND_TROUBLESHOOTING.md)** | Error codes (`ERR_LIC_*`, `ERR_WG_*`, `ERR_DB_*`), `/settings` diagnostic probes, SSO & CLI password reset. |
| **[Getting Started & Quick Setup](docs/GETTING_STARTED.md)** | Rapid 5-minute setup guide. |
| **[User Guide & Field GIS Workflows](docs/USER_GUIDE.md)** | Dashboard, stereonet, `/settings` overview, and consolidated GIS exports. |
| **[Licensing & Activation](docs/LICENSING.md)** | Team/Enterprise offline keys vs Personal/Store editions. |

---

## 📦 Supported Platforms & Architectures

| Platform | Arch | Release Package |
| :--- | :--- | :--- |
| **Linux Debian / Ubuntu** | `x86_64` (AMD64) | `lithotheque-server_v3.4.0_amd64.deb` / `lithotheque-server_v3.4.0_linux_amd64.tar.gz` |
| **Linux ARM64** | `aarch64` (ARM64) | `lithotheque-server_v3.4.0_arm64.deb` / `lithotheque-server_v3.4.0_linux_arm64.tar.gz` |
| **Windows Server & Desktop** | `x86_64` (x64) | `lithotheque-server_v3.4.0_windows_amd64.zip` |
| **Windows on ARM** | `ARM64` | `lithotheque-server_v3.4.0_windows_arm64.zip` |
| **Docker Compose** | Multi-Arch | `docker-compose.yml` (`postgres:19-alpine` + `lithotheque-server`) |

Download releases from **[GitHub Releases](https://github.com/GeoStratum/lithotheque-server/releases/latest)**.

---

## 🚀 Quick Start (5 Minutes)

### On Debian / Ubuntu Linux

```bash
sudo dpkg -i lithotheque-server_v3.4.0_amd64.deb
sudo cp license.key /etc/lithotheque-server/license.key
sudo chown -R lithotheque-server:lithotheque-server /etc/lithotheque-server/
sudo systemctl enable --now lithotheque-server
# Open http://127.0.0.1:8080/settings to configure HTTPS, PostgreSQL 19, and SSO
```

### On Windows 10 / 11 / Windows Server

```powershell
New-Item -ItemType Directory -Force -Path "C:\ProgramData\Lithotheque Server"
Copy-Item license.key "C:\ProgramData\Lithotheque Server\license.key"
.\lithotheque-server.exe -config config.json
# Open http://localhost:8080/settings
```

### Via Docker Compose

```bash
docker compose up -d
```

---

## 🗺️ Export Formats & GIS Interoperability

```
Consolidated Exports
├── Master GeoPackage (.gpkg)  -> Consolidated vector layer styled for QGIS
├── GeoJSON (.geojson)         -> Standard vector layer for WebGIS / Mapbox / Leaflet
├── Spreadsheet (.csv)         -> Complete tabular dataset (dips, rock types, notes)
├── GPS Coordinates (.gpx)     -> Waypoints and tracks for Garmin GPS devices
├── Google Earth (.kml)        -> 3D outcrop visualizations with photo pins
└── Field Archive (.zip)       -> Complete offline archive with high-res photos
```

---

## 🖥️ Release Builds (Local Workstation)

All release binaries, Debian packages, Windows archives, and GitHub Releases are **built and published locally from the maintainer's workstation** (no GitHub Actions CI/CD workflows are enabled on this repository).

---

## ♿ Accessibility (WCAG 2.2 AA)

- **Contrast Ratios**: ≥ 4.5:1 for text and ≥ 5:1 for UI status badges.
- **Keyboard Navigation**: High-visibility `:focus-visible` indicators and skip-link support.
- **Multilingual ARIA & RTL**: Localized across **43 languages**, including RTL layout (`ar`, `fa`, `he`, `ur`).

---

## ⚖️ Commercial Licensing & Terms

Lithotheque Server is commercial proprietary software developed by **GeoStratum**.

- **License**: See [LICENSE](LICENSE).
- **Email**: [communication@geostratum.eu](mailto:communication@geostratum.eu)
- **Order & Team Licensing**: [https://www.geostratum.eu/en-us/lithotheque/serveur/](https://www.geostratum.eu/en-us/lithotheque/serveur/)
- **Personal Edition (Microsoft Store, 15-day free trial)**: [https://apps.microsoft.com/detail/9NG0MTN8QD4Z](https://apps.microsoft.com/detail/9NG0MTN8QD4Z)

<p align="center">
  &copy; 2026 GeoStratum. All rights reserved.
</p>

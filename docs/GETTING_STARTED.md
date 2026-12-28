# Getting Started with Lithotheque Server

Welcome to **Lithotheque Server** (`lithotheque-server` v3.4.0). This guide walks field directors, geological survey leaders, and IT administrators through rapid setup in under 5 minutes.

---

## 1. Quick Architecture Concept

```
┌─────────────────────────────────┐        Local Wi-Fi / HTTPS         ┌───────────────────────────────────┐
│   Android / iOS Field Devices   │ ──────────────────────────────────> │        Lithotheque Server         │
│   (Lithotheque Mobile App)      │    WireGuard (51820/UDP) + TLS     │ (VM / Server / Raspberry Pi / PC) │
└─────────────────────────────────┘                                     └─────────────────┬─────────────────┘
                                                                                          │
                                                                                          ▼
                                                                        ┌───────────────────────────────────┐
                                                                        │  PostgreSQL 19 / SQLite 3.55 WAL  │
                                                                        │  GeoPackage, GeoJSON, CSV, KML    │
                                                                        └───────────────────────────────────┘
```

---

## 2. Fast Setup Steps

### 1. Download
Grab the latest `v3.4.0` release for your platform from the [Releases page](https://github.com/GeoStratum/lithotheque-server/releases/latest) (all release archives are built locally from the maintainer's workstation).

### 2. Install
- **Linux (Debian/Ubuntu)**:
  ```bash
  sudo dpkg -i lithotheque-server_v3.4.0_amd64.deb
  ```
- **Windows**:
  Extract `lithotheque-server_v3.4.0_windows_amd64.zip` (or `arm64.zip`) into your chosen directory.

### 3. Place your License Key
Place your `license.key` provided by GeoStratum into:
- **Linux**: `/etc/lithotheque-server/license.key`
- **Windows**: `C:\ProgramData\Lithotheque Server\license.key`

*(Note: Personal/Store editions use built-in single-device licensing and do not require a `.key` file.)*

### 4. Start the Service
- **Linux**:
  ```bash
  sudo systemctl enable --now lithotheque-server
  ```
- **Windows**:
  Run `.\lithotheque-server.exe -config config.json` in PowerShell.

### 5. Configure via `/settings`
Open **`http://localhost:8080/settings`** in your browser (43 languages, 1-click presets):
1. Choose one of the **4 Quick Setup Profiles** (*Local Network*, *Public Domain Auto HTTPS*, *Corporate / Any CA*, or *Cloud / Reverse Proxy*).
2. Leave Database on `auto` to let Lithotheque Server **auto-install & manage PostgreSQL 19.0** (with SQLite 3.55.0 fallback).
3. Protect `/settings` with an **Argon2id password** (12+ chars, 4 classes + SMTP recovery) or **Enterprise OIDC SSO** (3-tier RBAC with IdP groups).

---

## 3. Connecting Field Geologists

1. Open the **Lithotheque** app on Android or iOS.
2. Navigate to **Base Camp Sync**.
3. Tap **Scan QR Code** and point the camera at the QR code on the server's **QR Codes & Badges** tab (`/badges`).
4. Synchronization starts immediately over the encrypted WireGuard link.

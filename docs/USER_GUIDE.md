# Lithotheque Server — Operations & User Guide

This guide covers day-to-day operations, real-time observation management, structural geology calculations, server configuration, and consolidated GIS data exporting with **Lithotheque Server** (`v3.4.0`).

---

## 1. Web Dashboard Interface Overview

The Lithotheque Server interface provides three main workspace tabs:
- **Field Hub & Map (`/`)**: three-panel workspace with Observation Tree, interactive Leaflet map + WMS geological overlays, and real-time Stereonet + Consolidated Exports.
- **QR Codes & Badges Matrix (`/badges`)**: device enrollment QR generation, peer status, and revocation (restricted to authorized QR managers & admins when SSO RBAC is enabled).
- **Server Configuration (`/settings`)**: enterprise configuration console in **43 languages** with RTL support and **per-user client-side language isolation** (two concurrent SSO users can use different languages without conflict).

```
┌─────────────────────────┬───────────────────────────────────────────┬─────────────────────────┐
│     LEFT SIDEBAR        │              CENTER PANEL                 │      RIGHT SIDEBAR      │
│  - Observation Tree     │  - High-Definition Leaflet Map            │  - Dynamic Stereonet    │
│  - Full-Text Search     │  - Structural Strike/Dip T-Symbols        │    (Wulff / Schmidt)    │
│  - Rock Type Filter     │  - GeoStratum / BRGM WMS Overlay          │  - One-Click GIS Export │
│  - Tag Filtering        │  - Outcrop Inspection Popup               │                         │
└─────────────────────────┴───────────────────────────────────────────┴─────────────────────────┘
```

---

## 2. Enterprise Configuration Console (`/settings`)

![Enterprise Settings Overview](screenshots/settings-enterprise-overview.png)

- **Quick Setup Profiles**: 1-click presets for Local Network (HTTP), Public Domain (Let's Encrypt Auto HTTPS), Corporate / Any CA (PEM / `.pfx` / `.p12`), and Cloud / Reverse Proxy.
- **Database Engine & Write Queue**: plug-and-play PostgreSQL 19.0 auto-install or embedded SQLite 3.55.0 WAL, plus tunable async write queue and live telemetry.
- **Built-in Probes**: test TCP/UDP ports, DB connection, data directory write access, TLS certificate/domain, SMTP relay, and OIDC discovery without leaving the browser.

![Enterprise SSO & 3-Tier RBAC](screenshots/settings-sso-rbac.png)

---

## 3. Dynamic Stereographic Net (Stereonet)

- **Schmidt Projection (Lambert Equal-Area)**: default for density contouring and statistical clustering.
- **Wulff Projection (Equal-Angle / Stereographic)**: for angular measurements and true circular representations.
- Updates in real time based on active observation filters.

---

## 4. Master GIS Exports

| Format | Extension | Intended Usage |
| :--- | :--- | :--- |
| **GeoPackage** | `.gpkg` | Master project file ready for **QGIS** or **ArcGIS Pro**. |
| **GeoJSON** | `.geojson` | Vector data for web applications, Python (GeoPandas), and Mapbox. |
| **Spreadsheet** | `.csv` | Tabular data for statistics, Excel, and R. |
| **Garmin GPS** | `.gpx` | Waypoints and tracks for handheld GPS devices. |
| **Google Earth** | `.kml` | 3D outcrop visualizations with photo pins. |
| **Complete Archive** | `.zip` | Full package with original high-res photos, metadata, and SQLite database. |

---

## Field Observation Details & WireGuard Pairing

![Observation Details & ICS Stratigraphy](images/observation-details.webp)

![WireGuard QR Pairing](images/wireguard-qr-pairing.webp)

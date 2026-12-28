# Hardware Sizing & System Requirements Guide

This document outlines supported architectures and details the **minimum** and **recommended** hardware specifications for running **Lithotheque Server** (`v3.4.0`) in continuous (24/7) production environments.

---

## 1. Supported Operating Systems & Architectures

Lithotheque Server is natively compiled without Python, JVM, or Node.js runtime dependencies:

| Operating System | CPU Architecture | Packaging Format | Execution Mode |
| :--- | :--- | :--- | :--- |
| **Linux (Debian 11+, Ubuntu 20.04+, RHEL 9+)** | `x86_64` (AMD64) | `.deb` or `.tar.gz` | Native `systemd` daemon |
| **Linux ARM (Debian, Ubuntu, Raspberry Pi OS 64-bit)** | `aarch64` (ARM64) | `.deb` or `.tar.gz` | Native `systemd` daemon |
| **Windows Server (2019, 2022, 2025) & Windows 10/11** | `x86_64` (x64) | `.zip` (`lithotheque-server.exe`) | Native Windows Service (`LithothequeServer`) |
| **Windows on ARM** | `ARM64` | `.zip` (`lithotheque-server.exe`) | Native Windows Service (`LithothequeServer`) |

---

## 2. Database Engine Sizing: SQLite 3.55 vs PostgreSQL 19.0

- **SQLite 3.55.0 (WAL mode)** — ideal for Personal/Store editions and small teams (1–15 devices), single-file simplicity.
- **PostgreSQL 19.0 (Plug-and-Play auto-install or external cluster)** — recommended for **15 to 500+ concurrent devices**, high-concurrency writes, and enterprise deployments. In `auto` mode, Lithotheque Server downloads, initializes (`scram-sha-256`), and starts PostgreSQL 19.0 on loopback automatically (`127.0.0.1:54329`).

---

## 3. Hardware Profiles: Minimum vs Recommended

### Profile A: Mobile Base Camp Station (Offline Field Expedition)
*1 to 15 field geologists connected via local Wi-Fi router, 4G hotspot, or mesh.*

| Component | Minimum Specification | Recommended Specification |
| :--- | :--- | :--- |
| **CPU** | 2 Cores (x86_64 or ARM64) | 4 Modern Cores (i3/i5, Ryzen 3, Cortex-A76) |
| **RAM** | **1 GB** (SQLite) / **2 GB** (PostgreSQL 19) | **4 GB** RAM |
| **Storage** | 10 GB SSD / eMMC | 32–64 GB NVMe SSD |
| **Network** | Ethernet 100 Mbps or Wi-Fi 802.11n | Wi-Fi 6 + Gigabit Ethernet |

### Profile B: Enterprise Central Server / Regional Headquarters
*50 to 500+ concurrent field devices with PostgreSQL 19.0 and intensive GIS exports.*

| Component | Minimum Specification | Recommended Specification |
| :--- | :--- | :--- |
| **CPU** | 4 vCPU Cores (2.4 GHz+) | 8–16 High-Frequency vCPUs (3.0 GHz+) |
| **RAM** | **4 GB** RAM | **16–32 GB** RAM (PostgreSQL shared buffers + I/O cache) |
| **Storage & I/O** | 100 GB SATA SSD (> 1,000 IOPS) | 500 GB–2 TB NVMe SSD RAID 1 (> 10,000 IOPS) |
| **Network** | 100 Mbps symmetrical | 1 Gbps symmetrical |

---

## 4. Network & Firewall Requirements

| Port | Protocol | Scope | Purpose |
| :--- | :--- | :--- | :--- |
| **`8080/TCP`** | HTTP / REST | Localhost, LAN, or Proxy | Web Dashboard, `/settings`, and REST APIs (or HTTP→HTTPS redirect) |
| **`443/TCP`** | HTTPS (TLS 1.3) | LAN / Public / Proxy | Native HTTPS (`autocert` or `custom`) or external reverse proxy |
| **`80/TCP`** | HTTP | Public (only for `autocert`) | Let's Encrypt ACME challenge verification |
| **`51820/UDP`** | WireGuard | Field LAN / WAN | Encrypted peer-to-peer mobile device synchronization |
| **`54329/TCP`** | PostgreSQL | `127.0.0.1` loopback only | Auto-managed local PostgreSQL 19.0 instance (never exposed externally) |

---

## 5. Storage Sizing & Photo Backup Estimator

$$\text{Estimated Storage} = (\text{Field Days} \times \text{Geologists} \times \text{Observations/Day} \times 3.5 \text{ MB}) \times 1.3$$

*Example: 14-day expedition, 20 geologists, 15 outcrops/day:* $14 \times 20 \times 15 = 4,200$ stations → **≈ 19.1 GB**.

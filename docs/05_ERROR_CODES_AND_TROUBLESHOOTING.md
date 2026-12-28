# Error Codes & Troubleshooting Reference

Reference of error codes, built-in diagnostic probes, and recovery recipes for **Lithotheque Server** (`v3.4.0`).

---

## 1. System Error Code Catalog

### Licensing & Activation (`ERR_LIC_*`)

| Code | Severity | Description | Resolution |
| :--- | :--- | :--- | :--- |
| **`ERR_LIC_NOT_FOUND`** | Critical | `license.key` missing from configured path. | Place a valid `license.key` in `/etc/lithotheque-server/` or `C:\ProgramData\Lithotheque Server\`. |
| **`ERR_LIC_INVALID_SIG`** | Critical | Ed25519 / ML-DSA signature verification failed. | Redownload the untouched `license.key` from GeoStratum. |
| **`ERR_LIC_EXPIRED`** | High | Maintenance or subscription expired. | Contact `communication@geostratum.eu`. |
| **`ERR_LIC_PEER_QUOTA`** | Medium | Active devices exceed licensed `max_peers`. | Upgrade your commercial tier. |

### Networking & WireGuard (`ERR_WG_*`)

| Code | Severity | Description | Resolution |
| :--- | :--- | :--- | :--- |
| **`ERR_WG_PORT_BIND`** | High | `51820/UDP` already in use. | Use **Test UDP Port** in `/settings` or change `wireguard_port`. |
| **`ERR_WG_PEER_HANDSHAKE`** | Medium | Handshake failed after QR scan. | Allow `51820/UDP` in firewall (UFW / Windows Defender). |
| **`ERR_WG_IP_EXHAUSTION`** | High | Subnet `10.42.0.0/24` exhausted. | Restart service to purge stale leases. |

### Database & Storage (`ERR_DB_*`)

| Code | Severity | Description | Resolution |
| :--- | :--- | :--- | :--- |
| **`ERR_DB_LOCKED`** | Medium | SQLite busy timeout under concurrent load. | Switch to **PostgreSQL 19.0** (`auto` mode) and increase `write_queue_size`. |
| **`ERR_DB_DISK_FULL`** | Critical | Insufficient disk space. | Free disk space or prune old exports. |
| **`ERR_DB_CORRUPT`** | Critical | Database corruption detected. | Restore from backup via [04_BACKUP_AND_DISASTER_RECOVERY.md](04_BACKUP_AND_DISASTER_RECOVERY.md). |

---

## 2. Diagnostic Recipes

### Built-In `/settings` Probes
Before digging through logs, use the one-click probes in **`/settings`**:
- **Test TCP Port** / **Test UDP Port**
- **Test Database Connection** (PostgreSQL 19 or SQLite 3.55)
- **Test Directory** (write permission check)
- **Verify Domain / Certificate** (TLS chain & expiry)
- **Test SMTP** (supports unauthenticated internal relay on port 25)
- **Test OIDC Discovery** (fetches `/.well-known/openid-configuration`)

### Locked Out of Admin Password
Run on the server host:
```bash
lithotheque-server -config /etc/lithotheque-server/config.json --reset-admin-password
```

### SSO User Sees `403 Access Denied` or Cannot See `/settings`
1. Copy the user's `ID` (`oid` / `sub`) displayed on the 403 screen.
2. Add it (or better, their **IdP group name/ID**) in **`/settings`** under:
   - **Tier 1** (`service_allowed_groups` / `service_allowed_user_ids`) for `/`.
   - **Tier 2** (`qr_allowed_groups` / `qr_allowed_user_ids`) for `/badges`.
   - **Tier 3** (`allowed_groups` / `allowed_emails` / `allowed_user_ids`) for `/settings`.
3. Ensure your IdP emits the `groups` claim in the `id_token`.

### Managed PostgreSQL 19.0 Does Not Start
- Check port `127.0.0.1:54329` is free (`ss -tulpn | grep 54329` or `netstat -ano`).
- Review logs: `sudo journalctl -u lithotheque-server -n 80 --no-pager`.

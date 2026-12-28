# Backup & Disaster Recovery Runbook

This runbook outlines hot backup and disaster recovery procedures for **Lithotheque Server** (`v3.4.0`), covering both **PostgreSQL 19.0** and **SQLite 3.55.0 (WAL)**.

---

## 1. Storage Architecture Overview

- **Database**:
  - **PostgreSQL 19.0** (managed loopback cluster or external server).
  - **SQLite 3.55.0 WAL** (`lithotheque_server.db`, `-wal`, `-shm` inside `<data_dir>`).
- **Media Storage**: high-resolution outcrop photos inside `<data_dir>/media/`.
- **Encryption Master Key (if `encrypt_at_rest` is enabled)**: stored **outside `data/`** (`os.UserConfigDir()/LithothequeServer/vault.key` or `LITHO_DATA_KEY` env var). **Always back up this key separately** — encrypted files cannot be recovered without it.

> [!CAUTION]
> Never copy a running database file with raw `cp` or `robocopy`. Always use `/api/admin/backup`, `pg_dump`, or SQLite `.backup`.

---

## 2. Live Hot Backup via Web UI / API (Recommended)

Click **Run Hot Backup Now** in **`/settings`**, or call:

```bash
curl -X POST http://127.0.0.1:8080/api/admin/backup \
     -H "Content-Type: application/json" \
     -d '{"target_dir": "/var/backups/lithotheque-server/"}'
```

---

## 3. Automated Database Backup Commands

### PostgreSQL 19.0
```bash
pg_dump -Fc -h 127.0.0.1 -p 54329 -U lithotheque -d lithotheque \
  -f "/var/backups/lithotheque-server/lithotheque_$(date +%Y%m%d_%H%M%S).dump"
```

### SQLite 3.55.0 (WAL)
```bash
sqlite3 /var/lib/lithotheque-server/data/lithotheque_server.db \
  ".backup '/var/backups/lithotheque-server/lithotheque_server_$(date +%Y%m%d_%H%M%S).db'"
```

---

## 4. Automated Daily Cron Script (Linux)

Create `/usr/local/bin/backup-lithotheque-server.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/var/backups/lithotheque-server"
TS=$(date +"%Y%m%d_%H%M%S")
DEST="${BACKUP_DIR}/snapshot_${TS}"
mkdir -p "${DEST}"

# Choose matching engine command:
# pg_dump -Fc -h 127.0.0.1 -p 54329 -U lithotheque -d lithotheque -f "${DEST}/lithotheque.dump"
sqlite3 /var/lib/lithotheque-server/data/lithotheque_server.db ".backup '${DEST}/lithotheque_server.db'"

rsync -a --delete /var/lib/lithotheque-server/data/media/ "${DEST}/media/"
tar -czf "${BACKUP_DIR}/litho_backup_${TS}.tar.gz" -C "${BACKUP_DIR}" "snapshot_${TS}"
rm -rf "${DEST}"
find "${BACKUP_DIR}" -name "litho_backup_*.tar.gz" -mtime +30 -delete
```

```cron
0 2 * * * /usr/local/bin/backup-lithotheque-server.sh >> /var/log/lithotheque-server-backup.log 2>&1
```

---

## 5. Disaster Recovery & Restoration

1. Stop the service: `sudo systemctl stop lithotheque-server` (Windows: `Stop-Service LithothequeServer`).
2. Restore the database (`pg_restore -c -d lithotheque <file>.dump` for PostgreSQL 19, or replace `lithotheque_server.db` for SQLite).
3. Restore `media/` and ensure `vault.key` (or `LITHO_DATA_KEY`) is in place if encryption at rest is enabled.
4. Fix ownership on Linux: `sudo chown -R lithotheque-server:lithotheque-server /var/lib/lithotheque-server/data/`.
5. Start the service and verify `/api/health`.

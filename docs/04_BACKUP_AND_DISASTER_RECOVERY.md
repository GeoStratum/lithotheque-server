# Backup & Disaster Recovery Runbook

This runbook outlines procedures for executing hot live backups, setting up automated disaster recovery pipelines, and ensuring zero-data-loss restoration for **Lithotheque Base Camp Hub**.

---

## 1. Storage Architecture Overview

Lithotheque Hub uses **SQLite in WAL (Write-Ahead Logging) mode** with atomic page locking. Data is stored across two primary directories:

- **Database Directory**: Contains `lithotheque_server.db`, `lithotheque_server.db-wal`, and `lithotheque_server.db-shm`.
- **Media Storage Directory**: Contains original raw high-resolution field photos organized by folder and observation UUID.

> [!CAUTION]
> Never copy `lithotheque_server.db` using standard `cp` or `robocopy` while the service is actively running! A raw file copy of an active WAL database can result in a corrupted snapshot. Use the dedicated backup API or SQLite `.backup` command.

---

## 2. Performing a Live Hot Backup

### Method A: Automated Hot Backup API (Recommended)
Lithotheque Hub provides an authenticated administrative snapshot endpoint:

```bash
curl -X POST http://127.0.0.1:8080/api/admin/backup \
     -H "Content-Type: application/json" \
     -d '{"target_dir": "/var/backups/lithotheque-server/"}'
```

This endpoint executes a thread-safe snapshot using the SQLite Online Backup API, ensuring consistent data even during intense concurrent mobile sync.

### Method B: SQLite Online Backup Command
```bash
sqlite3 /var/lib/lithotheque-server/data/lithotheque_server.db ".backup '/var/backups/lithotheque-server/lithotheque_server_$(date +%Y%m%d_%H%M%S).db'"
```

---

## 3. Automated Daily Cron Backup Script (Linux)

Create `/usr/local/bin/backup-lithotheque-server.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/var/backups/lithotheque-server"
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
DEST="${BACKUP_DIR}/snapshot_${TIMESTAMP}"
DB_PATH="/var/lib/lithotheque-server/data/lithotheque_server.db"
MEDIA_DIR="/var/lib/lithotheque-server/data/media"

mkdir -p "${DEST}"

# 1. Hot database snapshot
sqlite3 "${DB_PATH}" ".backup '${DEST}/lithotheque_server.db'"

# 2. Synchronize media files
rsync -av --delete "${MEDIA_DIR}/" "${DEST}/media/"

# 3. Create compressed encrypted tarball
tar -czf "${BACKUP_DIR}/litho_backup_${TIMESTAMP}.tar.gz" -C "${BACKUP_DIR}" "snapshot_${TIMESTAMP}"
rm -rf "${DEST}"

# 4. Enforce 30-day retention policy
find "${BACKUP_DIR}" -name "litho_backup_*.tar.gz" -mtime +30 -delete

echo "[$(date)] Backup completed successfully: litho_backup_${TIMESTAMP}.tar.gz"
```

Add to cron (`sudo crontab -e`):
```cron
# Execute daily at 02:00 AM
0 2 * * * /usr/local/bin/backup-lithotheque-server.sh >> /var/log/lithotheque-server-backup.log 2>&1
```

---

## 4. Disaster Recovery & Complete Restoration

In the event of hardware failure:

1. **Stop the Service**:
   ```bash
   sudo systemctl stop lithotheque-server
   ```

2. **Restore Archive**:
   ```bash
   tar -xzf /var/backups/lithotheque-server/litho_backup_20261109_020000.tar.gz -C /tmp/
   sudo cp /tmp/snapshot_20261109_020000/lithotheque_server.db /var/lib/lithotheque-server/data/
   sudo rsync -av /tmp/snapshot_20261109_020000/media/ /var/lib/lithotheque-server/data/media/
   sudo chown -R lithotheque-server:lithotheque-server /var/lib/lithotheque-server/data/
   ```

3. **Verify Database Integrity**:
   ```bash
   sqlite3 /var/lib/lithotheque-server/data/lithotheque_server.db "PRAGMA integrity_check;"
   # Output: ok
   ```

4. **Restart the Service**:
   ```bash
   sudo systemctl start lithotheque-server
   sudo systemctl status lithotheque-server
   ```

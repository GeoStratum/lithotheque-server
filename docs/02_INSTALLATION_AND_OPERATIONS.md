# Installation & Operations Manual

This guide provides end-to-end instructions for deploying, operating, and maintaining **Lithotheque Server** (`v3.4.0`) across Debian/Ubuntu Linux and Microsoft Windows environments.

---

## 1. Linux Installation (Debian / Ubuntu)

### Step 1: Package Installation
Download the `.deb` (or `.tar.gz`) package from [GitHub Releases](https://github.com/GeoStratum/lithotheque-server/releases/latest):

```bash
# Intel / AMD 64-bit:
sudo dpkg -i lithotheque-server_v3.4.0_amd64.deb

# ARM64 (Raspberry Pi 4/5, AWS Graviton, Ampere):
sudo dpkg -i lithotheque-server_v3.4.0_arm64.deb
```

The package configures:
- Binary: `/usr/local/bin/lithotheque-server`
- Service user: `lithotheque-server`
- Configuration & license: `/etc/lithotheque-server/`
- Data & exports: `/var/lib/lithotheque-server/data/` and `/var/lib/lithotheque-server/exports/`
- Systemd unit: `/etc/systemd/system/lithotheque-server.service`

### Step 2: License Deployment
```bash
sudo cp license.key /etc/lithotheque-server/license.key
sudo chown -R lithotheque-server:lithotheque-server /etc/lithotheque-server/
sudo chmod 600 /etc/lithotheque-server/license.key
```

### Step 3: Service Management
```bash
sudo systemctl enable --now lithotheque-server
sudo systemctl status lithotheque-server
sudo journalctl -u lithotheque-server -f
```

---

## 2. Microsoft Windows Deployment

### Step 1: Directory Setup (Administrator PowerShell)
```powershell
New-Item -ItemType Directory -Force -Path "C:\Program Files\Lithotheque Server"
New-Item -ItemType Directory -Force -Path "C:\ProgramData\Lithotheque Server\data"
New-Item -ItemType Directory -Force -Path "C:\ProgramData\Lithotheque Server\exports"
```

### Step 2: Binary & License Placement
```powershell
Expand-Archive lithotheque-server_v3.4.0_windows_amd64.zip -DestinationPath "C:\Program Files\Lithotheque Server\" -Force
Copy-Item license.key "C:\ProgramData\Lithotheque Server\license.key"
```

### Step 3: Configuration File (`config.json`)
Create `C:\ProgramData\Lithotheque Server\config.json` (or edit directly from **`/settings`**):

```json
{
  "listen_addr": "0.0.0.0:8080",
  "data_dir": "C:\\ProgramData\\Lithotheque Server\\data",
  "export_dir": "C:\\ProgramData\\Lithotheque Server\\exports",
  "license_path": "C:\\ProgramData\\Lithotheque Server\\license.key",
  "wireguard_port": 51820,
  "database": {
    "driver": "auto",
    "auto_install_postgres": true,
    "write_queue_size": 256,
    "write_workers": 0
  }
}
```

### Step 4: Register as a Windows Service (Session 0)
```powershell
New-Service -Name "LithothequeServer" `
            -BinaryPathName '"C:\Program Files\Lithotheque Server\lithotheque-server.exe" -config "C:\ProgramData\Lithotheque Server\config.json"' `
            -DisplayName "Lithotheque Server" `
            -Description "Lithotheque Sovereign Field Synchronization Service" `
            -StartupType Automatic

Start-Service -Name "LithothequeServer"
Get-Service -Name "LithothequeServer"
```

---

## 3. PostgreSQL 19.0 Auto-Install & Web Configuration (`/settings`)

- On first start with `"driver": "auto"` and `"auto_install_postgres": true` (or via the **Install & Generate PostgreSQL** button in `/settings`), Lithotheque Server automatically downloads **PostgreSQL 19.0**, initializes it with `scram-sha-256`, and runs it on loopback `127.0.0.1:54329`.
- Use **`/settings`** (43 languages, 4 one-click profiles) to configure network ports, domain/HTTPS, write queue tuning, data directory encryption, Argon2id password, SMTP recovery, and Enterprise OIDC SSO.

---

## 4. Emergency CLI Password Reset

If an administrator loses the local Argon2id password and SMTP is not configured, run on the server host:

```bash
lithotheque-server -config /etc/lithotheque-server/config.json --reset-admin-password
```

---

## 5. Operational Health Checks

```bash
curl -s http://127.0.0.1:8080/api/health
curl -s http://127.0.0.1:8080/api/status | jq .
```

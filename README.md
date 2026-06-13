# 🌐 NMS Enterprise System (Network Management System)

Enterprise-grade production-standard **Network Management System (NMS)** with complete front-end and back-end separation and modular architecture. Currently completed:

- ✅ **IPAM Module**: IP Address Management (IPv4/IPv6 dual-stack, root prefix CRUD + L1/L2 subnet split/merge)
- ✅ **System Module**: User & user group permission management, JWT authentication, mandatory password change on first login
- ✅ **Devices Module**: Device inventory management (Site → PoP → Device three-layer structure, roles, vendors, comprehensive operation audit logs)

---

## ✨ Core Features

| Feature | Description |
|---------|-------------|
| 🔐 **JWT Authentication** | Bearer Token protection for all APIs; Access Token validity period customizable by user (default 24 h) |
| 🔒 **Mandatory Password Change on First Login** | Default account `admin/admin`; must be changed immediately after login; dual-layer backend interception |
| 🔄 **Silent Token Refresh** | Automatic token pair exchange 5 minutes before Access Token expiration (Token rotation) for seamless experience |
| 👥 **Fine-grained Permissions** | `admin` group has complete management rights; other groups limited to self-service password change |
| 🛡️ **Strict CIDR Validation** | Go `net/netip` deep interception of non-standard addresses containing host bits |
| ⚡ **O(N) Tree Restructuring** | Single in-memory traversal to restore flat data into Root→L1→L2 nested tree |
| 🧩 **Business Constraints** | Prohibited from deleting L1/L2 subnets independently; generation and restructuring only through Split/Merge |
| 📦 **Secure Cascade Deletion** | Deleting root prefix triggers comprehensive cleanup of all derived subnets within same transaction with row locks |
| 🖧 **Dual-stack IP Management** | Devices support simultaneous IPv4 + IPv6 management addresses; at least one required; global uniqueness constraint |
| 🗂️ **Three-layer Physical Hierarchy** | Site → PoP → Device; PoP name unique within Site (DB composite index); PoP site change cascades updates to all associated devices |
| 📊 **Status Inventory** | Device status enumeration: Active/Offline/Maintenance/Planned; Tag highlighting |
| 📋 **Operation Audit Logs** | All write operations in Devices module auto-recorded; supports pagination by operator/action/resource type and cleanup by retention days |
| 🪵 **Production-grade Logging** | `slog + lumberjack` structured JSON logs with automatic rotation by size/day |
| 🧱 **Modular Prefix** | `ipam_` / `sys_` / `device_` table prefixes safely coexist in unified `nms_db` database |

---

## 📋 Prerequisites (Local Development)

| Dependency | Version | Description |
|------------|---------|-------------|
| **Go** | ≥ 1.22 | Backend compilation; required for local development |
| **Node.js** | ≥ 22 LTS | Frontend compilation; npm included |
| **MySQL** | ≥ 8.0 | Production/development database |
| **Git** | Latest | Code management and push |
| **Nginx** | ≥ 1.18 | Production deployment: frontend static hosting + API reverse proxy |

> 💡 **For releases without local debugging**: Only Git needed; push code to GitHub, Actions automatically compiles.

---

## 📂 Complete Directory Structure

```text
NMS/
├── README.md
├── .github/
│   └── workflows/
│       └── release.yml                # CI: Auto-compile and release on v* tag
│
├── backend/                           # Go backend
│   ├── go.mod / go.sum
│   ├── config.example.yaml            # Config template (copy to config.yaml on deployment)
│   ├── main.go                        # Service entry: config/DB/migration/seed/routes
│   ├── core/
│   │   └── ipam_calc.go               # Pure algorithm: CIDR validation, split, merge
│   ├── models/
│   │   ├── ipam_models.go             # IPAM data models
│   │   ├── device_models.go           # Devices data models (Site/PoP/Role/Vendor/Device/AuditLog)
│   │   └── sys_models.go              # System data models (sys_groups, sys_users)
│   ├── middleware/
│   │   └── auth.go                    # JWT auth middleware + AdminRequired
│   └── controllers/
│       ├── ipam_api.go                # IPAM REST API (JWT protected)
│       ├── device_api.go              # Devices REST API (Sites/PoPs/Roles/Vendors/Devices/Audit)
│       ├── auth_api.go                # Login / password change / current user
│       ├── system_api.go              # User & group CRUD (admin only)
│       └── seed.go                    # Database initialization (idempotent default admin write)
│
└── frontend/                          # React + TypeScript frontend
    ├── package.json
    ├── vite.config.ts
    └── src/
        ├── api/
        │   ├── client.ts              # Shared Axios instance (auto Token + 401 handling)
        │   ├── auth.ts                # Login / password change API
        │   ├── ipam.ts                # IPAM API
        │   ├── device.ts              # Devices API
        │   └── system.ts              # User / group API
        ├── types/
        │   ├── auth.ts                # AuthUser, LoginResp, etc.
        │   ├── ipam.ts                # RootPrefix, SubnetNode, etc.
        │   ├── device.ts              # DeviceSite, DevicePoP, Device, etc.
        │   └── system.ts              # SysUser, SysGroup, etc.
        ├── i18n/
        │   └── translations.ts        # Global EN/ZH bilingual translation keys (Devices module included)
        ├── contexts/
        │   └── AuthContext.tsx        # Global auth state (localStorage persistence)
        ├── components/
        │   └── ChangePasswordModal.tsx
        ├── layouts/
        │   └── MainLayout.tsx         # Sidebar (Devices/System menu) + top bar
        └── pages/
            ├── Login/
            ├── IPAM/
            ├── Devices/
            │   ├── index.tsx                  # 5 tabs container (tab key versioning, forced refresh on switch)
            │   └── components/
            │       ├── TabDeviceList.tsx       # Device list (server-side pagination/filter/CRUD Modal)
            │       ├── TabSites.tsx            # Sites table + embedded PoP management Drawer
            │       ├── TabRoles.tsx            # Roles CRUD
            │       ├── TabVendors.tsx          # Vendors CRUD
            │       └── TabDeviceAuditLog.tsx   # Audit logs (pagination/filter/cleanup)
            └── System/
                ├── User/
                ├── Group/
                └── Settings/                   # Security settings (Tab: protection config / lockout list)
```

---

## 🚀 Production Deployment Guide (Debian 12/13 · Ubuntu 24/26)

### 1. Prepare MySQL Database

```bash
sudo apt update && sudo apt install -y default-mysql-server
sudo systemctl enable --now mysql

sudo mysql <<'EOF'
CREATE DATABASE IF NOT EXISTS nms_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'nms_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON nms_db.* TO 'nms_user'@'localhost';
FLUSH PRIVILEGES;
EOF
```

### 2. Deploy Backend Binary

Download `nms-server` from [GitHub Releases](../../releases), upload to server:

```bash
sudo mkdir -p /opt/nms/backend && cd /opt/nms/backend
sudo chmod +x nms-server

cp config.example.yaml config.yaml
nano config.yaml
```

**Complete `config.yaml` example:**

```yaml
server:
  port: 8080

database:
  host: "127.0.0.1"
  port: 3306
  user: "nms_user"
  password: "StrongPassword123!"   # ← Replace with actual password
  dbname: "nms_db"
  # Connection pool (optional)
  max_open_conns: 25               # Maximum concurrent connections
  max_idle_conns: 10               # Maximum idle connections
  conn_max_lifetime_minutes: 60    # Connection max lifetime (must be less than MySQL wait_timeout)
  conn_max_idle_time_minutes: 10   # Max idle connection retention

jwt:
  # ⚠️ Must replace with random string (at least 32 chars); never expose
  secret: "REPLACE_WITH_RANDOM_SECRET_AT_LEAST_32_CHARS"
  # Refresh Token validity period (days)
  refresh_token_days: 7

# Audit log retention (optional, default 180 days; 0 = permanent)
audit:
  max_age_days: 180

# Logging (entire log block optional; omitting uses defaults below)
log:
  dir: "logs"          # Log directory; supports absolute paths (e.g., /var/log/nms)
  max_age_days: 30     # Keep last N days; 0 = unlimited
  max_backups: 30      # Keep max N old files; 0 = unlimited
  compress: true       # gzip compress history logs
  level: "info"        # debug | info | warn | error
  format: "json"       # json (for ELK/Loki) | text (for direct grep)
  stdout: false        # Also output to stdout (Docker/journald recommended to enable)
  access_log: true     # HTTP access logs; disable if Nginx/LB already collects
```

> **On first start, service automatically creates tables and writes default account `admin/admin` (MustChangePassword=true).**
>
> Logs rotate daily; filename format `nms-server-2026-06-11.log`; historical files auto-compressed to `.log.gz` and cleaned per retention policy.

### 3. Configure systemd Service for Persistence

```bash
sudo tee /etc/systemd/system/nms-backend.service <<'EOF'
[Unit]
Description=NMS Backend Server
After=network.target mysql.service

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/nms/backend
ExecStart=/opt/nms/backend/nms-server
Restart=on-failure
RestartSec=5
StandardOutput=null
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now nms-backend
sudo systemctl status nms-backend
```

### 4. Deploy Frontend + Nginx

```bash
sudo apt install -y nginx
sudo mkdir -p /var/www/nms && cd /var/www/nms
sudo tar -zxvf /path/to/dist.tar.gz
```

**Step A — HTTP Basic Configuration:**

```bash
sudo tee /etc/nginx/sites-available/nms <<'EOF'
server {
    listen 80;
    server_name your_server_ip_or_domain;

    location / {
        root /var/www/nms/dist;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass         http://127.0.0.1:8080;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
EOF

sudo ln -sf /etc/nginx/sites-available/nms /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

**Step B — Upgrade to HTTPS (recommended; production must-have; requires domain bound):**

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

Certbot automatically requests Let's Encrypt certificate, injects SSL config, and adds HTTP → HTTPS redirect. Certificate auto-renews every 90 days (verify with `sudo certbot renew --dry-run`).

---

## 🛠️ Local Development Guide

### Backend

```bash
cd backend
go mod tidy
cp config.example.yaml config.yaml
# Edit config.yaml with local database connection and JWT secret
go run main.go        # Listens on :8080; auto-creates tables + default admin
```

### Frontend

```bash
cd frontend
npm install
npm run dev           # Listens on :5173; /api requests auto-proxied to :8080
```

Visit http://localhost:5173, login with `admin` / `admin`, first login triggers forced password change.

---

## 👤 Users & Permissions

| Role | Default Account | Permissions |
|------|-----------------|-------------|
| **Administrator (admin group)** | `admin` / `admin` | View all content; create/edit/delete all users; reset any user password; manage user groups |
| **Regular User (other groups)** | Created by admin | View IPAM/Devices data; self-service password change only (requires old password) |

**First Login Flow:**
1. Login with `admin` / `admin` → Backend issues Token pair with `must_change_password=true`
2. Frontend detects flag → Shows mandatory password change page (no skip)
3. Enter old password `admin` + new password (≥ 8 chars) → Success
4. Backend issues new Token pair (`must_change_password=false`) → Auto-enter system

**Silent Token Refresh Mechanism:**
- **Access Token** validity: User-customizable (1–720 hours), default **24 hours**
- **Refresh Token** validity: Server-configured (`refresh_token_days`), default **7 days**
- Frontend auto-calls `/auth/refresh` 5 minutes before Access Token expiration, seamlessly exchanges new Token pair (Token rotation)
- Users can adjust Access Token validity in top-right menu → **Session Duration Settings**

**Login Brute-force Protection (configurable in System → Security Settings):**
- Same "username + IP" locked temporarily after reaching failure threshold within statistics window; 429 returned during lockout
- Default: 5 failures in 5-minute window → 15-minute lockout; all parameters admin-adjustable via UI
- Non-existent user vs. wrong password counted equally to prevent enumeration via response diff
- Security Settings page includes **Lockout List**: real-time view of locked "username + IP" and remaining duration, search/single/batch manual unlock support
- Lockout state in-memory: cleared on service restart (no false lock post-restart); multi-instance deployments have independent per-instance counts

---

## 🗂️ API Quick Reference

### Authentication Endpoints (Base: `/api/v1/auth`)

`/login` and `/refresh` require no JWT; others require Bearer Token.

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/login` | Login; returns access_token + refresh_token + expires_at + user |
| `POST` | `/refresh` | Silent token pair exchange via Refresh Token (Token rotation) |
| `GET` | `/me` | Get current user info |
| `POST` | `/change-password` | Self-service password change (requires old password); returns new Token pair |
| `PUT` | `/settings` | Update current user's session token validity (1–720 hours) |

### IPAM Endpoints (Base: `/api/v1/ipam`; all require JWT)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/root-prefixes` | Create root prefix (strict CIDR validation) |
| `GET` | `/root-prefixes` | Get all root prefixes |
| `PUT` | `/root-prefixes/:id` | Update root prefix (Group/Type only) |
| `DELETE` | `/root-prefixes/:id` | Delete root prefix (transactional cascade cleanup of all subnets) |
| `GET` | `/root-prefixes/:id/tree` | Get complete L1→L2 hierarchy tree |
| `POST` | `/split` | Split/re-split subnet |
| `POST` | `/merge` | Merge subnets (2ⁿ validation + Re-parenting) |

### Devices Endpoints (Base: `/api/v1/devices`; all require JWT)

**Devices**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Server-side paginated device query (`?page=&page_size=&hostname=&ip=&ipv6=&status=&site_id=&pop_id=&role_id=&vendor_id=`; sorted by IP numeric value; no-IP devices last); returns `{total, items[...]}` |
| `POST` | `/` | Create device (IPv4/IPv6 at least one; Status default active) |
| `PUT` | `/:id` | Update device (same constraints; duplicate IP/Hostname returns friendly message) |
| `DELETE` | `/:id` | Delete device (hard delete; audit logs retained) |

**Sites**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/sites` | Get all sites (includes `pop_count` field; LEFT JOIN aggregation) |
| `POST` | `/sites` | Create site (name globally unique) |
| `PUT` | `/sites/:id` | Update site (duplicate name returns friendly message) |
| `DELETE` | `/sites/:id` | Delete site (rejected if site has PoPs; PoP count returned) |

**PoP Nodes**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/pops` | Get all PoPs (optional `?site_id=N` filter) |
| `POST` | `/pops` | Create PoP (name unique within Site; composite index protection) |
| `PUT` | `/pops/:id` | Update PoP (site change cascades to all associated device site_ids) |
| `DELETE` | `/pops/:id` | Delete PoP (associated device pop_ids set NULL; devices retained) |

**Roles**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/roles` | Get all roles |
| `POST` | `/roles` | Create role (name globally unique) |
| `PUT` | `/roles/:id` | Update role |
| `DELETE` | `/roles/:id` | Delete role (associated device role_ids set NULL) |

**Vendors**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/vendors` | Get all vendors |
| `POST` | `/vendors` | Create vendor (name globally unique) |
| `PUT` | `/vendors/:id` | Update vendor |
| `DELETE` | `/vendors/:id` | Delete vendor (associated device vendor_ids set NULL) |

**Audit Logs**

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/audit-logs` | Paginated audit log query (`?page=&page_size=&username=&action=&resource_type=`) |
| `DELETE` | `/audit-logs` | Clean logs (`?days=N`; retain last N days; minimum 1 day) |

### System Endpoints (Base: `/api/v1/system`; all require JWT + admin)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/users` | User list |
| `POST` | `/users` | Create user (initial password + first-login mandatory change) |
| `PUT` | `/users/:id` | Modify user group / reset password |
| `DELETE` | `/users/:id` | Delete user (cannot delete last admin) |
| `GET` | `/groups` | User group list |
| `POST` | `/groups` | Create user group |
| `PUT` | `/groups/:id` | Modify group (name/permissions) |
| `DELETE` | `/groups/:id` | Delete group (rejected if group has users) |
| `GET` | `/settings/security` | Read login security config (brute-force thresholds) |
| `PUT` | `/settings/security` | Update login security config (toggle/failure count/window/lockout duration) |
| `GET` | `/security/lockouts` | Lockout list; server-side paginated (`?page=&page_size=&q=`; q fuzzy-matches username/IP); returns `{total, items, page, page_size}` |
| `POST` | `/security/lockouts/unlock` | Manual unlock (`{keys: [...]}`; single/batch support) |

### Health Check

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/health` | Liveness + database connectivity check (no auth); returns 503 `{"status":"degraded"}` on DB failure |

---

## 🧩 Modular Architecture

All modules share `nms_db` database; namespace isolation via **table prefixes**:

| Module | Prefix | Data Tables | Status |
|--------|--------|-------------|--------|
| **IPAM** | `ipam_` | `ipam_root_prefixes`, `ipam_subnets`, `ipam_groups`, `ipam_types`, `ipam_vrfs`, `ipam_audit_logs` | ✅ Complete |
| **System** | `sys_` | `sys_groups`, `sys_users`, `sys_refresh_tokens`, `sys_settings` | ✅ Complete |
| **Devices** | `device_` | `device_sites`, `device_pops`, `device_roles`, `device_vendors`, `devices`, `device_audit_logs` | ✅ Complete |
| Network Topology | `topo_` | — | 🔜 Planned |

### Devices Module Data Relationships

```
DeviceSite (Site)
  └── DevicePoP (PoP node; composite unique index site_id+name)
        └── Device (Device; IPv4/IPv6 management address, Status, Role, Vendor)
```

- **Delete Site**: Must clear all PoPs under site first; rejected if PoPs exist (PoP count returned)
- **Delete PoP**: Associated device `pop_id` set NULL; device itself retained
- **PoP Site Migration**: Changing PoP `site_id` cascades `site_id` update to all associated devices within same transaction
- **Delete Role/Vendor**: Associated device foreign keys set NULL; device itself retained

---

## 📄 License

MIT License © 2026

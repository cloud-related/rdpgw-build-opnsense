# Technical Specification: `os-rdpgw` (OPNsense RD Gateway Plugin)

## 1. Executive Summary & Goal
Build a native OPNsense plugin (`os-rdpgw`) bundling the open-source Go-based Remote Desktop Gateway (`bolkedebruin/rdpgw`) for FreeBSD (`amd64`).
The plugin enables Managed Service Providers (MSPs) to expose internal Windows Terminal Servers behind OPNsense HA (CARP) clusters securely without exposing native RDP ports (`TCP/UDP 3389`) to the public internet.

### Core Objectives
1. **Zero Direct Windows Stack Exposure:** Terminate RDP-over-HTTPS (`TCP 443`) directly on the firewall; forward only authenticated sessions internally to `TCP 3389`.
2. **Direct CARP VIP Binding (Zero HAProxy Dependency) & Optional Proxy Mode:** Bind `rdpgw` directly to a WAN CARP VIP on `TCP 443` using a Wildcard/SAN TLS certificate from the OPNsense Trust Store (default), while still supporting `127.0.0.1:9443` for optional reverse-proxy/SNI setups.
3. **Native OPNsense HA & Lifecycle Integration:** Full XMLRPC sync support (`config.xml`), CARP VIP state handling (`MASTER` / `BACKUP`), native OPNsense Trust Store (`certref`) integration with automatic reload on ACME renewal, and FreeBSD `rc.d` + `configd` service management.
4. **Zero AD-Join / Zero CGO Overhead:** Compile `rdpgw` as a static FreeBSD binary (`CGO_ENABLED=0`) supporting OIDC, Header-Auth, and Kerberos without Samba/Winbind dependencies.

---

## 2. System Architecture & Data Flow

```text
[Internet / Windows RDP Client]
       │  HTTPS (TCP 443, TLS SNI: customerX.rdp.msp.tld)
       ▼
[OPNsense WAN CARP VIP :443]
       │  (Direct bind via FreeBSD mac_portacl / unprivileged _rdpgw user)
       ▼
[rdpgw Daemon (FreeBSD userland, _rdpgw:_rdpgw)]
       │  1. Terminates TLS (using OPNsense Trust Store certref)
       │  2. Performs Pre-Authentication (OIDC / Header / Kerberos)
       │  3. Validates target host against Server.Hosts allowlist
       ▼
[Internal Customer VLAN / WireGuard / IPsec]
       │  Native RDP (TCP 3389 ONLY)
       ▼
[Windows Terminal Server]
```

---

## 3. Repository & Packaging Structure

The project produces two clean FreeBSD packages (or a monorepo building both):
1. **FreeBSD Binary Package (`rdpgw`):** Statically compiled Go binary (`CGO_ENABLED=0`) + default sample config + `rc.d` script.
2. **OPNsense Plugin Package (`os-rdpgw`):** Standard OPNsense MVC/Phalcon plugin structure.

```text
os-rdpgw/
├── Makefile                          # OPNsense plugin build & packaging rules
├── pkg-descr
├── AGENTS.md                         # Coding standards & guardrails for AI agents
├── spec.md                           # This specification
└── src/
    ├── etc/
    │   ├── inc/plugins.inc.d/
    │   │   └── rdpgw.inc             # Service registration, CARP & XMLRPC sync hooks, ACME reload
    │   └── rc.d/
    │       └── rdpgw                 # FreeBSD rc.d service script (daemon + portacl wrapper)
    └── opnsense/
        ├── mvc/app/
        │   ├── controllers/OPNsense/Rdpgw/
        │   │   ├── IndexController.php
        │   │   └── Api/
        │   │       ├── SettingsController.php
        │   │       └── ServiceController.php
        │   ├── models/OPNsense/Rdpgw/
        │   │   ├── Rdpgw.xml         # Data model & validation rules
        │   │   ├── Rdpgw.php         # Secret auto-generation & custom validation
        │   │   ├── ACL/ACL.xml
        │   │   └── Menu/Menu.xml
        │   └── views/OPNsense/Rdpgw/
        │       └── index.volt        # WebUI (General, Auth, Allowed Hosts Grid)
        ├── scripts/OPNsense/Rdpgw/
        │   ├── setup.sh              # Permissions, directories, cert export trigger
        │   └── generate_certs.php    # Exports certref PEM/Key from config.xml
        └── service/
            ├── conf/actions.d/
            │   └── actions_rdpgw.conf
            └── templates/OPNsense/Rdpgw/
                ├── +TARGETS
                ├── rdpgw.yaml        # Jinja2 template generating /usr/local/etc/rdpgw/rdpgw.yaml
                └── rc.conf.d         # Generates /etc/rc.conf.d/rdpgw
```

---

## 4. Component Specifications

### 4.1 FreeBSD Binary Build (`rdpgw`)
- **Upstream Source:** `https://github.com` (pinned to latest stable release tag, e.g. `v3.2.0`).
- **Build Command:**
  ```sh
  CGO_ENABLED=0 GOOS=freebsd GOARCH=amd64 go build -ldflags="-s -w" -o rdpgw ./cmd/rdpgw
  ```
- **Target Path:** `/usr/local/sbin/rdpgw`
- **Runtime User:** Dedicated unprivileged system user/group `_rdpgw:_rdpgw`.
- **Directories:**
  - Config & Certs: `/usr/local/etc/rdpgw/` (`0750`, owned by `root:_rdpgw`)
  - Runtime / PID: `/var/run/rdpgw/` (`0755`, owned by `_rdpgw:_rdpgw`)

### 4.2 FreeBSD `rc.d` Service (`/usr/local/etc/rc.d/rdpgw`)
- Must use FreeBSD's `/usr/sbin/daemon` wrapper because `rdpgw` runs in foreground and logs to stdout/stderr.
- **Unprivileged Low-Port Binding (`Port 443`):**
  - When `listen_port < 1024` (default `443` on WAN CARP VIP), `rdpgw_precmd()` ensures FreeBSD allows `_rdpgw` to bind TCP port 443 without running the Go binary as `root` (via `mac_portacl` rule for `_rdpgw`'s UID on `tcp:443` or `net.inet.ip.portrange.reservedhigh`).
- **Daemon Execution:**
  - Runs as `_rdpgw`, redirects stdout/stderr to syslog (`daemon -f -T rdpgw -p /var/run/rdpgw/rdpgw.pid -u _rdpgw ...`).
  - Supports `start`, `stop`, `restart`, `status`, `configtest`.

### 4.3 Configuration Generation (`configd` & Templates)
- **`actions_rdpgw.conf`:**
  - `start`, `stop`, `restart`, `status` -> `/usr/local/etc/rc.d/rdpgw <cmd>`
  - `reconfigure` -> Runs `template reload OPNsense/Rdpgw` + `generate_certs.php` + `setup.sh` + `restart`.
- **`generate_certs.php`:**
  - Reads `certref` from `OPNsense->Rdpgw->general->certref`.
  - Extracts X.509 certificate chain (including intermediate CA chain) and private key from OPNsense's `<cert>` store.
  - Writes `/usr/local/etc/rdpgw/cert.pem` (`0640`, `root:_rdpgw`) and `/usr/local/etc/rdpgw/key.pem` (`0640`, `root:_rdpgw`).
  - **ACME Hook Integration:** Register certificate renewal hooks in `plugins.inc.d/rdpgw.inc` so ACME renewals automatically re-export certs and restart `rdpgw` on both Master and Backup nodes.

### 4.4 Data Model (`Rdpgw.xml`) & `rdpgw.yaml` Mapping

#### Section 1: `general`

| Field | Type | Default | Description / Mapping to `rdpgw.yaml` |
| :--- | :--- | :--- | :--- |
| `enabled` | BooleanField | `0` | Enables/disables `rdpgw` service |
| `listen_address` | NetworkField | `0.0.0.0` | Bind IP (`Server.ListenAddress`, e.g., WAN CARP VIP or `127.0.0.1`) |
| `listen_port` | PortField | `443` | Bind Port (`Server.Port`) |
| `gateway_address` | HostnameField | *(required)* | External FQDN (`Server.GatewayAddress`, e.g., `rdp.customer.tld` or `*.rdp.msp.tld`) |
| `certref` | CertificateField | *(required)* | Wildcard/SAN TLS Certificate from OPNsense Trust Store (`Server.CertFile` / `KeyFile`) |
| `session_key` | TextField | *(auto-gen)* | 64-char hex secret (`Server.SessionKey`), auto-generated once on first save so HA nodes share the exact same key via XMLRPC |
| `hmac_key` | TextField | *(auto-gen)* | 64-char hex secret (`Server.HMACKey`), auto-generated once for HA session continuity |
| `enable_udp` | BooleanField | `0` | Disabled by default (`Server.EnableUDP: false`) for clean single-port TCP-443 operation |
| `host_selection` | OptionField | `signed` | `any`, `signed`, `unsigned` (`Server.HostSelection`) |
| `websocket_enabled`| BooleanField | `1` | `Server.Websocket: true` (recommended for modern Windows App / `mstsc`) |

#### Section 2: `auth`

| Field | Type | Default | Description / Mapping |
| :--- | :--- | :--- | :--- |
| `auth_mode` | OptionField | `oidc` | Supported modes: `oidc`, `header`, `kerberos` |
| `oidc_provider_url`| UrlField | `""` | `OpenId.ProviderUrl` (e.g., Authentik / Keycloak / Entra ID issuer URL) |
| `oidc_client_id` | TextField | `""` | `OpenId.ClientId` |
| `oidc_client_secret`| TextField | `""` | `OpenId.ClientSecret` |
| `header_user_field`| TextField | `X-Forwarded-User` | `Header.UserHeader` (when behind an optional auth-proxy) |
| `trusted_proxies` | NetworkField (CSV)| `127.0.0.1` | `Server.TrustedProxies` |

#### Section 3: `hosts` (ArrayField / Bootgrid in WebUI)
Defines the strict allowlist of internal targets (`Server.Hosts` in `rdpgw.yaml`) so authenticated users cannot pivot to unauthorized internal IPs.

| Field | Type | Description |
| :--- | :--- | :--- |
| `enabled` | BooleanField | Enable/disable entry |
| `target` | TextField | Allowed IP, CIDR, or FQDN/wildcard (e.g., `10.20.1.10`, `ts01.customer.local`) |
| `description` | TextField | Admin note (e.g., "Terminal Server 01") |

---

## 5. High Availability (CARP & XMLRPC) Requirements

### 5.1 XMLRPC Configuration & Service Sync (`plugins.inc.d/rdpgw.inc`)
- Implement `rdpgw_xmlrpc_sync()` returning:
  - `'id' => 'rdpgw'`
  - `'section' => 'OPNsense.Rdpgw'` (syncs the entire `<OPNsense><Rdpgw>` node from `config.xml` to the backup node)
  - `'description' => gettext('RD Gateway')`
  - `'services' => ['rdpgw']` (triggers `reconfigure` on the backup node automatically after XMLRPC sync so `rdpgw.yaml` and PEM certificates are regenerated locally on the backup node)
- Implement `rdpgw_configure()` (`plugins_configure('rdpgw', ...)`):
  - Hook into bootup, XMLRPC sync, CARP events, and ACME certificate renewal to re-export certificates (`generate_certs.php`) and reload/restart `rdpgw`.

### 5.2 CARP VIP & Failover Modes
The plugin must support both deployment patterns cleanly:
1. **Direct CARP VIP Binding (Default / Zero HAProxy):**
   - `listen_address` is set to the WAN CARP VIP (`Port 443`).

# AGENTS.md – Coding Standards & Guardrails for `os-rdpgw`

Follow these strict rules when implementing `spec.md` for OPNsense (FreeBSD / Phalcon MVC / Volt / configd).

## 1. OPNsense MVC & XML Model Rules
- **Base Classes:**
  - Models MUST extend `OPNsense\Base\BaseModel`.
  - API Controllers MUST extend `OPNsense\Base\ApiMutableModelControllerBase` (for settings) and `OPNsense\Base\ApiMutableServiceControllerBase` (for service lifecycle).
  - UI Controller (`IndexController`) MUST extend `OPNsense\Base\IndexController`.
- **Field Types in `Rdpgw.xml`:**
  - Use `CertificateField` for `certref` (do NOT use `TextField`).
  - Use `NetworkField` with `<NetMaskAllowed>N</NetMaskAllowed>` for `listen_address` so single IPs and CARP VIPs validate properly.
  - Use `ArrayField` with a UUID-keyed child container (`host`) for the `Server.Hosts` allowlist grid so the standard OPNsense `bootgrid` UI helper works out of the box.
- **Auto-Generated Secrets (`session_key`, `hmac_key`):**
  - Implement `performValidation()` in `Rdpgw.php` (or pre-save hook in `SettingsController.php`): if `session_key` or `hmac_key` is empty, generate a 64-character hex string (`bin2hex(random_bytes(32))`) and persist it into the model BEFORE saving to `config.xml`. This ensures both Master and Backup nodes receive identical keys via XMLRPC sync.

## 2. Configd & Template Engine Rules
- **Template Targets (`+TARGETS`):**
  - Map `rdpgw.yaml` -> `/usr/local/etc/rdpgw/rdpgw.yaml`
  - Map `rc.conf.d` -> `/etc/rc.conf.d/rdpgw`
- **Jinja2 Syntax (`rdpgw.yaml`):**
  - Always check `{% if helpers.exists('OPNsense.Rdpgw.general') %}` before accessing nested nodes so fresh installs without saved settings do not throw template rendering exceptions.
  - Quote all string values (especially secrets, paths, and hostnames) in `rdpgw.yaml` to prevent YAML syntax errors on special characters.
- **`actions_rdpgw.conf`:**
  - Every action MUST specify `type:script` or `type:script_output` and `message:...`.
  - The `reconfigure` action MUST execute sequentially:
    1. `/usr/local/opnsense/scripts/OPNsense/Rdpgw/generate_certs.php`
    2. `/usr/local/opnsense/scripts/OPNsense/Rdpgw/setup.sh`
    3. `/usr/local/etc/rc.d/rdpgw restart` (only if `rdpgw_enable="YES"`).

## 3. FreeBSD `rc.d` & Unprivileged Port 443 Binding
- **User & Permissions:**
  - Daemon runs as `_rdpgw:_rdpgw`.
  - `/usr/local/etc/rdpgw/rdpgw.yaml` and `/usr/local/etc/rdpgw/key.pem` MUST be `chown root:_rdpgw` and `chmod 0640`.
- **Binding to Port 443 without Root:**
  - When `listen_port < 1024` (e.g., `443` directly on a WAN CARP VIP without HAProxy), `rdpgw_precmd()` in `/usr/local/etc/rc.d/rdpgw` must ensure FreeBSD permits `_rdpgw` to bind low ports (e.g., loading `mac_portacl` and setting `security.mac.portacl.rules=uid:<UID>:tcp:443` or adjusting `net.inet.ip.portrange.reservedhigh`).
- **Daemonization:**
  - Use `/usr/sbin/daemon -f -T rdpgw -p /var/run/rdpgw/rdpgw.pid -u _rdpgw /usr/local/sbin/rdpgw -c /usr/local/etc/rdpgw/rdpgw.yaml`.

## 4. High Availability (CARP & XMLRPC) Rules
- **`plugins.inc.d/rdpgw.inc`:**
  - `rdpgw_xmlrpc_sync()` MUST register `section => 'OPNsense.Rdpgw'` and `services => ['rdpgw']`.
  - `rdpgw_configure()` MUST hook `bootup` and `newwanip` / `carp` events (`'rdpgw' => ['rdpgw_configure_do']`).
  - If `listen_address` is a CARP VIP on the firewall, `rdpgw_services()` MUST populate the `'vip'` metadata key so OPNsense manages service state cleanly on `MASTER` / `BACKUP` transitions.
  - Register a certificate renewal hook so ACME certificate renewals automatically re-run `generate_certs.php` and restart `rdpgw`.

## 5. Go Cross-Compilation (`rdpgw` Binary)
- Compile strictly with `CGO_ENABLED=0 GOOS=freebsd GOARCH=amd64`.
- Exclude Linux-only PAM/Winbind build tags if applicable; verify only `oidc`, `header`, and `kerberos` auth providers are compiled.
- Ensure `Server.EnableUDP` defaults to `false` so only `TCP 443` is required on WAN.

## 6. Verification Before Finishing
Before marking any task complete, verify:
1. Valid XML syntax in `Rdpgw.xml`, `Menu.xml`, and `ACL.xml` (`xmllint --noout`).
2. Valid PHP syntax across all controllers, models, and scripts (`php -l`).
3. No hardcoded IPs, paths outside `/usr/local/...`, or Linux-specific commands (`systemctl`, `ip addr`, `useradd` instead of FreeBSD `pw useradd`).

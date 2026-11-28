<div align="center">
  <h1>Table of Contents</h1>
</div>

* [Migration Strategy Overview](#migration-strategy-overview)
* [Phase 1: Foundation & Core Build](#phase-1-foundation--core-build)
* [Phase 2: Non-Production Cutover](#phase-2-non-production-cutover)
* [Phase 3: Pre-Production Validation](#phase-3-pre-production-validation)
* [Phase 4: Production Cutover & Decommission](#phase-4-production-cutover--decommission)
* [Rollback & Recovery Procedure](#rollback--recovery-procedure)

---
## Migration Strategy Overview

```text
Phase 1: Foundation & Core Build
│
├── Deploy New SUSE Manager 5
├── Configure SCC Registration
├── Configure Repositories
└── Validate Core Services

Phase 2: Non-Production Cutover
│
├── Migrate Non-Production Servers
├── Validate Patching
├── Validate Salt Communication
└── Verify Package Deployment

Phase 3: Pre-Production Validation
│
├── Migrate Pre-Production Servers
├── Perform Functional Testing
└── Validate Monitoring

Phase 4: Production Cutover & Decommission
│
├── Migrate Production Servers
├── Execute Final Validation
└── Decommission Legacy Platform
```

                     +----------------------+
                     | SUSE Customer Center |
                     |        (SCC)         |
                     +----------+-----------+
                                |
                                |
                         Repository Sync
                                |
              +-----------------v------------------+
              |          SUSE Manager 5            |
              |         (Containerized)            |
              |                                    |
              | PostgreSQL 16 | Salt Master        |
              | Taskomatic    | Repository Sync    |
              +-----------------+------------------+
                                |
                +---------------+---------------+
                |                               |
        Non-Production                    Pre-Production
           Servers                           Servers
                |                               |
                +---------------+---------------+
                                |
                         Production Servers

---

## Phase 1: Foundation & Core Build
### 1.1 Deploy New SUSE Manager 5

#### A. Host OS Preparation & DNS Verification (SL Micro Host)
Ensure forward (`A`) and reverse (`PTR`) DNS records are configured before running the deployment.

```bash

# hostnamectl set-hostname ://example.com                                --> Set the fully qualified domain name (FQDN)
# echo "<SUMA5_IP_ADDRESS> ://example.com suma5" >> /etc/hosts           --> Ensure /etc/hosts resolves the FQDN to the routable IP (NOT 127.0.0.1)

# host ://example.com                                                    --> Verify forward and reverse DNS resolution
# dig -x <SUMA5_IP_ADDRESS> +short
```
#### B. Configure Host Firewall Rules
```bash
[ Permit HTTP, HTTPS, and Salt Master, ZeroMQ ports (4505, 4506) ]
# firewall-cmd --permanent --add-service=http
# firewall-cmd --permanent --add-service=https
# firewall-cmd --permanent --add-port=4505/tcp
# firewall-cmd --permanent --add-port=4506/tcp
# firewall-cmd --reload
# firewall-cmd --list-all
```
#### C. Configure SCC Registration (Host OS & Extension)
```bash
# SUSEConnect -r <SCC_HOST_REG_CODE> -e <ADMIN_EMAIL>                    --> Register SL Micro host OS with SUSE Customer Center (SCC)
# SUSEConnect -p SUSE-Manager-Server/5.0/x86_64 -r <SCC_SUMA5_REG_CODE>  --> Register the SUSE Manager 5 Server extension (use 5.1/x86_64 for MLM 5.1+)
# SUSEConnect --status-text                                              --> Verify active registration status
# transactional-update dup                                               --> Apply transactional host OS updates and reboot
# reboot
```

#### D. Install Container Tooling & Provision Persistent Storage
Attach dedicated block devices (e.g., `/dev/sdb` for package repositories and `/dev/sdc` for PostgreSQL 16) prior to running storage setup.

```bash
# transactional-update pkg install mgradm mgrctl podman uyuni-storage-setup-server      --> Install mgradm, mgrctl, podman, and storage utilities
# reboot

# mgr-storage-server /dev/sdb /dev/sdc                                                  --> Format and mount dedicated XFS volumes under /var/lib/containers/storage/volumes
# df -h /var/lib/containers/storage/volumes                                             --> Verify persistent volume mounts (var-spacewalk and var-pgsql)
# lsblk
```
#### E. Deploy Containerized SUMA 5 Server
```bash
# mgradm install podman ://example.com                                    --> Deploy SUMA 5 container stack (prompts interactively for Web UI admin password, CA password, and email)
```
---
### 1.2 Configure Repositories & Activation Keys

#### A. Configure Organization Credentials & Sync Products
1. Log in to `https://://example.com` as `admin`.
2. Navigate to **Admin $\rightarrow$ Setup Wizard $\rightarrow$ Organization Credentials** and enter your **SCC Mirror Credentials**.
3. Navigate to **Admin $\rightarrow$ Setup Wizard $\rightarrow$ Products**, select required base OS products (e.g., SLES 15 SP6) along with their **SUSE Manager Client Tools** child channels, and click **Add Products**.

#### B. Monitor & Verify Repository Synchronization
```bash
# mgrctl exec -it -- spacewalk-common-channels -l                         --> List available channels inside the container
# mgrctl exec -it -- tail -f /var/log/rhn/reposync/*.log                  --> Monitor active repository sync logs in real time
# mgrctl exec -it -- spacewalk-repo-sync -c <CHANNEL_LABEL>               --> Manually trigger synchronization for a specific channel if needed
```
#### C. Create Environment Activation Keys & Bootstrap Scripts
1. In the SUMA 5 Web UI, go to **Systems $\rightarrow$ Activation Keys $\rightarrow$ Create Key**:
   * **Non-Production Key:** `1-nonprod-sles15` (Base Channel: SLES 15 SP6 + Client Tools; Contact Method: **Salt**)
   * **Pre-Production Key:** `1-preprod-sles15` (Base Channel: CLM Pre-Prod Project + Client Tools; Contact Method: **Salt**)
   * **Production Key:** `1-prod-sles15` (Base Channel: CLM Prod Project + Client Tools; Contact Method: **Salt**)
2. Generate environment-specific bootstrap scripts on the **SUMA 5 Server**:

```bash
(Generate Non-Prod bootstrap script)
# mgrctl exec -it -- mgr-bootstrap --activation-keys=1-nonprod-sles15 --script=bootstrap-nonprod.sh --hostname=://example.com

(Generate Pre-Prod bootstrap script)
# mgrctl exec -it -- mgr-bootstrap --activation-keys=1-preprod-sles15 --script=bootstrap-preprod.sh --hostname=://example.com

(Generate Prod bootstrap script)
# mgrctl exec -it -- mgr-bootstrap --activation-keys=1-prod-sles15  --script=bootstrap-prod.sh  --hostname=://example.com

# ls -lh /var/lib/containers/storage/volumes/srv-www/_data/htdocs/pub/bootstrap/        --> Verify scripts are published under the web root
```
---

### 1.3 Validate Core Services
Run the following checks on the **SUMA 5 Host** before migrating any managed nodes:

```bash

# mgradm status                                                                          --> Check container health and systemd unit status
# podman ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
# systemctl status uyuni-server.service --no-pager

# mgrctl exec -it -- spacewalk-service status                                            --> Verify internal services (PostgreSQL, Tomcat, Taskomatic, Salt Master, Squid)

# mgrctl exec -it -- su - postgres -c "psql -d susemanager -c 'SELECT version();'"       --> Verify PostgreSQL 16 database connectivity inside the container
```

> **Phase 1 Exit Gate:** All core container services are active, PostgreSQL 16 is reachable, and base + Client Tools repositories are 100% synchronized.

---

## Phase 2: Non-Production Cutover

### 2.1 Migrate Non-Production Servers
#### Step A: Backup & Purge Legacy SUMA 4 Configuration (Run on Non-Prod Node)
```bash
1. Stop legacy Salt Minion service
# systemctl stop venv-salt-minion salt-minion 2>/dev/null

2. Create a local rollback backup of SUMA 4 minion config, PKI keys, and repos
BACKUP_DIR="/root/suma4_rollback_$(date +%F)"
# mkdir -p "$BACKUP_DIR"
# cp -rp /etc/venv-salt-minion "$BACKUP_DIR/" 2>/dev/null
# cp -rp /etc/zypp/repos.d/susemanager* "$BACKUP_DIR/" 2>/dev/null
# cp -p /usr/share/pki/trust/anchors/RHN-ORG-TRUSTED-SSL-CERT "$BACKUP_DIR/" 2>/dev/null

3. Purge legacy SUMA 4 master pointers, PKI keys, and repository files
# rm -rf /etc/venv-salt-minion/minion.d/*
# rm -rf /etc/venv-salt-minion/pki/minion/*
# rm -rf /etc/zypp/repos.d/susemanager*
# rm -f /usr/share/pki/trust/anchors/RHN-ORG-TRUSTED-SSL-CERT
# update-ca-certificates
```
#### Step B: Bootstrap & Register to SUMA 5 (Run on Non-Prod Node)
```bash
Download and execute the Non-Prod bootstrap script from SUMA 5
# curl -Sks https://://example.com/pub/bootstrap/bootstrap-nonprod.sh -o /tmp/bootstrap-nonprod.sh
# chmod +x /tmp/bootstrap-nonprod.sh
# bash /tmp/bootstrap-nonprod.sh

Verify minion service is running and pointing to SUMA 5
# systemctl status venv-salt-minion --no-pager
# grep -rn "master:" /etc/venv-salt-minion/
```

---

### 2.2 Validate Salt Communication
Run from the **SUMA 5 Server**:

```bash
List unaccepted/accepted minion keys
# mgrctl exec -it -- salt-key -L

Accept the minion key (if auto-accept is not enabled)
# mgrctl exec -it -- salt-key -a '<NONPROD_NODE_FQDN>' -y

Validate bidirectional Salt ZeroMQ communication
# mgrctl exec -it -- salt '<NONPROD_NODE_FQDN>' test.ping
# mgrctl exec -it -- salt '<NONPROD_NODE_FQDN>' grains.item osfullname osrelease fqdn
```
---

### 2.3 Validate Patching & Verify Package Deployment

#### Step A: Verify Repository Resolution (Run on Non-Prod Node)
```bash
Clean old metadata, refresh SUMA 5 channels, and confirm all URLs point to ://example.com
# zypper clean --all
# zypper refresh
# zypper lr -u | grep ://example.com

List applicable security and recommended patches
# zypper list-patches
```

#### Step B: Verify Remote Package Deployment & Patch Execution (Run from SUMA 5 Server)
```bash
Trigger a hardware and package profile refresh via Salt
# mgrctl exec -it -- salt '<NONPROD_NODE_FQDN>' saltutil.sync_all
# mgrctl exec -it -- salt '<NONPROD_NODE_FQDN>' pkg.refresh_db

Deploy a non-disruptive test package from SUMA 5 to validate repository & GPG trust
# mgrctl exec -it -- salt '<NONPROD_NODE_FQDN>' pkg.install tree


Verify the package installed cleanly on the managed node
# mgrctl exec -it -- salt '<NONPROD_NODE_FQDN>' pkg.version tree
```
#### Step C: Web UI Verification
* Navigate to **Systems -> [Non-Prod Node]** and confirm **System Status** is green, **Last Check-in** is current, and **Software -> Patches** accurately lists available errata.

> **Phase 2 Exit Gate:** Non-Production nodes communicate over Salt (`test.ping: True`), resolve repositories exclusively from `suma5.<DOMIAN NAME>`, and successfully complete package/patch deployments.

---

## Phase 3: Pre-Production Validation

### 3.1 Migrate Pre-Production Servers
Execute the backup, purge, and bootstrap procedure on each **Pre-Production** node using `bootstrap-preprod.sh`:

```bash
1. Stop legacy Salt Minion service
# systemctl stop venv-salt-minion salt-minion 2>/dev/null

2. Backup SUMA 4 config, PKI keys, and repos for rollback readiness
BACKUP_DIR="/root/suma4_rollback_$(date +%F)"
# mkdir -p "$BACKUP_DIR"
# cp -rp /etc/venv-salt-minion "$BACKUP_DIR/" 2>/dev/null
# cp -rp /etc/zypp/repos.d/susemanager* "$BACKUP_DIR/" 2>/dev/null
# cp -p /usr/share/pki/trust/anchors/RHN-ORG-TRUSTED-SSL-CERT "$BACKUP_DIR/" 2>/dev/null

3. Purge legacy SUMA 4 files and update CA trust store
# rm -rf /etc/venv-salt-minion/minion.d/*
# rm -rf /etc/venv-salt-minion/pki/minion/*
# rm -rf /etc/zypp/repos.d/susemanager*
# rm -f /usr/share/pki/trust/anchors/RHN-ORG-TRUSTED-SSL-CERT
# update-ca-certificates

4. Bootstrap to SUMA 5 Pre-Production environment
# curl -Sks https://suma5.example.com/pub/bootstrap/bootstrap-preprod.sh -o /tmp/bootstrap-preprod.sh
# chmod +x /tmp/bootstrap-preprod.sh
# bash /tmp/bootstrap-preprod.sh
```
### 3.2 Perform Functional Testing

Run configuration management, Content Lifecycle Management (CLM), and patching validation tests before approving Production cutover:
```bash
1. Accept minion key on SUMA 5 Server (if auto-accept is disabled)
# mgrctl exec -it -- salt-key -a '<PREPROD_NODE_FQDN>' -y
# mgrctl exec -it -- salt '<PREPROD_NODE_FQDN>' test.ping

2. Verify Salt Highstate / Configuration Channel dry-run execution
# mgrctl exec -it -- salt '<PREPROD_NODE_FQDN>' state.apply test=True

3. Verify remote command execution and system uptime reporting
# mgrctl exec -it -- salt '<PREPROD_NODE_FQDN>' status.uptime

4. Verify repository channel assignment matches the Pre-Prod CLM environment
# mgrctl exec -it -- salt '<PREPROD_NODE_FQDN>' cmd.run "zypper lr -u"

```


### 3.3 Validate Monitoring

Confirm that migrating system management from SUMA 4 to SUMA 5 causes no disruption to infrastructure or application monitoring:
```bash
1. Verify monitoring exporter/agent services remain active on the Pre-Prod node
# systemctl status node_exporter 2>/dev/null || systemctl status zabbix-agent* 2>/dev/null

2. Confirm no port conflicts exist between venv-salt-minion and monitoring agents
# ss -tulpn | grep -E '4505|4506|9100'

3. Check venv-salt-minion logs for any connection errors or resource spikes
# journalctl -u venv-salt-minion --since "15 minutes ago" --no-pager
```
• Content Lifecycle Management (CLM) Promotion Validation:
* In the SUMA 5 Web UI, go to Content Lifecycle -> Projects, build a new version, and promote it from Dev/Non-Prod -> Pre-Prod.
* Verify the Pre-Prod node detects the newly promoted errata/patches (zypper lp).
* Schedule a Patch Apply + Reboot action from the SUMA 5 Web UI and confirm the node reboots cleanly and checks back in

> **Phase 3 Exit Gate:** Pre-Production nodes pass CLM patch promotion testing, Salt state execution, and external monitoring checks with zero regressions.

## Phase 4: Production Cutover & Decommission

Perform Step 2 or 3 similaryly to all Production waves.
### 4.1 
### 4.2 

### 4.3 Decommission Legacy Platform

#### Step A: Remove Migrated System Profiles from SUMA 4
Once all nodes are verified healthy on SUMA 5 and the final burn-in period closes, remove stale system profiles from SUMA 4:
```bash
On Legacy SUMA 4 Server: List remaining registered systems
# spacecmd -s ://example.com -- system_list

Delete an individual migrated system profile
# spacecmd -s ://example.com -- system_delete -y <NODE_FQDN>

(Optional) Bulk delete verified systems from a file
while read -r host; do
  spacecmd -s ://example.com -- system_delete -y "$host"
done < migrated_hosts.txt
```

#### Step B: De-register & Decommission Legacy SUMA 4 Server

* Verify 0 systems remain in SUMA 4 Web UI -> Systems -> All.
* Stop legacy services and de-register from SUSE Customer Center (SCC) to release the SUMA 4 server entitlement:
```bash
On Legacy SUMA 4 Server
# spacewalk-service stop
# SUSEConnect --de-register
# SUSEConnect --cleanup
```
* Archive final database and configuration backups for compliance retention, remove DNS A/PTR records for ://example.com, and power off/decommission the legacy host.



## Rollback & Recovery Procedure

If a migrated node experiences critical issues during Phases 2–4 before SUMA 4 is decommissioned, execute the following rollback procedure on the affected managed node to restore SUMA 4 management:

```bash
1. Stop SUMA 5 Salt Minion service
# systemctl stop venv-salt-minion

2. Remove SUMA 5 master configuration, minion PKI keys, and certificates
# rm -rf /etc/venv-salt-minion/minion.d/*
# rm -rf /etc/venv-salt-minion/pki/minion/*
# rm -rf /etc/zypp/repos.d/susemanager*
# rm -f /usr/share/pki/trust/anchors/RHN-ORG-TRUSTED-SSL-CERT

3. Restore backed-up SUMA 4 files from the pre-migration backup directory
BACKUP_DIR=$(ls -td /root/suma4_rollback_* | head -1)
# cp -rp "$BACKUP_DIR/venv-salt-minion/"* /etc/venv-salt-minion/
# cp -rp "$BACKUP_DIR/susemanager"* /etc/zypp/repos.d/ 2>/dev/null
# cp -p "$BACKUP_DIR/RHN-ORG-TRUSTED-SSL-CERT" /usr/share/pki/trust/anchors/

4. Rebuild CA trust store and restart legacy Salt Minion
# update-ca-certificates
# systemctl start venv-salt-minion
# systemctl status venv-salt-minion --no-pager
```


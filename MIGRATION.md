<div align="center">
  <h1>Table of Contents</h1>
</div>

* [Migration Strategy Overview](#-migration-strategy-overview)
* [Prerequisites & Placeholders](#-prerequisites--placeholders)
* [Phase 1: Foundation & Core Build](#phase-1-foundation--core-build)
* [Phase 2: Non-Production Cutover](#phase-2-non-production-cutover)
* [Phase 3: Pre-Production Validation](#phase-3-pre-production-validation)
* [Phase 4: Production Cutover & Decommission](#phase-4-production-cutover--decommission)
* [Emergency Node Rollback Procedure](#emergency-node-rollback-procedure)

---
## 🏗️ Migration Strategy Overview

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

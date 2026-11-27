<div align="center">
  <h1>SUMA-4-to-SUMA-5-Migration</h1>
</div>

A comprehensive guide for building a new SUSE Manager 5 environment and performing a phased migration of Linux servers from an existing SUSE Manager 4 infrastructure.
This repository provides deployment architecture, installation procedures, migration workflows, troubleshooting guides, validation checkpoints, and best practices for migrating managed systems to SUSE Manager 5.

| | |
|---|---|
| **Level** | L3 — Engineer |
| **Role** | OS infra Admin building the observability platform |
| **Scope** | `SUMA` — SUMA 5.0, SLES 15 SP6 / SP7 |
| **Reference**| [INSTALLATION_GUIDE.md](https://github.com/BhagyeshPV/monitoring-nagios-core/blob/main/INSTALLATION_GUIDE.md) |

---

## 📌 Business Problem
The existing SUSE Manager 4.x environment was approaching end-of-life support and direct in-place upgrades introduced significant technical risks, compatibility challenges, database migration concerns, and potential service disruption. Operational risk due to the fundamental architectural shift from traditional RPM-based services on SLES to a containerized deployment running on **SUSE Linux Micro (SL Micro)** via Podman. 
To ensure a stable and secure patch management platform, bets option is to deploy a new SUSE Manager 5 (SUMA 5) infrastructure and gradually migrate managed systems from the legacy SUMA 4 environment.

Many organisations running SUSE Manager 4 environments face challenges when planning an upgrade to SUSE Manager 5 due to:

- Version compatibility considerations
- Infrastructure lifecycle requirements
- Repository and channel migration complexities
- Risk associated with large-scale in-place upgrades
- Service availability requirements during transition

A controlled migration strategy involving the deployment of a new SUSE Manager 5 environment and phased client onboarding provides a lower-risk approach for platform modernisatio

---

🎯 Objectives
- Deploy a new SUSE Manager 5 server
- Configure repositories and software channels
- Connect to SUSE Customer Center (SCC)
- Migrate managed Linux systems in phases
- Validate patching and package deployment functionality
- Verify Salt communication and remote execution (Standardize all managed nodes onto the Salt bundle (`venv-salt-minion`))
- Decommission legacy SUSE Manager infrastructure
- Establish a scalable Linux systems management platform
- Establish repeatable CLI runbooks and troubleshooting playbooks for future lifecycle operations

---

🚀 Project Highlights
- SUSE Manager 5 Installation
- PostgreSQL Configuration
- Salt Integration
- SCC Registration
- Repository Synchronisation
- Linux Client Registration
- Patch Management Validation
- System Migration Workflow
- Troubleshooting Guide
- Migration Rollback Considerations
- Legacy SUSE Manager Cleanup

---

## 🛠️ Supported Distributions

### Container Host OS (SUMA 5 Server)
* **SUSE Linux Micro (SL Micro):** 5.5 (for SUMA 5.0) / 6.1 (for SUMA 5.1+)
* **SUSE Linux Enterprise Server (SLES):** 15 SP6 / SP7

### Managed Client Distributions

| OS Family | Supported Versions |
| :--- | :--- |
| **SUSE** | SLES 12 SP5, SLES 15 SP4–SP7, SLES for SAP, SLE Micro 5.x / 6.x, openSUSE Leap 15.x |
| **RHEL & Derivatives** | RHEL 7, 8, 9; SUSE Liberty Linux 7, 8, 9; Rocky Linux 8, 9; AlmaLinux 8, 9; Oracle Linux 7, 8, 9 |
| **Debian / Ubuntu** | Ubuntu 20.04, 22.04, 24.04 LTS; Debian 11, 12 |
| **CENTOS** | 7, 8, 9 |

---

## 🏗️ Migration Strategy & Architecture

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
```text
                        +---------------------+
                        |  SUSE Customer      |
                        |      Center         |
                        +----------+----------+
                                   |
                                   |
                        Repository Sync
                                   |
                     +-------------v-------------+
                     |      SUSE Manager 5       |
                     |      (Master Server)      |
                     +-------------+-------------+
                                   |
                  +----------------+----------------+
                  |                                 |
        Salt Communication                 Package Deployment
                  |                                 |
          +-------+------+               +----------+----------+
          |              |               |                     |
   Non-Prod Servers   Pre-Prod      Linux Servers       Virtual Machines
      (Phase-1)       (Phase-2)
```
---

## 🛠️ Supported Hardware Requirements

| Component | Minimum Requirement | Recommended Specification | Technical Notes |
| :--- | :--- | :--- | :--- |
| **Architecture** | x86-64, ARM64, ppc64le, s390x | x86-64 (64-bit) | Dedicated CPU cores |
| **CPU** | 4 dedicated cores | 8+ dedicated cores | Scales with concurrent Salt jobs |
| **RAM** | 16 GB | 32 GB – 64 GB | Required for PostgreSQL & Java heap |
| **Root Disk (`/`)** | 40 GB | 50 GB+ | Host OS & container images |
| **Repository Storage** | 150 GB (`/var/lib/containers/storage/volumes`) | 500 GB – 1 TB+ (NVMe/SSD, XFS) | ~50 GB per SUSE product; ~360 GB per RHEL product |
| **Database Storage** | 50 GB (`.../volumes/var-pgsql`) | 100 GB+ (Dedicated fast SSD) | Local storage required (remote DB unsupported) |
| **Swap Space** | 8 GB | 8 GB – 12 GB (Swap file) | Required on SL Micro |

---

## ⚠️ <sub>Professional Disclaimer</sub>
<sub><i>This repository presents a sanitized and independently documented SUSE Manager migration and Linux systems management project created for portfolio, learning, and demonstration purposes.</i></sub>
<sub><i>All hostnames, domain names, IP addresses, activation keys, registration details, organisational references, infrastructure layouts, and configuration data have been anonymized, modified, or replaced with sample values.</i></sub>
<sub><i>The content demonstrates industry-standard SUSE Manager deployment, client migration, patch management, repository synchronization, and operational procedures without exposing any confidential or production-specific information.</i></sub>
<sub><i>No proprietary information, confidential customer data, or intellectual property has been disclosed..</i></sub>

---


## 👤 Author
**Bhagyesh Prakash Vanarse**  
Senior Infrastructure Consultant | Linux Lead | DevOps  
🔗 [LinkedIn] - https://www.linkedin.com/in/bhagyeshv-devopslinux/

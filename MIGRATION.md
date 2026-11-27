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

## 🔑 Prerequisites & Placeholders

Before executing the commands in this runbook, replace the following placeholders with values matching your environment:

| Placeholder | Description | Example |
| :--- | :--- | :--- |
| `<SUMA5_FQDN>` | Fully Qualified Domain Name of the new SUMA 5 server | `://example.com` |
| `<SUMA4_FQDN>` | Fully Qualified Domain Name of the legacy SUMA 4 server | `://example.com` |
| `<SUMA5_IP_ADDRESS>` | Routable IPv4 address of the new SUMA 5 host | `192.0.2.50` |
| `<SCC_HOST_REG_CODE>` | SUSE Customer Center registration code for SL Micro | `<YOUR_HOST_CODE>` |
| `<SCC_SUMA5_REG_CODE>` | SUSE Customer Center registration code for SUMA 5 | `<YOUR_SUMA5_CODE>` |
| `<ADMIN_EMAIL>` | Administrator email for SCC and certificate generation | `admin@example.com` |
| `<NODE_FQDN>` | FQDN of the target managed Linux node | `://example.com` |

---

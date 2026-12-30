# BankDesk Digital Forensics and Security Monitoring Lab

A controlled digital-forensics learning environment built around a fictional internal banking application. The lab brings together application audit data, MySQL, network segmentation, firewall controls and a Kali Linux investigation workstation.

> **Status: In progress.** This repository documents the environment and investigation workflow as it develops. It is not a production banking system and does not contain real customer information.

## Objectives
- Understand how application and database activity can support a forensic investigation.
- Examine structured JSON Lines audit records and relational data.
- Observe network boundaries and firewall policy in a segmented virtual lab.
- Preserve a reproducible record of commands, actions, findings and evidence.

## Lab architecture
| Component | Role | Recorded configuration |
|---|---|---|
| pfSense | Firewall and network segmentation | WAN: DHCP; LAN: `192.168.56.2`; BANK_DMZ: `192.168.20.1` |
| Ubuntu Server | Application and database host | `192.168.20.10` |
| Kali Linux | Forensic and security testing workstation | Dedicated lab VM |
| BankDesk | Fictional employee banking application | Synthetic records only |
| MySQL | Application data store | MySQL 8.4.13; database `bankdesk` |

## Technology
- Ubuntu Server, Kali Linux and pfSense 2.9.2
- MySQL 8.4.13
- Gunicorn, Nginx and systemd
- JSONL audit records and SQL data
- VirtualBox-based isolated lab networking

## Investigation workflow
1. Record the lab topology and confirm network reachability.
2. Verify firewall policy and required application/database connectivity.
3. Identify relevant application audit records and database tables.
4. Preserve source data and record collection context before analysis.
5. Correlate relevant events across application and database records.
6. Document observations, limitations and conclusions with supporting evidence.

## Repository structure
```text
.
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── INVESTIGATION-LOG.md
│   └── EVIDENCE-CHECKLIST.md
└── evidence/
    └── README.md
```

## Current validation notes
The server and firewall network configuration has been recorded. Initial connectivity checks failed before a firewall rule adjustment; subsequent ping and TCP checks succeeded. The forensic investigation is still being documented, so no final incident conclusion is claimed here.

## Evidence policy
Screenshots, sanitized logs, hashes and command output should be added only after they are captured and checked. Never commit credentials, private keys, real customer information, database dumps containing personal data, or unredacted secrets.

## Reproducibility
This repository currently provides the lab record and investigation structure. Application source, sanitized configuration examples and reproducible setup instructions will be added after review of the original project files.

## Disclaimer
All activity is confined to an authorized, fictional, isolated learning environment. This project is for education and defensive forensic practice.
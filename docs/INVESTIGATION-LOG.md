# Investigation Log

> Working document. Add entries in chronological order. Preserve exact commands and distinguish observed output from interpretation.

## Environment setup
- Firewall: pfSense 2.9.2-RELEASE.
- Application/database server: Ubuntu Server at `192.168.20.10`.
- Firewall interfaces recorded: WAN DHCP, LAN `192.168.56.2`, BANK_DMZ `192.168.20.1`.
- Database: MySQL 8.4.13, `bankdesk`.

## Connectivity checks
- Initial ping and TCP connectivity tests from the test workstation to the server failed.
- Firewall policy was reviewed and adjusted for the required lab traffic.
- Subsequent ping and TCP connectivity checks succeeded.

**Interpretation:** the change restored the tested connectivity path. Record the exact rule and port details from the original pfSense configuration before treating this as a complete network validation.

## Forensic analysis
Status: in progress. Add evidence collection steps, timestamps, file hashes, audit events examined, database queries, correlations and limitations here. Do not invent findings or conclusions.
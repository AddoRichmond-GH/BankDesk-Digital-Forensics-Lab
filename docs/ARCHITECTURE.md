# BankDesk Lab Architecture

## Purpose
BankDesk is a fictional employee banking application used to study digital evidence and security monitoring. It uses synthetic data and is not connected to a real financial institution.

## Network layout
- pfSense WAN: DHCP address on the upstream lab network (`192.168.0.156` was recorded during the lab session).
- pfSense LAN: `192.168.56.2`.
- BANK_DMZ interface: `192.168.20.1`.
- Ubuntu application server: `192.168.20.10`.
- Kali: investigation workstation on the lab network.

The server was moved to the dedicated DMZ network after initial connectivity testing. Firewall rules were then adjusted to permit the required test traffic. Keep a record of each rule's source, destination, protocol, port and purpose.

## Application and data components
The application environment includes a Flask application factory, Gunicorn, Nginx and systemd. MySQL 8.4.13 hosts the `bankdesk` database on the server. Application activity is also recorded in JSON Lines audit data.

The project notes describe role-based application accounts and synthetic customers, accounts and transactions. Do not publish seeded passwords or production-like credentials.

## Evidence boundaries
The current repository records architecture and known configuration. It does not yet publish application source code, raw audit data or a completed forensic conclusion. Add sanitized evidence only after validating it against the original lab.
# CloudLab 01 — Secure Linux Web Server Deployment

## Project Overview

This project demonstrates the deployment, configuration, security hardening and troubleshooting of a Linux web server in a local virtualised environment, simulating foundational cloud infrastructure concepts.

## Project Objectives

- Deploy and administer a Linux server.
- Install and configure an Apache web server.
- Establish remote access using SSH.
- Implement SSH key-based authentication.
- Disable password-based SSH authentication.
- Configure firewall rules using UFW.
- Implement NAT port forwarding.
- Troubleshoot network and service connectivity.

## Technologies Used

- Kali Linux
- Oracle VirtualBox
- Apache HTTP Server
- OpenSSH
- UFW Firewall
- Windows PowerShell
- ED25519 SSH Keys
- TCP/IP Networking

## Infrastructure Configuration

- Host Operating System: Windows
- Guest Operating System: Kali Linux
- Network Mode: NAT
- Server Private IP: 10.0.2.15/24
- SSH Host Port: 2222
- SSH Guest Port: 22
- HTTP Host Port: 8080
- HTTP Guest Port: 80
- Website: cloudlab.local

## Security Implementation

- Configured SSH public-key authentication.
- Disabled SSH password authentication.
- Disabled direct root SSH login.
- Secured private SSH key permissions.
- Enabled UFW firewall.
- Allowed inbound TCP traffic on ports 22 and 80.
- Configured default deny incoming and allow outgoing firewall policies.
- Backed up SSH configuration before making changes.

## Troubleshooting Experience

During implementation, I encountered several technical challenges:

- SSH configuration syntax errors.
- SSH authentication failures.
- Incorrect port usage.
- HTTP connection reset errors.
- VirtualBox network connectivity issues.

I recovered the SSH configuration using a backup, validated configuration syntax, inspected listening ports, verified firewall rules and performed connectivity tests.

## Testing and Verification

- Internal HTTP connectivity: Passed.
- Windows-to-Linux HTTP connectivity: Passed.
- HTTP response: 200 OK.
- SSH public-key authentication: Passed.
- SSH password authentication rejection: Passed.
- Firewall activation: Passed.

## Skills Demonstrated

- Linux System Administration
- Network Troubleshooting
- Server Deployment
- Infrastructure Security
- SSH Administration
- Firewall Management
- Virtualisation
- Configuration Backup and Recovery
- Technical Documentation

## Future Improvements

- Deploy equivalent infrastructure on AWS EC2.
- Implement HTTPS using TLS certificates.
- Automate server administration using Bash.
- Introduce infrastructure monitoring.
- Implement Infrastructure as Code using Terraform.

## Project Status

Technical implementation completed successfully on 2 December 2026.

## Author

Tinashe Obrain Goto

Aspiring Cloud Engineer

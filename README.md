# Linux Server Deployment & Remote Administration

**Personal cybersecurity / IT infrastructure home lab** | **December 2026**

## Overview

Deployed an Ubuntu Server 26.04.1 LTS virtual machine on a Fedora Linux laptop using Virtual Machine Manager and QEMU/KVM. Configured virtual storage and networking, applied software updates, enabled OpenSSH, and successfully connected to the server from the host operating system.

This is a personal learning project demonstrating foundational Linux, networking, virtualisation, and system administration skills.

## Architecture

```mermaid
flowchart TD
  H["Dell laptop<br/>Fedora Linux host<br/>SSH client"]
  V["QEMU/KVM via Virtual Machine Manager<br/>Isolated virtual network"]
  G["Ubuntu Server guest<br/>LVM-backed virtual disk<br/>OpenSSH server"]
  H --> V
  V -->|"SSH over TCP 22"| G
```

[Detailed architecture](diagrams/architecture.md)

## Technology

| Area | Technology |
|---|---|
| Host operating system | Fedora Linux |
| Virtualisation | QEMU/KVM, Virtual Machine Manager |
| Guest operating system | Ubuntu Server 26.04.1 LTS |
| Virtual disk | 30 GB |
| Storage | ext4, LVM |
| Package management | APT |
| Remote access | OpenSSH |
| Networking | Private virtual network (address redacted) |

## Implementation and results

1. Created an Ubuntu virtual machine using a Server ISO. The OS selection profile in Virtual Machine Manager was a compatible earlier Ubuntu version; the installed guest reported Ubuntu Server 26.04.1 LTS.
2. Selected guided storage on a virtual disk, created ext4 filesystem partitions, and enabled LVM.
3. Configured a local administrator account and hostname, then verified package repository connectivity.
4. Updated packages through APT.
5. Installed OpenSSH and confirmed the service was **active (running)**, listening on TCP port 22.
6. Connected from the Fedora host to the Ubuntu guest by SSH and confirmed the guest's welcome banner and interactive shell.
7. Documented the first connection attempt closing unexpectedly; a retry succeeded. No unsupported root cause is claimed.

## Verification

- APT update/upgrade output observed, with a later login banner reporting zero immediately available updates.
- `ssh.service` showed **active (running)**.
- An SSH login from Fedora reached the Ubuntu guest and opened an interactive shell.

These results were captured during the project. **Hostnames, account names, private IP addresses, fingerprints, and authentication prompts are intentionally omitted from public documentation.**

## Example commands (sanitised)

```bash
sudo apt update
sudo apt upgrade -y
sudo systemctl status ssh
hostname -I
ssh <VM_USER>@<VM_PRIVATE_IP>
```

Replace placeholders locally; do not commit real host credentials or network identifiers.

## Documentation

- [Implementation and troubleshooting](docs/implementation.md)
- [Security, evidence and sanitisation](docs/security-and-evidence.md)
- [Network architecture](diagrams/architecture.md)

## Project 02 — Security hardening

The initial server deployment was followed by a second documented home lab project covering recovery snapshot registration, UFW firewall configuration, SSH key-only authentication, and security log review.

- **[Read Project 02: Ubuntu Server Security Hardening](security-hardening/README.md)**
- [Evidence index and public-sharing guidance](security-hardening/EVIDENCE.md)

### Verified hardening milestones

- [x] Register a VM snapshot in libvirt (restore not tested)
- [x] Enable and verify UFW firewall while preserving SSH access
- [x] Generate and install an Ed25519 public SSH key
- [x] Verify public-key-only login
- [x] Disable password-based SSH and verify rejection
- [x] Review SSH authentication logs

### Future improvements

- [ ] Test VM snapshot restoration and make an independent backup
- [ ] Back up the private SSH key securely
- [ ] Add continuous monitoring and examine automatic security updates
- [ ] Set a predictable DHCP reservation or guest address

## Scope

This repository documents a **personal lab**, not production operation or employment experience. Proposed hardening tasks are not presented as completed.

> **Public-safe version:** Sensitive identifiers, passwords, secrets, tokens, private-key material, and SSH host fingerprints have been excluded from the published text. Original terminal screenshots should only be added after redaction.

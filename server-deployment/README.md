# Project 01 — Linux Server Deployment & Remote Administration

**Personal IT infrastructure / cybersecurity home lab** · **December 2026**

## Project overview

Deployed Ubuntu Server 26.04.1 LTS as a virtual machine on a Fedora Linux laptop using QEMU/KVM and Virtual Machine Manager. Configured a virtual disk with LVM, installed system updates, enabled OpenSSH, and verified remote access from the Fedora host.

This project focuses on **server deployment and remote administration**. Security hardening is documented separately in [Project 02 — Ubuntu Server Security Hardening](../security-hardening/README.md).

## Architecture

```mermaid
flowchart TD
  H["Dell laptop<br/>Fedora Linux host<br/>SSH client"]
  V["QEMU/KVM with Virtual Machine Manager<br/>Private virtual network"]
  G["Ubuntu Server 26.04.1 LTS<br/>LVM-backed virtual disk<br/>OpenSSH server"]
  H --> V
  V -->|"SSH / TCP 22"| G
```

[View the detailed network architecture](diagrams/architecture.md)

## Technologies and configuration

| Area | Implementation |
|---|---|
| Host operating system | Fedora Linux |
| Virtualisation | QEMU/KVM and Virtual Machine Manager |
| Guest system | Ubuntu Server 26.04.1 LTS |
| Virtual disk | 30 GB |
| Filesystem and storage | ext4 and LVM |
| Package management | APT |
| Remote administration | OpenSSH |
| Network | Private virtual network, exact address omitted |

## Implementation

1. Created a new VM using an Ubuntu Server ISO and a compatible OS profile.
2. Used guided storage on the **virtual** disk with ext4 partitions and LVM.
3. Configured a guest account, hostname, mirror and network connectivity.
4. Deferred optional Ubuntu Pro activation and optional featured snaps.
5. Applied system package updates.
6. Verified OpenSSH was enabled and **active (running)** on TCP 22.
7. Connected from the Fedora host and obtained a working Ubuntu shell.

## Verification evidence

- The Ubuntu Server guest booted and displayed its login banner.
- Package updates were processed; a later login banner showed zero immediately applicable updates.
- `ssh.service` reported **active (running)** and listening on TCP 22.
- An SSH connection from Fedora opened an interactive guest session.
- An initial SSH attempt closed unexpectedly; retry succeeded. No unsupported cause is attributed to the first closure.

## Example commands

```bash
sudo apt update
sudo apt upgrade -y
sudo systemctl status ssh
ssh <VM_USER>@<VM_PRIVATE_IP>
```

Use placeholders for all personal usernames, hostnames and addresses when publishing evidence.

## Project files

- [Detailed implementation and troubleshooting](docs/implementation.md)
- [Evidence and sanitisation guidance](docs/security-and-evidence.md)
- [Network architecture](diagrams/architecture.md)
- [Project 02 — Security Hardening](../security-hardening/README.md)

## Lessons learned

Virtualisation setup, careful selection of the virtual disk, Linux terminal installer navigation, package maintenance, server service management, and troubleshooting a first SSH connection.

**Scope:** Personal learning lab. SSH key-only authentication and the UFW firewall were introduced later in Project 02, not claimed as achievements of this initial deployment stage.

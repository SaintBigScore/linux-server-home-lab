# Implementation and Troubleshooting

## 1. VM setup

Created a Linux guest using Virtual Machine Manager with QEMU/KVM on Fedora. Selected the Ubuntu Server ISO and a compatible Ubuntu OS profile. The guest login banner later confirmed Ubuntu Server 26.04.1 LTS.

## 2. Disk layout

- Allocated a 30 GB virtual disk.
- Selected guided storage using the whole **virtual** disk.
- Enabled LVM and used ext4.
- The installation summary showed approximately 2 GB for `/boot` and an approximately 14 GB root logical volume, leaving capacity in the volume group.
- Encryption was not selected for this introductory lab.

Before accepting destructive storage changes, verified the installation target was the VM's virtual disk rather than the laptop's physical drive.

## 3. Network and account

- Left the proxy field blank.
- Verified the selected Ubuntu software mirror passed its connectivity test.
- Configured a guest hostname and local administrator account.
- Used a private virtual network to access the guest from the Fedora host.

**Privacy note:** Exact hostnames, local account names, and assigned private addresses are excluded.

## 4. Optional installation features

- Deferred Ubuntu Pro activation.
- Installed OpenSSH to enable remote administration.
- Left optional featured server snaps unselected to preserve a minimal base environment.

## 5. Updating Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

Observed APT install/update processing and subsequent service-restart reporting. A later login banner reported that zero updates could be applied immediately. This does not establish that every possible security maintenance feature was enabled.

## 6. Verifying SSH

```bash
sudo systemctl status ssh
```

The service displayed **loaded**, **enabled**, and **active (running)**. Logs showed the server listening on port 22. From Fedora, a connection was initiated using:

```bash
ssh <VM_USER>@<VM_PRIVATE_IP>
```

The host-key trust prompt appeared on the initial connection. The first attempt later closed, but a second password-authenticated attempt succeeded, showing Ubuntu's welcome banner and a usable guest shell.

## 7. Challenges and lessons

| Challenge | Resolution / learning |
|---|---|
| Navigating a text installer | Learned Tab, Enter, and Space controls |
| Choosing storage | Confirmed the selected device was the VM's virtual disk |
| Recalling login details | Successfully authenticated with the existing account |
| First SSH connection closed | Retried and obtained a successful session; exact cause undetermined |
| SSH host identity prompt | Learned the need to verify fingerprints independently before trusting new hosts |

## Project outcome

A working Ubuntu Server VM with package updates and verified host-to-guest SSH access. Security hardening was intentionally out of scope for this initial deployment phase. It was subsequently documented as [Project 02 — Security Hardening](../../security-hardening/README.md).

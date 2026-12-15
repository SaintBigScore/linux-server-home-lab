# Project 02 — Ubuntu Server Security Hardening

**Project date:** 15 December 2026  
**Lab:** Fedora Linux host → QEMU/KVM → Ubuntu Server 26.04.1 LTS  
**Status:** Core firewall and SSH hardening controls implemented and verified

## Objective

Secure an existing Ubuntu Server home lab with a verified recovery snapshot, UFW host firewall, Ed25519 SSH authentication, disabling password-based SSH logins, and authentication-log review.

## Overview of demonstrated results

| Control / activity | Before | After / verified result |
|---|---|---|
| VM recovery snapshot | No confirmed snapshot | `before-security-hardening` listed by `virsh snapshot-list`; restoration not tested |
| UFW firewall | Inactive | Active, inbound denied, outbound allowed, OpenSSH permitted |
| SSH connection through firewall | Unverified | New Fedora → Ubuntu SSH session successful |
| SSH authentication | Password login allowed | Key-only SSH verified |
| Password-based SSH | Allowed | Disabled via SSH drop-in; password-only connection rejected |
| Keyboard-interactive SSH | Disabled | Remained disabled |
| SSH authentication logging | Not yet examined | Journal reviewed; observed password and key-authentication events and reload |

## Architecture

```mermaid
flowchart TD
  A["Dell laptop: Fedora Linux<br/>SSH client + Virtual Machine Manager"]
  B["QEMU/KVM<br/>Private virtual network"]
  C["Ubuntu Server 26.04.1 LTS<br/>OpenSSH on TCP 22"]
  A --> B
  B -->|"Ed25519 public-key SSH"| C
  C --- D["UFW firewall<br/>Deny incoming by default<br/>Allow SSH"]
  C --- E["systemd journal<br/>SSH authentication events"]
```

All usernames, internal addresses, hostnames, and key fingerprints are omitted from this public portfolio.

## Implementation

### 1. Recoverability: verify VM snapshot

Used Virtual Machine Manager to create an external snapshot and verified the registered snapshot using Fedora's libvirt CLI. An image preview error (`NoneType ... get_width`) occurred, but the snapshot appeared when checked independently.

```bash
# On Fedora host:
sudo virsh list --all
sudo virsh snapshot-list <VM_NAME>
```

Snapshot registration was verified; a restore test and independent backup remain future work.

### 2. Baseline and configure firewall

```bash
# On Ubuntu guest:
sudo ufw status verbose
sudo ufw allow OpenSSH
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Observed: UFW changed from **inactive** to **active**, with deny incoming / allow outgoing defaults and OpenSSH allowed on IPv4 and IPv6. A new SSH session from Fedora succeeded after firewall activation. The OpenSSH allow rule is not restricted to a single client IP.

### 3. Create an SSH key pair and install the public key

```bash
# On Fedora host:
ls -la ~/.ssh
ssh-keygen -t ed25519
ssh-copy-id -i ~/.ssh/id_ed25519.pub <VM_USER>@<VM_PRIVATE_IP>
ssh -i ~/.ssh/id_ed25519 <VM_USER>@<VM_PRIVATE_IP>
```

The terminal confirmed that one public key was added. The private key remains on Fedora. Whether a non-empty key passphrase was set is not established by the screenshots.

### 4. Verify key-only login before changing SSH settings

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no \
  -i ~/.ssh/id_ed25519 <VM_USER>@<VM_PRIVATE_IP>
```

Observed: Ubuntu shell opened successfully, verifying public-key SSH authentication independently of account-password authentication.

### 5. Disable password and keyboard-interactive SSH

Examined effective `sshd` settings and relevant included configuration files. A cloud-init drop-in permitted password authentication, so an earlier-loading local configuration drop-in was created.

```bash
# On Ubuntu guest:
printf 'PubkeyAuthentication yes\nPasswordAuthentication no\nKbdInteractiveAuthentication no\n' \
  | sudo tee /etc/ssh/sshd_config.d/01-local-hardening.conf

sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
sudo systemctl reload ssh
sudo systemctl status ssh
```

Verified effective settings:

```text
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

An SSH session using the Ed25519 key succeeded again **after** the SSH service reload.

### 6. Negative test: block password-only SSH

```bash
# On Fedora host:
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password \
  -o KbdInteractiveAuthentication=no <VM_USER>@<VM_PRIVATE_IP>
```

Observed: `Permission denied (publickey).` The server did not offer an account password prompt. Combined with the successful key-only test, this verifies key-based SSH is accepted while password-only SSH is rejected.

### 7. Review authentication logs

```bash
sudo journalctl -u ssh --since "1 hour ago" --no-pager
```

Observed: `Accepted password` entries before hardening; `Accepted publickey` afterwards; SSH service reload; listening on TCP 22; and a pre-authentication closure. The closure is compatible with deliberate testing and **is not evidence of a malicious attack**.

## Troubleshooting and professional learning

- Verified snapshot registration via CLI when the VM Manager preview failed.
- Learned to run `virsh` on the Fedora host, not inside the guest.
- Allowed SSH *before* enabling a restrictive inbound firewall policy.
- Tested a new connection before concluding SSH remained accessible.
- Tested public-key access *before* disabling passwords.
- Validated the SSH configuration with `sshd -t` and `sshd -T` before reloading.
- Confirmed both successful key-only login and rejected password-only login.

## Evidence and documentation

The illustrated portfolio document contains **15 sanitised evidence reproductions**, each derived from a screenshot shared during the project. These are explicitly described as anonymised reproductions, not verbatim terminal captures.

- [Open the illustrated portfolio in Google Docs](https://docs.google.com/document/d/1UCHBGl_1Z_j_iSEnRs5-1LHY7xjoi3HkkUaz8-i68iw/edit)
- [Evidence index and publication notes](EVIDENCE.md)

**Note:** Image files are not yet embedded in this GitHub repository. Public copies must not expose actual login names, private network addresses, SSH fingerprints, authentication prompts, tokens, or private-key material. Google Docs access depends on the document owner's sharing settings.

## Planned follow-up

- [ ] Back up the private SSH key in encrypted storage and verify recovery.
- [ ] Test restoring the VM snapshot and establish an independent backup.
- [ ] Review and test unattended security update settings.
- [ ] Review SSH exposure scope and restrict inbound rules if appropriate.
- [ ] Add monitoring, incident-response exercises, and a documented change log.

**Scope:** Personal home lab, not production infrastructure or commercial employment.

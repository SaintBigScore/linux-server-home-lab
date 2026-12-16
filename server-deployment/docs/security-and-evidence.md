# Public Evidence and Security Review

## What is evidenced

The project screenshots showed an Ubuntu guest booting successfully, a storage layout using LVM, software updates, an active OpenSSH service, and a successful SSH session initiated from the Fedora host.

## Sanitisation policy

The public README and documentation intentionally do not disclose:

- The actual private network address or interface identity.
- The real local username or device hostname.
- Passwords, authentication tokens, recovery codes, or SSH private keys.
- SSH host public-key fingerprints and first-use host verification text.
- Any unrelated personal browser tabs or accounts.

Generic placeholders such as `<VM_PRIVATE_IP>` and `<VM_USER>` are used instead.

## Screenshot publishing checklist

The original screenshots are **not included here**, because some show usernames, private addresses, host-key fingerprints, login prompts, or unrelated background browser content. Before publishing a screenshot:

1. Crop unrelated surroundings.
2. Blur or permanently mask account names, private IP addresses, hostnames, and identifying network details.
3. Mask SSH host-key fingerprint and all authentication details.
4. Confirm no passwords, tokens, private keys, backup codes, or personal notifications are visible.
5. Inspect the **exported** redacted file, not just the editable source.
6. Keep only screenshots needed to support specific technical claims.

Suggested evidence captions after review: **VM storage configuration**, **OpenSSH service active**, **system updates completed**, **successful remote Ubuntu shell**.

## Security scope

Verified: OpenSSH ran and accepted a remote connection after the system was updated.

Not verified **during Project 01**: SSH key-only logins, UFW rules, Fail2ban, monitoring, persistent IP addressing, disk encryption, or production-grade hardening. SSH key-only access and UFW controls were subsequently verified in [Project 02 — Security Hardening](../../security-hardening/README.md).

This distinction helps reviewers see exactly what was achieved.

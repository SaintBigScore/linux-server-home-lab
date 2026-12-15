# Project 02 evidence and public-sharing notes

The user supplied terminal captures for 15 milestones. A **Google Docs portfolio** has sanitised reproductions in an illustrated report:

[Ubuntu Server Security Hardening — Project 02](https://docs.google.com/document/d/1UCHBGl_1Z_j_iSEnRs5-1LHY7xjoi3HkkUaz8-i68iw/edit)

| No. | Screenshot subject | Verification |
|---|---|---|
| 01 | Snapshot manager | Snapshot workflow initiated |
| 02 | External snapshot settings | Baseline snapshot configured |
| 03 | Snapshot preview error | UI display issue observed |
| 04 | `virsh snapshot-list` | Snapshot registered in libvirt |
| 05 | Initial UFW status | Inactive |
| 06 | Firewall configuration and enable | Active; deny incoming; allow OpenSSH |
| 07 | SSH re-connect | Connectivity after UFW activation |
| 08 | Fedora SSH key inventory | No pre-existing identity key displayed |
| 09 | `ssh-keygen` output | Ed25519 pair generated |
| 10 | `ssh-copy-id` and key login | One key added; guest login succeeded |
| 11 | Public-key-only login | Succeeded |
| 12 | `sshd -T` and config | Password login disabled in effective config |
| 13 | Key login after reload | Succeeded |
| 14 | Password-only attempt | Denied (publickey) |
| 15 | `journalctl -u ssh` | Password/key logins, reload, preauth closure |

## Redaction policy

Original captures contain real usernames, hostnames, private addresses, SSH public-key fingerprints, and authentication prompts. **Do not upload these original screenshots to a public repository.**

The illustrated document uses *sanitised evidence reproductions*: underlying screenshot text was obscured and verified, anonymised results were used to explain each step. Reproductions must be clearly identified as such.

Never upload a private SSH key, key passphrase, account password, token, or recovery code.

The image evidence remains in Google Docs rather than this GitHub repo because binary file transfer through the connected GitHub tool was not available. This page deliberately does **not** imply images are already stored in GitHub.

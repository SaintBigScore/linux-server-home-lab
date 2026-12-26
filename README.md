# Linux Server Home Lab — Cybersecurity Portfolio

**Fedora Linux · QEMU/KVM · Ubuntu Server · n8n · Gmail · OpenAI**  
Hands-on Linux administration, virtualisation, networking, server security and AI workflow automation.

This repository contains three personal training projects spanning Linux deployment, server hardening and AI workflow automation. Each project has its own README with implementation details and verification evidence. Project 03 is a separate n8n prototype; deployment on the Ubuntu VM has not been verified.

## Projects

| Project | Focus | Key results | Documentation |
|---|---|---|---|
| **01 — Linux Server Deployment & Remote Administration** | Build and administer a Linux virtual machine | Ubuntu Server installation, 30 GB/LVM storage, package updates, active OpenSSH service, successful Fedora → Ubuntu SSH session | **[Open Project 01](server-deployment/README.md)** |
| **02 — Ubuntu Server Security Hardening** | Protect and verify remote access | Registered recovery snapshot, UFW default-deny inbound, Ed25519 public-key SSH, password-only login blocked, SSH log review | **[Open Project 02](security-hardening/README.md)** |
| **03 — AI-Powered Email Assistant** | AI workflow automation and API integration | Gmail OAuth2, OpenAI-generated replies, dynamic message mapping, successful controlled manual reply test | **[Open Project 03](ai-email-assistant/README.md)** |

## Lab architecture

```mermaid
flowchart TD
  H["Dell laptop<br/>Fedora Linux host"]
  V["Virtual Machine Manager + QEMU/KVM<br/>Private virtual network"]
  U["Ubuntu Server 26.04.1 LTS"]
  H --> V --> U
  H -. "SSH / TCP 22" .-> U
  U --- A["Project 01: Install, update, remote administration"]
  U --- B["Project 02: Firewall, SSH keys, logs"]
  subgraph P3["Project 03: Separate n8n prototype"]
    G["Gmail Trigger"] --> N["AI Agent"] --> R["Gmail Reply"]
    O["OpenAI Chat Model"] -.-> N
  end
```

## Repository structure

```text
linux-server-home-lab/
├── README.md                        # Portfolio landing page
├── server-deployment/               # Project 01
│   ├── README.md
│   ├── docs/
│   │   ├── implementation.md
│   │   └── security-and-evidence.md
│   └── diagrams/
│       └── architecture.md
├── security-hardening/              # Project 02
│   ├── README.md
│   └── EVIDENCE.md
└── ai-email-assistant/              # Project 03
    └── README.md
```

## Learning progression

**Project 01 — Deploy:** Create a Linux VM and prove remote administration works.

**Project 02 — Secure:** Establish recoverability, enable restrictive inbound firewall rules, migrate to key-based SSH, block password-only SSH, and review authentication logs.

**Project 03 — Automate:** Integrate Gmail and an OpenAI model in n8n, map dynamic data, debug node connections and validate AI-generated email replies.

## Evidence and publication safeguards

Public project documents use placeholders such as `<VM_USER>` and `<VM_PRIVATE_IP>` instead of real credentials and network identifiers. Original terminal screenshots containing account names, addresses, key fingerprints or authentication information must not be uploaded unredacted. The illustrated evidence for Project 02 is linked from its README, subject to the Google Doc owner's sharing permissions. Project 03 omits real email data, credentials and message identifiers; any future n8n export or screenshots must be sanitised before publication.

## Scope and next steps

These are **personal training projects**, not production deployments. Snapshot registration was verified but restoration has not been tested. Future improvements include offline encrypted key backup, testing disaster recovery, automatic security-update review, and more detailed security monitoring. Project 03 has passed controlled manual testing only; email filtering, human approval, duplicate prevention and monitored operation are planned.

[Project 01 documentation](server-deployment/README.md) · [Project 02 documentation](security-hardening/README.md) · [Project 03 documentation](ai-email-assistant/README.md)

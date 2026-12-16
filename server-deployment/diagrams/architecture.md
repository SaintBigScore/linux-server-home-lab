# Network Architecture

```mermaid
flowchart TD
    A["Physical Dell laptop<br/>Fedora Linux host<br/>SSH client"] --> B["QEMU / KVM<br/>Virtual Machine Manager"]
    B --> C["Private virtual network<br/>Address anonymised"]
    C -->|"SSH / TCP 22"| D["Ubuntu Server 26.04.1 LTS<br/>OpenSSH server<br/>30 GB virtual disk / LVM"]
```

**Connection:** Fedora host SSH client → isolated KVM virtual network → Ubuntu guest OpenSSH service.

**Privacy:** Network identifiers, account names, hostnames, and authentication artifacts have intentionally been removed from this public diagram. This is a conceptual diagram based on the observed host-to-guest SSH configuration; it does not establish detailed routing, firewall, or bridge settings.

# Homelab - Public Documentation

Portfolio documentation for a home network and server infrastructure. This repo
demonstrates network architecture, Linux systems administration, virtualization,
monitoring, and infrastructure troubleshooting.

> This is the **public-facing version** with sensitive details sanitized.

---

## Architecture Overview

A segmented home network with VLAN isolation, managed firewall, and virtualized
server infrastructure:

- **Firewall/router** — OPNsense on dedicated hardware
- **Switch** — Managed, 802.1Q VLAN capable
- **Hypervisor** — Proxmox VE host running services as LXC containers
- **Backups** — Dedicated Proxmox Backup Server
- **Intrusion detection** — Suricata on OPNsense, alert-only
- **Primary PC** — Daily driver with QoS prioritization
- **Services** — Pi-hole (ad-blocking DNS) and an InfluxDB + Telegraf + Grafana
  monitoring stack

The network is segmented into three VLANs for isolation and security. All
traffic is routed through the OPNsense firewall with per-VLAN rules.

---

## Documentation

| File | Topic |
|------|-------|
| [PUBLIC-status.md](PUBLIC-status.md) | Current state and next steps |
| [PUBLIC-diagram.md](PUBLIC-diagram.md) | Network topology (sanitized) |
| [PUBLIC-opnsense.md](PUBLIC-opnsense.md) | Firewall config — VLANs, rules, DHCP, DNS, Suricata |
| [PUBLIC-switch.md](PUBLIC-switch.md) | 802.1Q VLAN configuration |
| [PUBLIC-proxmox.md](PUBLIC-proxmox.md) | Hypervisor, backup server, and containers |
| [PUBLIC-monitoring.md](PUBLIC-monitoring.md) | InfluxDB + Telegraf + Grafana stack and custom integrations |
| [PUBLIC-hardware.md](PUBLIC-hardware.md) | Hardware choices and rationale |
| [PUBLIC-troubleshooting.md](PUBLIC-troubleshooting.md) | Problems solved and lessons learned |

---

## Key skills demonstrated

- **Network segmentation** — VLAN design and 802.1Q configuration
- **Firewall administration** — OPNsense routing, rule ordering, and QoS
- **DNS & DHCP** — Unbound recursive resolution with DNSSEC, Dnsmasq DHCP,
  Pi-hole integration
- **Security monitoring** — Suricata IDS with ET Open and abuse.ch rulesets
- **Linux systems** — Proxmox, LXC containers, networking stacks, service accounts
- **Virtualization** — Proxmox VE, LXC container management, scheduled backups
  to Proxmox Backup Server
- **Monitoring & observability** — InfluxDB/Telegraf/Grafana pipeline, custom
  metrics integration for a service with no native agent plugin, Flux dashboards
- **Infrastructure troubleshooting** — layer-by-layer diagnosis, root cause analysis
- **Documentation** — network design and operational runbooks

---

## Architecture highlights

**Network isolation:** Three VLANs (management, primary device, servers) with
firewall rules enforcing segmentation. Management interfaces (OPNsense, Proxmox
and Pi-hole web UIs) are blocked from the workstation and server VLANs, and
cross-VLAN traffic was verified to fail.

**Private recursive DNS:** Pi-hole filters ads and trackers, then Unbound
resolves queries from the root servers with DNSSEC validation. No third-party
forwarders are used. Queries to authoritative servers are not encrypted;
DNS-over-TLS forwarding would encrypt them, at the cost of trusting an outside
resolver.

**Ad-blocking:** Network-wide ad blocking via Pi-hole with DNS policy enforcement
across all VLANs via DHCP.

**Intrusion detection:** Suricata runs in alert-only mode (netmap) with ET Open,
abuse.ch and TOR exit node rulesets. Enforcement stays with OPNsense
default-deny rules; Suricata provides visibility.

**Backups:** Daily snapshot-mode backups to a dedicated Proxmox Backup Server,
Zstd-compressed with 7-day retention. First backup verified from the backup
server CLI.

**Observability:** Full metrics pipeline — firewall, hypervisor, and DNS sinkhole
all reporting into a time-series database with Grafana dashboards, including a
custom-built integration for a service lacking a native monitoring agent.

**Performance optimization:** QoS traffic shaping to maintain gaming/streaming
performance on the primary device despite network congestion.

---

## Build timeline

- **Phase 1:** Factory reset and VLAN infrastructure rebuild (June 2026)
- **Phase 2:** Proxmox deployment and Pi-hole integration (June 2026)
- **Phase 3:** QoS optimization and service layer hardening (June 2026)
- **Phase 4:** Automated backups + full monitoring stack (June 2026)
- **Phase 5:** Planned — NAS deployment, additional services, SBC cluster (k3s)

---

## Lessons learned

See [troubleshooting.md](troubleshooting.md) for detailed case studies on:
- VLAN interface configuration gotchas
- DNS/DHCP service binding issues
- Hardware compatibility and watchdog timeouts
- Network layering and diagnostic methodology
- Operating system driver support verification
- REST API session authentication and a vendor-side auth bug
- Linux service-account permissions and PATH debugging

# CCNA Networking Labs

A hands-on networking portfolio documenting my journey towards the **Cisco CCNA 200-301 certification**.

This repository contains practical networking labs built with **Cisco Packet Tracer**, covering network design, device configuration, routing, switching, network segmentation and troubleshooting.

The goal is to develop practical networking skills and document each lab with its topology, configurations, verification commands and technical learnings.

## Objectives

- Develop hands-on networking and troubleshooting skills.
- Understand LAN architectures and network segmentation.
- Configure Cisco routers and switches using Cisco IOS CLI.
- Implement routing and switching protocols.
- Understand network redundancy and high availability.
- Document practical exercises and technical knowledge.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Simulator | Cisco Packet Tracer |
| Operating System | Cisco IOS |
| Switching | VLANs, 802.1Q, Trunking |
| Link Aggregation | LACP EtherChannel |
| Routing | Router-on-a-Stick, Inter-VLAN Routing |
| Redundancy | Rapid PVST+ |
| Network Security | PortFast, BPDU Guard |
| Addressing | IPv4, Subnetting |

## Lab Index

| # | Lab | Main Topics | Status |
|---|---|---|---|
| 01 | [Branch LAN – VLANs, LACP & Router-on-a-Stick](labs/01-vlan-lacp-router-on-a-stick/) | VLANs, LACP, 802.1Q, Rapid PVST+, Inter-VLAN Routing, PortFast, BPDU Guard | Completed |

## Repository Structure

```text
ccna-networking-labs/
│
├── README.md
│
├── labs/
│   └── 01-vlan-lacp-router-on-a-stick/
│       ├── README.md
│       ├── branch-lan.pkt
│       ├── topology.png
│       └── configs/
│           ├── R1-running-config.txt
│           ├── SW1-running-config.txt
│           └── SW2-running-config.txt
│
└── resources/
    └── addressing-cheatsheet.md
```

## Lab Documentation

Each laboratory includes:

- **Overview:** scenario and technical objectives.
- **Network Topology:** visual representation of the network.
- **IP Addressing Scheme:** device interfaces and addressing information.
- **Configuration:** relevant Cisco IOS commands and implementation details.
- **Verification & Testing:** commands and connectivity tests.
- **Troubleshooting:** issues encountered, root causes and solutions.
- **Key Learnings:** technical concepts and practical skills developed.

## Current Focus

The current labs focus on the switching and routing objectives of the CCNA 200-301 certification:

- Network Fundamentals
- Network Access
- IP Connectivity
- IP Services
- Security Fundamentals
- Automation and Programmability

## About This Portfolio

This repository is an ongoing personal learning project developed through hands-on exercises using Cisco Packet Tracer.

Each lab is designed to reinforce networking concepts through practical implementation, configuration analysis and troubleshooting.

The repository will be continuously updated as new labs are completed.

**Certification Goal:** Cisco CCNA 200-301

**Platform:** Cisco Packet Tracer

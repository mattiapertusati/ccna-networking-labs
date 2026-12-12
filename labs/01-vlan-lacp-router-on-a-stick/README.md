# Lab 01 – Branch LAN: VLANs, LACP EtherChannel & Router-on-a-Stick

**Status:** Completed  
**Platform:** Cisco Packet Tracer  
**Difficulty:** Intermediate  
**Time Target:** 8 minutes  
**Actual Completion Time:** To be documented

## 1. Overview

This lab simulates a small branch office LAN using Cisco routers and Layer 2 switches.

The objective is to implement network segmentation with VLANs, establish a redundant logical link using LACP EtherChannel, and enable communication between different VLANs through Router-on-a-Stick.

The lab also covers access-port security and basic Spanning Tree configuration.

## 2. Network Topology

![Network Topology](topology.png)

### Devices

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Inter-VLAN Routing |
| SW1 | Cisco 2960-24TT | Access / Distribution |
| SW2 | Cisco 2960-24TT | Access |
| PC1 | PC-PT | VLAN 10 Host |
| PC2 | PC-PT | VLAN 20 Host |

### Physical Connections

| Source | Destination | Connection |
|---|---|---|
| R1 Gi0/0 | SW1 Gi0/1 | Straight-Through |
| SW1 Fa0/1 | SW2 Fa0/1 | Cross-Over |
| SW1 Fa0/2 | SW2 Fa0/2 | Cross-Over |
| SW1 Fa0/10 | PC1 Fa0 | Straight-Through |
| SW2 Fa0/20 | PC2 Fa0 | Straight-Through |

## 3. VLAN Architecture

| VLAN ID | Name | Purpose |
|---|---|---|
| 10 | SALES | Sales department |
| 20 | ENG | Engineering department |
| 99 | MGMT_NATIVE | Native VLAN |

VLANs provide logical network segmentation between the two departments.

VLAN 99 is configured as the native VLAN on the trunk links.

## 4. IP Addressing Scheme

### End Hosts

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

### Router Subinterfaces

| Interface | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| Gi0/0.10 | 10 | 192.168.10.1 | 255.255.255.0 |
| Gi0/0.20 | 20 | 192.168.20.1 | 255.255.255.0 |
| Gi0/0.99 | 99 | 192.168.99.1 | 255.255.255.0 |

## 5. Technologies Implemented

### VLAN Configuration
- Created VLANs 10, 20 and 99.
- Assigned access ports to their respective VLANs.
- Segmented end hosts into separate broadcast domains.

### LACP EtherChannel
- Implemented Port-channel 1 between SW1 and SW2.
- Used LACP active mode on SW1.
- Used LACP passive mode on SW2.
- Bundled two physical FastEthernet interfaces into one logical connection.

### Trunk Configuration
- Configured static 802.1Q trunk links.
- Set VLAN 99 as the native VLAN.
- Restricted allowed VLANs to 10, 20 and 99.
- Disabled DTP negotiation.

### Spanning Tree & Access-Port Security
- Enabled Rapid PVST+.
- Configured PortFast on host-facing access ports.
- Enabled BPDU Guard to protect access ports against unexpected BPDU reception.

### Router-on-a-Stick
- Configured 802.1Q subinterfaces on R1.
- Implemented inter-VLAN routing.
- Configured the router as the default gateway for both client VLANs.

## 6. Verification & Testing

The following commands are useful to validate the configuration.

**Switch verification:**

```bash
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
```

**Router verification:**

```bash
show ip interface brief
show running-config
```

**Connectivity tests:**

```bash
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.20.10
```

### Test Results

- PC1 to its default gateway: To be documented.
- PC2 to its default gateway: To be documented.
- PC1 to PC2: To be documented.
- EtherChannel status: To be documented.
- Trunk status: To be documented.

## 7. Troubleshooting

Document any configuration issues encountered during the lab, their root causes and the solutions implemented.

## 8. Key Learnings

- Understanding VLAN-based network segmentation.
- Configuring LACP EtherChannel using active and passive modes.
- Understanding 802.1Q trunking and native VLANs.
- Implementing inter-VLAN routing using Router-on-a-Stick.
- Applying PortFast and BPDU Guard on access ports.
- Verifying network connectivity and Layer 2 functionality.

## 9. Project Files

- `branch-lan.pkt` – Cisco Packet Tracer project.
- `topology.png` – Network topology diagram.
- `configs/` – Device running configurations.

---

**Learning Portfolio:** CCNA 200-301 Preparation

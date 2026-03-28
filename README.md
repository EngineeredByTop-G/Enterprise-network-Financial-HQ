# Enterprise Network Infrastructure — Financial Services HQ

> Cisco Packet Tracer 8.2.2 | MSc Computer Networking and Cyber Security | London Metropolitan University

A fully implemented enterprise network for a financial services headquarters accommodating 450 users across five departments. Every layer of the network stack is covered — from Layer 2 VLAN segmentation through to Layer 3 dynamic routing, gateway redundancy, wireless access, and a layered security architecture including real-time threat monitoring and automated rogue device detection.

---

## Network Scale

| Metric | Detail |
|---|---|
| Users | ~450 across 5 departments |
| Devices | 19 (2 Core, 2 Distribution, 4 Access, 2 APs, 7 PCs, 1 EDR Server, 1 Rogue PC) |
| VLANs | 8 (HR, Finance, Trading, IT, Risk, Corp WiFi, Guest WiFi, Management) |
| Cables | 22 |
| Tests Passed | 16/16 |

---

## Architecture

Three-tier Cisco hierarchical model:
```
CORE1 ─────────── CORE2
  │                 │
DIST1 ─── DIST2 ───┘
  │         │
ACCESS1-2  ACCESS3-4
```

- **Core Layer** — CORE1, CORE2 (3560-24PS) — high-speed forwarding only
- **Distribution Layer** — DIST1, DIST2 (3560-24PS) — routing, security policy, redundancy
- **Access Layer** — ACCESS1-4 (2950-24) — end device connectivity, port security

---

## Technologies Implemented

### Layer 2
- IEEE 802.1Q VLAN Trunking across all uplinks
- Spanning Tree Protocol with PortFast on user ports
- Port Security with sticky MAC — automatic rogue device detection and shutdown
- EtherChannel LACP (IEEE 802.3ad) — DIST1 to CORE1 link aggregation

### Layer 3
- Switched Virtual Interfaces (SVIs) — inter-VLAN routing at wire speed
- OSPF Area 0 — dynamic routing with equal-cost multipath (ECMP)
- HSRP — zero-downtime gateway failover (DIST1 Active, DIST2 Standby)
- DHCP Relay (ip helper-address) — centralised address assignment across all VLANs

### Security
- Extended Named ACLs — Guest isolation + FCA Chinese Wall (Trading ↔ Finance/HR)
- SSHv2 with RSA-1024 — encrypted management, Telnet completely disabled
- DHCP Snooping — rogue DHCP server neutralisation
- Dynamic ARP Inspection — ARP poisoning / man-in-the-middle prevention
- Port Security Shutdown — any unknown device auto-shutdown on connection

### Monitoring
- Centralised EDR Server (VLAN 40) — real-time syslog from all 8 switches
- NTP synchronisation — DIST1 stratum 3 master, all switches stratum 4

### Wireless
- Dual SSID — CORP_WIFI (VLAN 60) and GUEST_WIFI (VLAN 70)
- WPA2-Personal AES encryption on both SSIDs
- Guest completely isolated from corporate network via ACL

---

## Security Highlights

### Rogue Device Demo
Any unauthorised device connecting to any port on any access switch triggers automatic port shutdown within one second — before the device can send a single ping. Port restoration requires explicit administrator intervention creating a mandatory audit trail.

### FCA Chinese Wall
Trading department cannot reach Finance or HR at the network hardware level — enforced by ACL in silicon on the distribution switch. Cannot be bypassed by any application-level action.

### Layered Defence
```
Layer 1 — Port Security     → blocks unknown MAC at physical port
Layer 2 — DHCP Snooping     → blocks rogue DHCP servers
Layer 3 — Dynamic ARP Insp  → blocks ARP poisoning attacks
Layer 4 — ACLs              → enforces regulatory compliance
Layer 5 — EDR Monitoring    → captures everything in real time
```

---

## Test Results

| Test | Result |
|---|---|
| Intra-VLAN connectivity | ✅ PASS |
| Inter-VLAN routing (TTL=127) | ✅ PASS |
| Guest ACL isolation | ✅ PASS |
| Trading Chinese Wall | ✅ PASS |
| HSRP failover (3 packets dropped) | ✅ PASS |
| OSPF adjacency FULL state | ✅ PASS |
| OSPF ECMP dual paths | ✅ PASS |
| DHCP relay automatic assignment | ✅ PASS |
| EtherChannel Po1(RU) LACP | ✅ PASS |
| NTP synchronised stratum 4 | ✅ PASS |
| Port security sticky MAC | ✅ PASS |
| SSH access with banner | ✅ PASS |
| Rogue device auto-shutdown | ✅ PASS |
| DHCP Snooping enforcement | ✅ PASS |
| Dynamic ARP Inspection | ✅ PASS |

---

## Files

| File | Description |
|---|---|
| `Financial_HQ_Final.pkt` | Complete Packet Tracer simulation file |
| `Financial_Firm_Project_Report.pdf` | Full technical report with screenshots |
| `Build_Guide.pdf` | Complete build guide — every command, stage by stage |

---
## By
Gowtham Gowda N |
MSc Computer Networking and Cyber Security |
London Metropolitan University | Spring 2025-26

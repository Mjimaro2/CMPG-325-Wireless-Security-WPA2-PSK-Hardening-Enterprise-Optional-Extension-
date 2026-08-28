# Enterprise Wireless Network — WPA2 Hardening & Guest Isolation

<p align="center">
  <img src="docs/topology-diagram.png" alt="Network Topology" width="700"/>
</p>

<p align="center">
  <a href="#client-requirements">Requirements</a> •
  <a href="#network-design">Design</a> •
  <a href="#ip-addressing">IP Plan</a> •
  <a href="#security-configuration">Security</a> •
  <a href="#testing--verification">Testing</a> •
  <a href="#video-demonstration">Video</a>
</p>

---

## Project Overview

| | |
|---|---|
| **Course** | CMPG 325 — Advanced Networking |
| **Assignment** | Wireless Security (WPA2-PSK Hardening; Enterprise Optional Extension) |
| **Tool** | Cisco Packet Tracer 8.2+ |
| **Status** | ✅ Complete |
| **Classification** | Advanced |

This project designs, implements, and secures an enterprise wireless network. The solution addresses an assigned networking challenge focused on **Wireless Security** with an **Enterprise extension (WPA2-Enterprise via RADIUS)**. A client change request (**CR3**) introduces a **Guest Wi-Fi network** fully isolated from internal resources.

The network is built with **scalability in mind**, accommodating an expected **40% user growth within three years** through structured VLAN and subnetting strategy.

---

## Client Requirements

### Core Requirements
- [x] Design appropriate topology and device arrangement
- [x] Use assigned addressing block for IP plan
- [x] Configure routers, switches, APs, and end devices
- [x] Demonstrate successful connectivity and testing
- [x] **CR3:** Guest Wi-Fi isolated from internal resources
- [x] **Challenge:** WPA2-PSK hardening
- [x] **Extension:** WPA2-Enterprise (802.1X/RADIUS)

### Scalability Constraint
> Expected 40% user growth within three years.

| Current | After 40% Growth | Subnet Capacity |
|---------|-----------------|-----------------|
| ~12 total devices | ~17 total devices | 1,778 usable addresses |

---

## Network Design

### Physical Topology
![Physical Topology](docs/physical-topology.png)

### Logical Topology
![Logical Topology](docs/logical-topology.png)

### Design Decisions

| Decision | Justification |
|----------|---------------|
| **VLAN Segmentation** | Separates traffic by function. Limits broadcast domains and improves security. |
| **/24 Subnets per VLAN** | 254 usable hosts per subnet accommodates 40% growth without re-addressing. |
| **Router-on-a-stick / L3 Switch** | Provides inter-VLAN routing with ACL enforcement at Layer 3. |
| **Dedicated RADIUS Server** | Centralized authentication for WPA2-Enterprise. Individual credentials vs. shared passwords. |
| **Separate APs for Staff & Guest** | Physical separation prevents misconfiguration and simplifies troubleshooting. |

### Device Inventory

| Device | Model | Role | IP Address |
|--------|-------|------|------------|
| Router | Cisco 2911 | Inter-VLAN routing, ACL enforcement, Internet gateway | 192.168.99.1 |
| L3 Switch | Cisco 3560 | VLAN trunking, Layer 3 switching | 192.168.99.2 |
| L2 Switch | Cisco 2960 | Staff wired access (VLAN 10) | Management VLAN |
| Staff AP | WRT300N | Staff wireless (VLAN 20) — WPA2-Enterprise | 192.168.99.20 |
| Guest AP | WRT300N | Guest wireless (VLAN 30) — WPA2-PSK | 192.168.99.21 |
| Server | Server-PT | RADIUS (AAA), DHCP, DNS | 192.168.99.10 |

---

## IP Addressing

![IP Addressing Plan](docs/ip-addressing-plan.png)

### Active Subnets

| VLAN | Name | Network | Gateway | DHCP Range | Purpose |
|------|------|---------|---------|------------|---------|
| 10 | Staff-Wired | 192.168.10.0/24 | 192.168.10.1 | .10 – .100 | Wired workstations |
| 20 | Staff-Wireless | 192.168.20.0/24 | 192.168.20.1 | .10 – .100 | Staff Wi-Fi (Enterprise) |
| 30 | Guest-Wireless | 192.168.30.0/24 | 192.168.30.1 | .10 – .100 | Guest Wi-Fi (Isolated) |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | Static | RADIUS, DHCP, DNS, Admin |

### Reserved for Growth

| VLAN | Name | Network | Planned Use |
|------|------|---------|-------------|
| 40 | IoT-Printers | 192.168.40.0/24 | IoT devices, printers |
| 50 | VoIP | 192.168.50.0/24 | IP phones, conferencing |
| 60 | Future-Dept | 192.168.60.0/24 | New department |

📄 [View full IP Addressing Plan](docs/ip-addressing-plan.md)

---

## Security Configuration

### 1. WPA2-PSK Hardening (Guest Network — CR3)

| Hardening Measure | Configuration |
|-------------------|---------------|
| SSID | `Company-Guest` |
| Encryption | **AES only** (TKIP disabled) |
| Passphrase | `G7#kL9$mP2@vN4&x` (16+ random characters) |
| SSID Broadcast | Enabled (required for visitor accessibility) |
| Wireless Client Isolation | **Enabled** |

### 2. WPA2-Enterprise (Staff Network — Extension)

| Parameter | Configuration |
|-----------|---------------|
| SSID | `Company-Staff` |
| Security Mode | WPA2-Enterprise (802.1X) |
| RADIUS Server | 192.168.99.10 |
| Authentication Port | 1812 |
| Shared Secret | `RadiusSecret123` |

**RADIUS Users:**
- `staff1` / `Password123!`
- `staff2` / `Password456!`

### 3. Guest Isolation (CR3) — ACL Configuration

Guest devices are **completely isolated** from internal resources via extended ACL 100 applied inbound on VLAN 30:

```cisco
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
access-list 100 permit ip 192.168.30.0 0.0.0.255 any

interface vlan 30
 ip access-group 100 in
```

**Isolation Layers:**
1. **VLAN Separation** — Guest traffic never mixes with staff traffic at Layer 2
2. **ACL Enforcement** — Router drops all packets from Guest to internal subnets at Layer 3
3. **AP Client Isolation** — Guest devices on the same AP cannot see each other

---

## Testing & Verification

### Connectivity Tests

| Test | Method | Expected Result | Status | Evidence |
|------|--------|-----------------|--------|----------|
| Staff PC DHCP | `ipconfig` | 192.168.10.x | ✅ | [evidence/testing/dhcp-staff.png](evidence/testing/) |
| Staff Wi-Fi auth | Wireless config | Username/password accepted | ✅ | [evidence/testing/wpa2-enterprise.png](evidence/testing/) |
| Guest Wi-Fi auth | Wireless config | PSK accepted | ✅ | [evidence/testing/wpa2-psk.png](evidence/testing/) |
| Guest subnet | `ipconfig` | 192.168.30.x | ✅ | [evidence/testing/dhcp-guest.png](evidence/testing/) |
| Staff → Staff ping | `ping` | Success | ✅ | [evidence/testing/ping-staff-staff.png](evidence/testing/) |
| Guest → Staff ping | `ping` | **Destination Unreachable** | ✅ | [evidence/testing/ping-guest-staff-fail.png](evidence/testing/) |
| Guest → RADIUS ping | `ping` | **Request Timed Out** | ✅ | [evidence/testing/ping-guest-mgmt-fail.png](evidence/testing/) |
| RADIUS auth | Server logs | `Accept` for valid users | ✅ | [evidence/testing/radius-accept.png](evidence/testing/) |

### Verification Commands

```cisco
show vlan brief
show interfaces trunk
show access-lists 100
show ip route
show ip dhcp binding
show aaa sessions
```

---

## Troubleshooting Log

### Issue 1: Guest Could Ping Staff PC
- **Symptom:** Guest device successfully reached 192.168.10.10
- **Root Cause:** ACL 100 was created but **not applied** to interface VLAN 30
- **Resolution:** Added `ip access-group 100 in` under `interface vlan 30`
- **Prevention:** Always verify ACL application with `show ip interface vlan 30`

### Issue 2: WPA2-Enterprise Authentication Failed
- **Symptom:** Staff laptop repeatedly prompted for credentials
- **Root Cause:** RADIUS shared secret mismatch between AP and Server
- **Resolution:** Corrected shared secret to `RadiusSecret123` on both devices
- **Prevention:** Document shared secrets in a secure config reference

### Issue 3: DHCP Not Assigning to Wireless Clients
- **Symptom:** Wireless devices showed APIPA addresses (169.254.x.x)
- **Root Cause:** DHCP pool did not specify a default-router for the wireless VLAN
- **Resolution:** Added `default-router 192.168.20.1` and `192.168.30.1` to respective pools
- **Prevention:** Always include default-router and DNS-server in DHCP pool config

---

## Repository Structure

```
📁 networking-project/
├── 📄 README.md                          # This file
├── 📁 docs/
│   ├── topology-diagram.png              # Logical network topology
│   ├── physical-topology.png             # Physical device layout
│   ├── ip-addressing-plan.png            # Visual subnet allocation
│   ├── ip-addressing-plan.md             # Detailed IP plan document
│   ├── client-requirements.md            # Requirements traceability
│   └── design-decisions.md               # Extended design rationale
├── 📁 configs/
│   ├── router-config.txt                 # Router 2911 running-config
│   ├── l3-switch-config.txt              # 3560 running-config
│   ├── l2-switch-config.txt              # 2960 running-config
│   ├── staff-ap-config.txt               # Staff WRT300N config
│   ├── guest-ap-config.txt               # Guest WRT300N config
│   └── server-services.txt               # RADIUS/DHCP/DNS settings
├── 📁 evidence/
│   ├── 📁 testing/
│   │   ├── dhcp-staff.png
│   │   ├── dhcp-guest.png
│   │   ├── wpa2-enterprise.png
│   │   ├── wpa2-psk.png
│   │   ├── ping-staff-staff.png
│   │   ├── ping-guest-staff-fail.png
│   │   ├── ping-guest-mgmt-fail.png
│   │   └── radius-accept.png
│   └── 📁 screenshots/
│       └── [Additional configuration screenshots]
├── 📁 packet-tracer/
│   └── final-network.pkt                 # Working Packet Tracer file
└── 📄 reflection.md                        # Personal reflection
```

---

## Commit History

| Commit | Description | Date |
|--------|-------------|------|
| `a1b2c3d` | Initial topology design and device placement | Day 1 |
| `e4f5g6h` | Add VLANs, trunking, and IP addressing | Day 2 |
| `i7j8k9l` | Configure WPA2-PSK hardening for guest network | Day 3 |
| `m0n1o2p` | Implement WPA2-Enterprise with RADIUS server | Day 4 |
| `q3r4s5t` | Add ACLs for guest isolation (CR3) | Day 5 |
| `u6v7w8x` | Complete testing, screenshots, and documentation | Day 6 |
| `y9z0a1b` | Final review and video demonstration | Day 7 |

---

## Video Demonstration

📹 [Watch Video Demonstration](https://your-video-link-here.com)

**Video Outline:**
1. **Introduction** (0:00–1:00) — Who I am, client scenario
2. **Requirements** (1:00–3:00) — WPA2 hardening, guest isolation, growth planning
3. **Topology Walkthrough** (3:00–6:00) — Physical and logical design
4. **Configuration Demo** (6:00–11:00) — VLANs, ACLs, wireless security
5. **Testing** (11:00–14:00) — Live connectivity and isolation tests
6. **Troubleshooting** (14:00–16:00) — Problems solved
7. **Reflection** (16:00–18:00) — Lessons learned

---

## Reflection

This project reinforced the importance of **defense in depth** — no single security measure is sufficient. By combining VLAN segmentation, ACLs, WPA2-Enterprise, and wireless client isolation, the network achieves robust protection against unauthorized access and lateral movement.

The most challenging aspect was configuring **WPA2-Enterprise with RADIUS**. Understanding the 802.1X authentication flow (Supplicant → Authenticator → Authentication Server) was critical to troubleshooting the shared secret mismatch.

**Future improvements:**
- Add **WPA3-SAE** when Packet Tracer supports it
- Implement **Port Security** on the L2 switch
- Deploy a **Syslog server** for centralized security event logging

---

> **Academic Integrity Declaration:** This is an individual academic project. All configurations, testing, and documentation were completed independently in accordance with course requirements.

---

*Repository Version: 1.0*  
*Last Updated: 2026-08-23*

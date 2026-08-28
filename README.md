# Enterprise Wireless Network — WPA2 Hardening & Guest Isolation

**Course:** CMPG 325 — Advanced Networking  
**Assignment:** Wireless Security (WPA2-PSK Hardening; Enterprise Optional Extension)  
**Tool:** Cisco Packet Tracer  
**Student:** KJ MASEKE  

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Client Requirements](#client-requirements)
3. [Network Design](#network-design)
4. [IP Addressing Plan](#ip-addressing-plan)
5. [Security Configuration](#security-configuration)
6. [Testing & Verification](#testing--verification)
7. [Troubleshooting Log](#troubleshooting-log)
8. [Reflection](#reflection)
9. [How to Open the Project](#how-to-open-the-project)

---

## Project Overview

This project designs, implements, and secures an enterprise wireless network using Cisco Packet Tracer. The solution addresses an assigned networking challenge focused on **Wireless Security (WPA2-PSK hardening)** with an **Enterprise extension (WPA2-Enterprise via RADIUS)**. A client change request (CR3) introduces a **Guest Wi-Fi network** that must be fully isolated from internal resources.

The network is built with **scalability in mind**, accommodating an expected **40% user growth within three years** through a structured VLAN and subnetting strategy.

---

## Client Requirements

| Requirement | Status | Evidence |
|-------------|--------|----------|
| Design appropriate topology and device arrangement | ✅ Complete | [Topology Diagram](docs/topology-diagram.png) |
| Use assigned addressing block for IP plan | ✅ Complete | [IP Addressing](#ip-addressing-plan) |
| Configure routers, switches, APs, and end devices | ✅ Complete | [Configs](configs/) |
| Demonstrate successful connectivity and testing | ✅ Complete | [Testing](#testing--verification) |
| **CR3:** Guest Wi-Fi isolated from internal resources | ✅ Complete | ACLs + VLAN separation |
| **Challenge:** WPA2-PSK hardening | ✅ Complete | AES-only, strong passphrase |
| **Extension:** WPA2-Enterprise (802.1X/RADIUS) | ✅ Complete | [Security Config](#security-configuration) |

---

## Network Design

### Topology
![Network Topology](docs/topology-diagram.png) Under the topology folder

### Design Decisions

| Decision | Justification |
|----------|---------------|
| **VLAN Segmentation** | Separates traffic by function (wired staff, wireless staff, guest, management). Limits broadcast domains and improves security. |
| **/24 Subnets per VLAN** | 254 usable hosts per subnet easily accommodates 40% user growth without re-addressing. |
| **Router-on-a-stick / L3 Switch** | Provides inter-VLAN routing with the ability to apply ACLs at Layer 3 for guest isolation. |
| **Dedicated RADIUS Server** | Centralized authentication for WPA2-Enterprise. Individual user credentials instead of shared passwords. |
| **Separate APs for Staff & Guest** | Physical separation of wireless networks prevents misconfiguration and simplifies troubleshooting. |

### Device List

| Device | Model | Role |
|--------|-------|------|
| Router | Cisco 2911 | Inter-VLAN routing, ACL enforcement, Internet gateway |
| L3 Switch | Cisco 3560 | VLAN trunking, Layer 3 switching |
| L2 Switch | Cisco 2960 | Staff wired access (VLAN 10) |
| Staff AP | WRT300N | Staff wireless (VLAN 20) — WPA2-Enterprise |
| Guest AP | WRT300N | Guest wireless (VLAN 30) — WPA2-PSK |
| Server | Server-PT | RADIUS (AAA), DHCP, DNS |
| End Devices | PC / Laptop / Smartphone | Testing and verification |

---

## IP Addressing Plan

| VLAN | Name | Network | Gateway | DHCP Range | Purpose |
|------|------|---------|---------|------------|---------|
| 10 | Staff-Wired | 192.168.10.0/24 | 192.168.10.1 | .10 – .100 | Wired workstations |
| 20 | Staff-Wireless | 192.168.20.0/24 | 192.168.20.1 | .10 – .100 | Staff Wi-Fi (Enterprise) |
| 30 | Guest-Wireless | 192.168.30.0/24 | 192.168.30.1 | .10 – .100 | Guest Wi-Fi (Isolated) |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | Static | RADIUS, DHCP, DNS, Admin |

**Growth Accommodation:** VLANs 40–60 are reserved for future expansion (e.g., IoT, VoIP, additional departments).

---

## Security Configuration

### 1. WPA2-PSK Hardening (Guest Network — CR3)

| Hardening Measure | Configuration |
|-------------------|---------------|
| SSID | `Company-Guest` |
| Encryption | **AES only** (TKIP disabled) |
| Passphrase | `G7#kL9$mP2@vN4&x` (16+ random characters) |
| SSID Broadcast | Enabled (required for visitor accessibility) |
| Wireless Client Isolation | **Enabled** — guest devices cannot communicate with each other |
| MAC Filtering | Optional — can restrict to known devices during testing |

### 2. WPA2-Enterprise (Staff Network — Extension)

| Parameter | Configuration |
|-----------|---------------|
| SSID | `Company-Staff` |
| Security Mode | WPA2-Enterprise (802.1X) |
| RADIUS Server | 192.168.99.10 |
| Authentication Port | 1812 |
| Shared Secret | `RadiusSecret123` |
| EAP Method | PEAP-MSCHAPv2 (simulated) |

**RADIUS Users:**
- `staff1` / `Password123!`
- `staff2` / `Password456!`

### 3. Guest Isolation (CR3) — ACL Configuration

Guest devices are **completely isolated** from internal resources via an extended ACL applied inbound on VLAN 30:

```cisco
! Deny Guest access to all internal VLANs
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 deny ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
! Permit Guest access to Internet only
access-list 100 permit ip 192.168.30.0 0.0.0.255 any

! Apply to Guest VLAN interface
interface vlan 30
 ip access-group 100 in

# Enterprise Multi-VLAN, VoIP & Server Room Network (Cisco Packet Tracer)

## 1. Project Overview

This project demonstrates the design, configuration, and verification of a segmented enterprise Local Area Network (LAN) in Cisco Packet Tracer. Built around a **Star Topology**, a central Layer 3 Multilayer Switch connects seven department access switches, a dedicated Server Room switch, a Cisco CallManager Express (CME) VoIP router , and a WAN edge router. The architecture models a real-world corporate network with logical traffic isolation, Inter-VLAN Routing, converged voice and data ports, centralized server hosting, and baseline device hardening.

## 2. Project Objectives

* Segment an enterprise network into dedicated department, server, and voice VLANs to reduce broadcast domains and improve manageability.

* Implement **Inter-VLAN Routing** on a Layer 3 Multilayer Switch using Switched Virtual Interfaces (SVIs).

* Configure **802.1Q Trunking** between the core switch and all access switches.

* Deploy **VoIP (Cisco CallManager Express)** with a dedicated Voice VLAN and DHCP Option 150.

* Isolate centralized services in a dedicated **Server Room VLAN**.

* Establish core-to-edge **Static Routing** and apply industry-standard **device security hardening**.

## 3. Network Topology

The network follows a hierarchical star design centered on `CENTRAL SWITCH` (Cisco 3650-24PS). Each department switch connects to `CENTRAL SWITCH` via `Gig1/0/10` over an 802.1Q trunk.

* **Repository Structure:**

  * `configurations/` — Running-configuration backups (`.txt`) for all switches and routers

  * `topology/` — Packet Tracer project file and topology diagram

  * `screenshots/` — CLI verification, ping tests, and VoIP call screenshots

## 4. Network Requirements

* **7 Department Subnets (VLANs `10`–`70`):** Each team must reside in its own `/28` subnet (`255.255.255.240`, 14 usable host IPs) and communicate across VLANs via `CENTRAL SWITCH`.

* **Server Room Isolation (`VLAN 90`):** Centralized servers (`Server_1`, `Server_2`) must be placed in a dedicated subnet reachable by all departments.

* **Converged Voice & Data (`VLAN 100`):** IP Phones must operate on a separate Voice VLAN (`100`) using DHCP Option 150, including a daisy-chained phone-and-PC port (`PC5` via `IP Phone0`) and a directly connected phone port (`IP Phone1`).

* **Core-to-Edge Routing:** `CENTRAL SWITCH` and `EDGE ROUTER` must connect over a `/30` point-to-point routed link (`10.10.20.0/30`) with bidirectional static routing.

* **Device Security:** All switches and routers must enforce encrypted privileged passwords, console/VTY login authentication, and inactivity timeouts.

## 5. IP Addressing Table

All LAN subnets use a `/28` mask (`255.255.255.240`), with `.1` assigned to the SVI gateway on `CENTRAL SWITCH` and host IPs assigned sequentially starting from `.2`.

| Segment / VLAN | Network Address | Subnet Mask | Default Gateway | Assigned Host Range | Notes | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **VLAN 10** (`SE_DEVELOPMENT`) | `10.10.10.0/28` | `255.255.255.240` | `10.10.10.1` | `10.10.10.2 – 10.10.10.6` | `PC0` – `PC4` | 
| **VLAN 20** (`cyber_security`) | `10.10.11.0/28` | `255.255.255.240` | `10.10.11.1` | `10.10.11.2 – 10.10.11.4` | `PC5` (via `IP Phone0`), `PC6`, `PC7` | 
| **VLAN 30** (`GUI`) | `10.10.12.0/28` | `255.255.255.240` | `10.10.12.1` | `10.10.12.2 – 10.10.12.5` | `PC8` – `PC11` | 
| **VLAN 40** (`Operation`) | `10.10.13.0/28` | `255.255.255.240` | `10.10.13.1` | `10.10.13.2 – 10.10.13.6` | `PC12` – `PC16`, `IP Phone1` | 
| **VLAN 50** (`Business_Analysis`) | `10.10.14.0/28` | `255.255.255.240` | `10.10.14.1` | `10.10.14.2 – 10.10.14.5` | `PC17` – `PC20` | 
| **VLAN 60** (`Testing_Team`) | `10.10.15.0/28` | `255.255.255.240` | `10.10.15.1` | `10.10.15.2 – 10.10.15.4` | `PC21` – `PC23` | 
| **VLAN 70** (`Project_managment`) | `10.10.16.0/28` | `255.255.255.240` | `10.10.16.1` | `10.10.16.2 – 10.10.16.4` | `PC24` – `PC26` | 
| **VLAN 90** (`servers`) | `10.10.17.0/28` | `255.255.255.240` | `10.10.17.1` | `10.10.17.2 – 10.10.17.3` | `Server_1`, `Server_2` | 
| **VLAN 100** (`voice`) | `10.10.100.0/28` | `255.255.255.240` | `10.10.100.1` | `10.10.100.2 – 10.10.100.3` (DHCP), `10.10.100.14` (CME) | `IP Phone0` (`1001`), `IP Phone1` (`1002`), `CALL MANAGER` | 
| **Core ↔ Edge Link** | `10.10.20.0/30` | `255.255.255.252` | — | `10.10.20.1` (`CENTRAL`), `10.10.20.2` (`EDGE ROUTER`) | Point-to-point Layer 3 link | 

## 6. VLAN Configuration Table

| VLAN ID | VLAN Name | Switch / Location | Access Ports | Trunk Ports | 
| ----- | ----- | ----- | ----- | ----- | 
| **10** | `SE_DEVELOPMENT` | `SE DEVELOPMENT Team` | `Gig1/0/1 – 5` | `Gig1/0/10` | 
| **20** | `cyber_security` | `CYBER SECURITY Team` | `Gig1/0/1 – 3` | `Gig1/0/10` | 
| **30** | `GUI` | `GUI Team` | `Gig1/0/1 – 4` | `Gig1/0/10` | 
| **40** | `Operation` | `OPERATION TEAM` | `Gig1/0/1 – 3`, `Gig1/0/5 – 6` (`Gig1/0/4` data+voice) | `Gig1/0/10` | 
| **50** | `Business_Analysis` | `BUSINESS Analysts` | `Gig1/0/1 – 4` | `Gig1/0/10` | 
| **60** | `Testing_Team` | `Testing Team` | `Gig1/0/1 – 3` | `Gig1/0/10` | 
| **70** | `Project_managment` | `Project Management Team` | `Gig1/0/1 – 3` | `Gig1/0/10` | 
| **90** | `servers` | `Server Switch` | `Gig1/0/3 – 4` | `Gig1/0/10` | 
| **100** | `voice` | `CYBER SECURITY Team`, `OPERATION TEAM`, `CENTRAL SWITCH` | `Gig1/0/1` (Sec), `Gig1/0/4` (Op), `Gig1/0/8` (`CENTRAL` to CME) | `Gig1/0/10` (Access), `Gig1/0/2`, `Gig1/0/4` (`CENTRAL`) | 

## 7. Network Devices and Interfaces

| Device | Model | Key Interfaces & Roles | 
| ----- | ----- | ----- | 
| `CENTRAL SWITCH` | Cisco 3650-24PS | `Gig1/0/1–7` & `Gig1/0/10`: 802.1Q Trunks to Access Switches; `Gig1/0/8`: Access VLAN 100 to `CALL MANAGER`; `Gig1/0/24`: Routed L3 port (`no switchport`, `10.10.20.1/30`) to `EDGE ROUTER`; `Vlan10–70, 90, 100`: SVIs | 
| `SE DEVELOPMENT Team` | Cisco 3650-24PS | `Gig1/0/1–5`: VLAN 10 (`PC0–PC4`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/1`) | 
| `CYBER SECURITY Team` | Cisco 3650-24PS | `Gig1/0/1`: Data VLAN 20 + Voice VLAN 100 (`IP Phone0` → `PC5`); `Gig1/0/2–3`: VLAN 20 (`PC6–PC7`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/2`) | 
| `GUI Team` | Cisco 3650-24PS | `Gig1/0/1–4`: VLAN 30 (`PC8–PC11`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/3`) | 
| `OPERATION TEAM` | Cisco 3650-24PS | `Gig1/0/1–3, 5–6`: VLAN 40 (`PC12–PC16`); `Gig1/0/4`: Data VLAN 40 + Voice VLAN 100 (`IP Phone1`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/4`) | 
| `BUSINESS Analysts` | Cisco 3650-24PS | `Gig1/0/1–4`: VLAN 50 (`PC17–PC20`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/5`) | 
| `Testing Team` | Cisco 3650-24PS | `Gig1/0/1–3`: VLAN 60 (`PC21–PC23`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/6`) | 
| `Project Management Team` | Cisco 3650-24PS | `Gig1/0/1–3`: VLAN 70 (`PC24–PC26`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/7`) | 
| `Server Switch` | Cisco 3650-24PS | `Gig1/0/3–4`: VLAN 90 (`Server_1`, `Server_2`); `Gig1/0/10`: Trunk to `CENTRAL` (`Gig1/0/10`) | 
| `CALL MANAGER` | Cisco 2811 | `Fa0/0`: `10.10.100.14/28` (Voice VLAN 100); hosts `telephony-service` for extensions `1001` & `1002` | 
| `EDGE ROUTER` | Cisco 2911 | `Gig0/0`: `10.10.20.2/30` to `CENTRAL SWITCH` (`Gig1/0/24`) | 

## 8. Technologies and Protocols Used

* **IEEE 802.1Q Trunking:** Carries multiple tagged VLANs across switch-to-switch uplinks.

* **Inter-VLAN Routing (SVI):** Layer 3 switching via `ip routing` and `interface vlan` gateways on `CENTRAL SWITCH`.

* **Static Routing:** Default static route (`0.0.0.0/0`) on `CENTRAL SWITCH` and summarized return static route (`10.10.0.0/16`) on `EDGE ROUTER`.

* **DHCP & Option 150:** Dynamic IP allocation for IP Phones with TFTP server discovery pointing to `CALL MANAGER`.

* **Cisco CallManager Express (CME) / SCCP:** VoIP registration (`ephone-dn 1` and `2`) and call routing between extensions `1001` and `1002`.

* **VLSM Subnetting:** `/28` subnets for LAN/Server/Voice segments and `/30` for the point-to-point Core-to-Edge link.

## 9. Configuration Summary

* **`CENTRAL SWITCH`:** Created VLANs `10`–`70`, `90`, and `100`; enabled `ip routing`; configured SVI gateways; set `Gig1/0/1–7` and `Gig1/0/10` as trunks; configured `VOICE_POOL` DHCP with `option 150 ip 10.10.100.14`; assigned `Gig1/0/8` to VLAN 100; converted `Gig1/0/24` with `no switchport` (`10.10.20.1/30`); added default route to `10.10.20.2`.

* **Access Switches:** Created local VLANs, set `Gig1/0/10` as `switchport mode trunk`, and assigned end-device ports with `switchport mode access` (plus `switchport voice vlan 100` on IP Phone ports).

* **`CALL MANAGER` (`2811`):** Configured `Fa0/0` (`10.10.100.14/28`), default route to `10.10.100.1`, `telephony-service` (`ip source-address 10.10.100.14 port 2000`, `auto assign 1 to 5`, `create cnf-files`), and extensions `1001` and `1002`.

* **`EDGE ROUTER` (`2911`):** Configured `Gig0/0` (`10.10.20.2/30`) and return route `ip route 10.10.0.0 255.255.0.0 10.10.20.1`.

*(Full running configurations for every device are stored as `.txt` files inside `configurations/`.)*

## 10. Testing and Verification

* **VLAN & Trunk Verification:** `show vlan brief`, `show interfaces trunk`, and `show interfaces <port> switchport` confirmed active VLANs, trunking uplinks, and dual Data/Voice VLAN assignment on phone ports.

* **SVI & Routing Verification:** `show ip interface brief` confirmed all SVIs transitioned to `up/up` once access ports were active.

* **Cross-VLAN Ping Tests:** Verified ICMP reachability across all department VLANs (`10`–`70`), from `PC5` through `IP Phone0`, to `Server_1` (`10.10.17.2`) and `Server_2` (`10.10.17.3`) in VLAN 90, and to `EDGE ROUTER` (`10.10.20.2`).

* **VoIP Verification:** `show ephone` confirmed `IP Phone0` (`1001`) and `IP Phone1` (`1002`) registered via CME, followed by successful extension-to-extension calls.

## 11. Security Implementation

Baseline device hardening was applied across all switches, `CALL MANAGER`, and `EDGE ROUTER`, and saved to NVRAM (`write memory`):

* **Encrypted Privileged Access:** `enable secret <password>`

* **Password Encryption:** `service password-encryption` to obscure plain-text console and VTY passwords in `running-config`

* **Access Control & Timeouts:** `login` authentication and `exec-timeout 5 0` on `line console 0` and `line vty` (`0 5` / `0 4` on routers, `0 15` on switches)

* **Login Banner:** `banner motd` warning against unauthorized access

## 12. How to Open the .pka File

1. Install **Cisco Packet Tracer** (version 8.x or later recommended).

2. Download or clone this repository and navigate to the `topology/` folder.

3. Double-click the `.pka` (or `.pkt`) file to open it in Cisco Packet Tracer.

4. Use **Fast Forward Time (`>>`)** if needed to let STP and VoIP phone registrations settle, then inspect CLI configs or test pings and VoIP calls.

## 13. Project Learning Outcomes

* Designing scalable enterprise LANs using **VLSM** (`/28` for departments/servers and `/30` for point-to-point links).

* Troubleshooting real-world Layer 2/Layer 3 issues, including SVI `up/down` states, trunk/access port mismatches, `no switchport` on routed switch ports, and initial ARP packet drops.

* Integrating **VoIP (`telephony-service` & DHCP Option 150)** seamlessly with segmented data VLANs.

* Documenting and organizing network engineering projects cleanly for peer review and production-style handoff.
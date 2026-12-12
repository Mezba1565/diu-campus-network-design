# Design document: DIU campus network (prototype)

This document explains **what** the design does and **why**. The exact addresses, ports and commands are generated from [`plan/campus.json`](../plan/campus.json) into:

- [ip-vlan-plan.md](ip-vlan-plan.md): every subnet, gateway, link and loopback
- [dhcp-pools.md](dhcp-pools.md): DHCP scopes
- [cabling.md](cabling.md): device inventory, port-to-port cabling and test endpoints
- [`configs/`](../configs): complete Cisco IOS configuration for every device
- [topology.svg](topology.svg): logical topology diagram

> **Scope and honesty note.** This is an academic design exercise for Daffodil International University's permanent campus (Daffodil Smart City). The building list, user counts and addresses are **assumptions** made for coursework. They do not describe DIU's real production network.

## 1. Requirements (assumed)

| # | Requirement | How the design meets it |
| --- | --- | --- |
| R1 | Connect five building zones (administration, two academic buildings, library, residence halls) and a data centre | Hierarchical core, distribution and access layers; one distribution block per building |
| R2 | Separate user groups: staff, faculty, labs, students, guests, phones, cameras | 15 VLANs with consistent meaning across campus; routed and filtered between groups |
| R3 | No single point of failure in the core or the Internet path | Two ISPs, two edge routers, two core switches, dual uplinks from every building, HSRP, LACP |
| R4 | Campus-wide Wi-Fi for up to ~16,000 student devices, plus staff and guests | Central WLC with lightweight APs; large client subnets in the data centre (/18 for students) |
| R5 | Students must not reach management, office, phone or CCTV networks | Extended ACL `USER-RESTRICT` on every student, lab and student Wi-Fi gateway |
| R6 | Guests get Internet only | `GUEST-RESTRICT` ACL: DHCP and DNS, then no private destinations |
| R7 | Publish the university website safely | DMZ VLAN, static NAT, `DMZ-RESTRICT` ACL stops the DMZ starting connections inwards |
| R8 | Easy to grow and to document | Address scheme `10.<block>.<VLAN>.0`; everything is generated from one JSON plan |

## 2. Architecture

The design uses the classic **three-tier campus model**:

```
             Internet (ISP-A primary, ISP-B backup)
                         │
                EDGE-R1     EDGE-R2          NAT/PAT, anti-spoofing ACL, OSPF default route
                    ╲   ╳   ╱
                CORE-SW1 ═══ CORE-SW2        L3 core + data-centre gateways (HSRP)
                 ╱  │  ╲ ╱  │  ╲   ╲
        DIST-ADMIN … DIST-HALL      DC-SW1   one L3 distribution switch per building
             ║                        │
     ACC-x-1 … ACC-x-n            servers, DMZ, WLC
```

- **Access layer** (Catalyst 2960): user ports, VLAN assignment, voice VLAN, port security, DHCP snooping, BPDU guard. Each access switch has a 2-link **LACP EtherChannel** trunk to its distribution switch.
- **Distribution layer** (Catalyst 3650, one per building; in production a stack or a pair): the **default gateway** for every VLAN in the building, inter-VLAN routing, ACLs, and two **routed /30 uplinks**, one to each core switch.
- **Core layer** (two Catalyst 3650s; in production 9500-class): fast routed transit between buildings, the data centre and the Internet edge. The cores also act as the **gateways for the data-centre and Wi-Fi VLANs**, using HSRP.
- **Internet edge** (two ISR 4331s): one router per ISP, NAT/PAT, static NAT for the website, an anti-spoofing ACL, and injection of a default route into OSPF.

### Why Layer 3 at the distribution layer?

VLANs stop at the building. Between buildings and the core every link is routed, so:

- spanning tree never spans buildings, and a loop or broadcast storm stays inside one building;
- both uplinks are used at the same time (OSPF equal-cost multipath) with no ports blocked by STP;
- failover is decided by OSPF (sub-second with tuned timers or BFD) instead of spanning tree.

## 3. Addressing and VLAN strategy

- `10.0.0.0/8` private space, rule **`10.<block>.<VLAN>.<host>`**:
  - `10.0.0.0/16`: infrastructure (/30 point-to-point links, /32 loopbacks)
  - `10.1.0.0/16`: data centre and all Wi-Fi client VLANs
  - `10.11.0.0/16` … `10.15.0.0/16`: one block per building
- Any address can be read at a glance: `10.14.50.37` is a student device (VLAN 50) in the library (block 14).
- Each building is a single `/16`, so the core only needs **one summary route per building** if the network moves to multi-area OSPF.
- Subnet sizes follow the expected load: `/24` for most VLANs, `/22` for computer labs, `/23` for residence-hall wired ports, and `/21`, `/18` and `/22` for staff, student and guest Wi-Fi.
- `.1` is always the gateway. `.1`–`.10` are reserved (HSRP uses `.1` virtual, `.2` CORE-SW1, `.3` CORE-SW2). DHCP starts at `.11`.
- Public addresses in this repository are RFC 5737 documentation ranges, standing in for real ISP allocations.

VLAN catalogue (IDs are the same in every building):

| VLAN | Name | Who | Where routed |
| --- | --- | --- | --- |
| 10 | MGMT | Network devices | each building + data centre |
| 15 | AP-MGMT | Lightweight access points | each building |
| 20 | ADMIN | Office and administration staff | ADMIN, LIB, HALL |
| 30 | FACULTY | Faculty offices | ADMIN, AB1, AB2 |
| 40 | LAB | Computer labs | AB1, AB2 |
| 50 | STUDENT | Wired student ports | LIB, HALL |
| 60 | VOICE | IP phones | ADMIN, AB1, AB2, LIB |
| 70 | CCTV | Cameras, door controllers | every building |
| 80 | SERVERS | Internal servers | data centre |
| 90 | DMZ | Public website | data centre |
| 112 / 128 / 192 | WIFI-STAFF / -STUDENT / -GUEST | Wireless clients | data centre (tunnelled from APs by the WLC) |
| 99 | NATIVE | Unused native VLAN on trunks | (no IP) |
| 999 | PARKING | Unused, shut-down ports | (no IP) |

## 4. Routing

- **OSPF process 1, area 0** on all routers and multilayer switches, with router IDs taken from `Loopback0` (`10.0.255.0/24`).
- `passive-interface default` with `no passive-interface` only on the routed links, so no OSPF hellos are ever sent to user VLANs.
- **Default route:** each edge router has a static default to its ISP and announces it with `default-information originate` (EDGE-R1 metric 10, EDGE-R2 metric 100). Everyone prefers ISP-A. If ISP-A's link fails, EDGE-R1's static route disappears, it stops originating, and the backup default from EDGE-R2 takes over automatically.
- **Equal-cost multipath:** every distribution switch learns the default route and the other buildings through both cores, and load-shares across both uplinks.

## 5. Redundancy and failure scenarios

| Failure | What happens | Recovery |
| --- | --- | --- |
| ISP-A link or EDGE-R1 down | Default route via EDGE-R1 withdrawn | Traffic exits via EDGE-R2/ISP-B (new NAT address) |
| CORE-SW1 down | OSPF removes it; HSRP on CORE-SW2 becomes active for DC/Wi-Fi VLANs | Buildings keep their CORE-SW2 uplink; servers keep the same gateway IP |
| One building uplink down | OSPF uses the remaining uplink | No user impact beyond reconvergence |
| One EtherChannel member down | Port-channel stays up on the remaining link | No impact; STP does not reconverge |
| Distribution switch down | Building isolated (single box in the prototype) | **Production:** use a 2-member stack (StackWise) or a pair with HSRP/VRRP |

Spanning tree runs **Rapid PVST+**. The distribution switch is the root for its building's VLANs, and CORE-SW1 (primary) and CORE-SW2 (secondary) are the roots for the data-centre VLANs. The STP root is placed on the HSRP active switch so Layer 2 and Layer 3 forwarding paths line up.

## 6. Security

### 6.1 Segmentation policy (ACLs)

| From \ To | MGMT / AP-MGMT | ADMIN | FACULTY | LAB / STUDENT | VOICE / CCTV | SERVERS | DMZ | Internet |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ADMIN, FACULTY, WIFI-STAFF | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| LAB, STUDENT, WIFI-STUDENT | ✘ | ✘ | ✔ | ✔ | ✘ | ✔ | ✔ | ✔ |
| WIFI-GUEST | ✘ | ✘ | ✘ | ✘ | ✘ | DNS only | ✘ | ✔ |
| DMZ | ✘ | replies only | replies only | replies only | ✘ | DNS only | ✔ | ✔ |

- The student policy is one ACL (`USER-RESTRICT`) applied inbound on every restricted gateway. It uses **non-contiguous wildcard masks**: `deny ip any 10.0.20.0 0.255.0.255` matches `10.<any>.20.<any>`, which is the ADMIN VLAN in *every* building. That is why protected VLANs must be `/24` everywhere, and the generator checks this.
- ACLs are stateless. Replies from a restricted VLAN to a protected one are also blocked, so staff cannot open connections *to* student PCs. That is intended.

### 6.2 Device and edge hardening (implemented in the configs)

- Anti-spoofing ACL `EDGE-IN` on the ISP interfaces (drops private and loopback sources).
- NAT/PAT hides all internal addresses; only the website is published (static NAT).
- SSH v2 only, local user, `enable secret`, `service password-encryption`, login banner, no Telnet. The secret `CHANGE-ME-lab-only` is a **placeholder for the lab only**.
- Access ports: `switchport port-security` (sticky, `restrict`), `spanning-tree portfast` + `bpduguard`, unused ports shut down in VLAN 999.
- **DHCP snooping** on every access switch, with only the uplink port-channel trusted, so a rogue DHCP server on a user port is ignored.
- Trunks use an unused native VLAN (99) and explicit allowed lists; VTP is transparent so a mistake cannot delete VLANs campus-wide.

### 6.3 Recommended for production (beyond Packet Tracer)

- A **next-generation firewall pair** between the edge routers and the core, with the DMZ on its own firewall interface instead of a core SVI.
- **802.1X / RADIUS** (with SRV-DIRECTORY) for wired ports, and **WPA3-Enterprise with eduroam** for Wi-Fi.
- Dynamic ARP Inspection and IP Source Guard (they build on DHCP snooping).
- **TACACS+ AAA**, SNMPv3, Syslog, NetFlow and NTP authentication, with management reachable only from a jump host.
- **BGP with a provider-independent prefix** for real dual-homing (see §9).

## 7. Wireless

- One **WLC** (WLC-2504 in Packet Tracer; a 9800 controller in production) in the data centre. Lightweight APs in every building sit in VLAN 15 and build CAPWAP tunnels to it. DHCP gives the APs the controller's address (option 43; the *WLC address* field in Packet Tracer).
- Client traffic is tunnelled to the data centre and dropped into a central VLAN per SSID, so a user keeps the same IP while roaming across campus:

| SSID | VLAN | Subnet | Notes |
| --- | --- | --- | --- |
| DIU-Staff | 112 | 10.1.112.0/21 | Full internal access |
| DIU-Student | 128 | 10.1.128.0/18 | Same restrictions as labs (`USER-RESTRICT`) |
| DIU-Guest | 192 | 10.1.192.0/22 | Internet only (`GUEST-RESTRICT`); add a captive portal in production |

Large wireless subnets are fine behind a WLC because the controller answers ARP for clients (proxy ARP) and suppresses broadcasts.

## 8. Voice, QoS and services

- IP phones use the **voice VLAN** (60) on the same port as the PC, so a phone and a computer can share one cable drop.
- Production QoS: trust DSCP on phone ports (`auto qos voip cisco-phone`), give EF (DSCP 46) a priority queue on uplinks, and limit guest Wi-Fi bandwidth on the WLC. Packet Tracer simulates little of this, so the configs leave it out.
- Central services in VLAN 80: DHCP and DNS (10.1.80.10), directory (10.1.80.11), ERP and portal (10.1.80.20), LMS (10.1.80.21), NMS, Syslog and NTP (10.1.80.30), CCTV recorder (10.1.80.40). Every gateway relays DHCP to 10.1.80.10 with `ip helper-address`.

## 9. Known limitations

1. **Dual-ISP inbound traffic.** The website is published on both ISPs, but replies always leave by the preferred default route (ISP-A). A visitor who arrives via ISP-B gets a reply translated to the ISP-A address and the session fails. In practice, publish the website in DNS on the ISP-A address only, and switch DNS during an ISP-A outage. The real fix is BGP with a provider-independent prefix, or a firewall with per-ISP return routing.
2. **Single distribution switch per building** in the prototype (see §5).
3. **Packet Tracer DHCP relay with HSRP.** See the note in [dhcp-pools.md](dhcp-pools.md).
4. Packet Tracer does not support every IOS command (some optional lines such as `logging host` may be rejected on some versions). The configs mark such lines as optional.

## 10. Bill of materials (prototype → production)

| Role | Qty | Packet Tracer model | Suggested production class |
| --- | --- | --- | --- |
| Edge router | 2 | ISR 4331 | ISR 4451 / Catalyst 8300, or the firewall pair itself |
| Core switch | 2 | Catalyst 3650-24PS | Catalyst 9500 (40/100G) |
| Distribution switch | 5 | Catalyst 3650-24PS | Catalyst 9300 stack (2 members) |
| Access switch | 10 (2 per building) | Catalyst 2960-24TT | Catalyst 9200/9300 48-port PoE+, sized per floor |
| Data-centre switch | 1 | Catalyst 2960-24TT | Catalyst 9300 / Nexus 10G |
| Wireless controller | 1 | WLC-2504 | Catalyst 9800 (HA pair) |
| Servers | 7 | Server-PT | Virtualised on a hypervisor cluster |

Test and verification steps are in the [Packet Tracer build guide](packet-tracer-guide.md#7-verify).

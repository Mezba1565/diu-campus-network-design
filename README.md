# DIU Campus Network Design (Prototype)

A complete network design for a university campus, modelled on **Daffodil International University's** permanent campus (Daffodil Smart City). It includes a topology diagram, an IP addressing and VLAN plan, design documentation, and ready-to-paste **Cisco IOS configurations** for every device, all generated from one editable plan file.

![Logical topology of the DIU campus network](docs/topology.svg)

> **DIU course:** CSE-321 / CSE-322 — *Computer Networks* (theory and lab), Daffodil International University.
> This project was rebuilt in 2026 with AI assistance.
>
> *Academic prototype.* Building names, sizes and addresses are assumptions made for coursework. They do not describe DIU's real production network.

**Full guide: [GUIDE.md](GUIDE.md)**. It explains how the project was built (tools, structure, main steps, design choices) and gives a step-by-step guide to using it offline, from reading the design to building the lab in Packet Tracer.

## What's inside

| Deliverable | File |
| --- | --- |
| Logical topology diagram | [docs/topology.svg](docs/topology.svg) |
| Design document: requirements, architecture, routing, redundancy, security, wireless, limitations, bill of materials | [docs/design.md](docs/design.md) |
| IP addressing and VLAN plan: every subnet, gateway, DHCP range, /30 link and loopback | [docs/ip-vlan-plan.md](docs/ip-vlan-plan.md), [plan/ip-plan.csv](plan/ip-plan.csv) |
| DHCP scopes | [docs/dhcp-pools.md](docs/dhcp-pools.md) |
| Device inventory, port-to-port cabling and test endpoints | [docs/cabling.md](docs/cabling.md) |
| Cisco IOS configurations (20 campus devices + 2 lab ISP routers) | [configs/](configs) |
| Step-by-step Packet Tracer build and verification guide | [docs/packet-tracer-guide.md](docs/packet-tracer-guide.md) |
| The single source of truth, and the generator | [plan/campus.json](plan/campus.json), [tools/generate.py](tools/generate.py) |

> **About the Packet Tracer file.** A `.pkt` file can only be created by Cisco Packet Tracer itself, and it wasn't available when this repository was built. The [build guide](docs/packet-tracer-guide.md) and the per-device configs let you rebuild the lab in Packet Tracer 8.2+. Save it into [`packet-tracer/`](packet-tracer) when done.

## Design at a glance

- **Three-tier hierarchy:** two core switches, one Layer 3 distribution switch per building, and access switches per floor.
- **Five building blocks** (Administration, Academic Buildings 1 and 2, Library, Residence Halls) plus a **data centre**.
- **Addressing rule `10.<block>.<VLAN>.<host>`**: `10.14.50.37` is VLAN 50 (STUDENT) in block 14 (Library). Each building is one `/16`, ready for route summarisation.
- **15 VLANs** with the same meaning everywhere: management, AP management, admin, faculty, labs, students, voice, CCTV, servers, DMZ, and staff, student and guest Wi-Fi.
- **Routing:** OSPF area 0, passive interfaces by default, loopback router IDs, and a default route injected by the edge routers (primary/backup metrics).
- **High availability:** two ISPs, two edge routers, two core switches with **HSRP**, two routed uplinks per building (ECMP), and 2-link **LACP** EtherChannels to every access switch.
- **Security:** inter-VLAN ACLs (students and guests isolated from management, office, phone and CCTV networks), DMZ with static NAT, edge anti-spoofing ACL, DHCP snooping, port security, BPDU guard, SSH-only management, parked unused ports.
- **Wireless:** central WLC with lightweight APs, and three SSIDs (*DIU-Staff*, *DIU-Student*, *DIU-Guest*) mapped to central VLANs.

| Block | Range | Purpose |
| --- | --- | --- |
| Infrastructure | `10.0.0.0/16` | /30 links, /32 loopbacks |
| Data centre + Wi-Fi | `10.1.0.0/16` | servers, DMZ, management, Wi-Fi clients |
| ADMIN / AB1 / AB2 / LIB / HALL | `10.11–15.0.0/16` | one block per building |
| Internet (lab) | RFC 5737 documentation ranges | ISP links, public NAT addresses |

## How to use it

### Read the design

Start with [docs/design.md](docs/design.md), then look things up in [docs/ip-vlan-plan.md](docs/ip-vlan-plan.md). All docs are Markdown and render directly on GitHub.

### Build the lab in Cisco Packet Tracer

Follow [docs/packet-tracer-guide.md](docs/packet-tracer-guide.md):

1. Place the devices and cable them as listed in [docs/cabling.md](docs/cabling.md).
2. Paste each file from [configs/](configs) into the matching device's CLI.
3. Set up the DHCP/DNS server from [docs/dhcp-pools.md](docs/dhcp-pools.md).
4. Run the 16 verification tests: OSPF, HSRP, EtherChannel, DHCP, ACL isolation, NAT, ISP and core failover, port security and SSH.

### Change the design and regenerate everything

Requires **Python 3.9+**, standard library only. Nothing to install.

```bash
git clone https://github.com/Mezba1565/diu-campus-network-design.git
cd diu-campus-network-design
python tools/generate.py --check   # validate the plan only
python tools/generate.py           # rewrite configs/, docs tables, diagram and CSV
```

The generator checks the plan before writing anything: subnet alignment with the VLAN octet, overlapping ranges, ACL-protected VLANs being `/24`, port ranges, server addresses inside their VLANs, and port and building limits. Hand-written files (`README.md`, `docs/design.md`, `docs/packet-tracer-guide.md`) are never overwritten.

## Project structure

```
diu-campus-network-design/
├── plan/
│   ├── campus.json          # ← edit this: VLANs, buildings, port maps, servers, ISPs
│   └── ip-plan.csv          # generated: all subnets for Excel / Google Sheets
├── tools/generate.py        # validator + generator (configs, docs, SVG diagram)
├── configs/                 # generated IOS configs, one file per device
│   └── lab-internet/        # ISP routers that simulate the Internet in the lab
├── docs/
│   ├── design.md            # design rationale (hand-written)
│   ├── packet-tracer-guide.md
│   ├── topology.svg         # generated diagram
│   ├── ip-vlan-plan.md      # generated
│   ├── dhcp-pools.md        # generated
│   └── cabling.md           # generated
└── packet-tracer/           # put the finished .pkt here
```

## Develop it further

- **Add a building:** copy a building entry in `plan/campus.json`, give it a new `id` (e.g. `16`) and `code`, then run the generator. You get the new configs, core interfaces, docs and diagram.
- **Multi-area OSPF:** make each building its own area with `area <id> range 10.<id>.0.0 255.255.0.0` on the distribution switch, so the core carries one route per building.
- **IPv6 dual-stack:** a `/48` per campus with `/64` per VLAN, using the same scheme (`2001:db8:<block><vlan>::/64` in the documentation prefix), plus OSPFv3 and DHCPv6/SLAAC.
- **Security:** a firewall pair between edge and core, 802.1X with RADIUS, Dynamic ARP Inspection, WPA3-Enterprise and eduroam, TACACS+, and SNMPv3.
- **Automation:** push the generated configs with Netmiko, Nornir or Ansible, and back them up to Git. Add pyATS or Batfish tests for the verification checklist.
- **Monitoring:** Zabbix or LibreNMS on SRV-NMS, with NetFlow from the distribution switches.
- **Commit the `.pkt` file** once built, and record a short demo GIF of the failover tests for this README.

## License

[MIT](LICENSE) © 2026 Mezba1565

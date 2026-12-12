# Guide: how the DIU campus network design was built, and how to use it offline

This guide has two parts. **Part 1** explains how the project was made: the tools, the structure, the
main steps and why the design looks the way it does. **Part 2** is a step-by-step guide to installing,
running and using everything on a computer with no internet connection, including building the lab in
Cisco Packet Tracer.

> **DIU course:** CSE-321 / CSE-322 — *Computer Networks*, Daffodil International University.
> This project was rebuilt in 2026 with AI assistance.
>
> *Academic prototype.* Building names, sizes and addresses are assumptions made for coursework. They do
> not describe DIU's real production network.

Contents

- [Part 1: How it was built](#part-1-how-it-was-built)
  - [Tools](#tools)
  - [Structure](#structure)
  - [Main steps](#main-steps)
  - [Design choices](#design-choices)
  - [About the Packet Tracer (.pkt) file](#about-the-packet-tracer-pkt-file)
- [Part 2: Install, run and use it offline](#part-2-install-run-and-use-it-offline)
  - [Step 1: Get the project](#step-1-get-the-project)
  - [Step 2: Read the design offline](#step-2-read-the-design-offline)
  - [Step 3: Install Python (only to change the design)](#step-3-install-python-only-to-change-the-design)
  - [Step 4: Change the plan and regenerate](#step-4-change-the-plan-and-regenerate)
  - [Step 5: Build the lab in Cisco Packet Tracer](#step-5-build-the-lab-in-cisco-packet-tracer)
  - [Step 6: Save and share the .pkt file](#step-6-save-and-share-the-pkt-file)
  - [Troubleshooting](#troubleshooting)

---

## Part 1: How it was built

### Tools

| Tool | Used for |
| --- | --- |
| **Python 3** (standard library only) | `tools/generate.py`: checks the plan and writes every config, table and the diagram. |
| **JSON** | `plan/campus.json`: the single file that describes the whole network. |
| **Cisco IOS** command syntax | The device configurations, written for the models in Cisco Packet Tracer 8.2+: ISR 4331 routers, Catalyst 3650-24PS multilayer switches, Catalyst 2960-24TT access switches and a WLC-2504. |
| **Markdown** | All documentation (it reads well as plain text and renders on GitHub). |
| **SVG** | The topology diagram, drawn by the generator, so it always matches the plan. |
| **CSV** | The IP plan for Excel or Google Sheets. |
| **Git and GitHub** | Version control and hosting. |

### Structure

```
diu-campus-network-design/
├── plan/
│   ├── campus.json          # the plan: VLANs, buildings, port maps, servers, ISPs  ← you edit this
│   └── ip-plan.csv          # generated: every subnet, for spreadsheets
├── tools/generate.py        # validator + generator
├── configs/                 # generated: one Cisco IOS config per device (20 files)
│   └── lab-internet/        # generated: two ISP routers that stand in for the Internet in the lab
├── docs/
│   ├── design.md            # hand-written: requirements, architecture, the reasons behind it
│   ├── packet-tracer-guide.md  # hand-written: build and test the lab step by step
│   ├── ip-vlan-plan.md      # generated: subnets, gateways, links, loopbacks
│   ├── dhcp-pools.md        # generated: DHCP scopes to enter in the server
│   ├── cabling.md           # generated: device inventory, 49 cables port by port, test PCs
│   └── topology.svg         # generated: logical topology diagram
└── packet-tracer/           # the place for the finished diu-campus-network.pkt
```

**Generated** files are rewritten every time the generator runs. They carry a note saying so at the
top. **Hand-written** files (`README.md`, `GUIDE.md`, `docs/design.md`, `docs/packet-tracer-guide.md`)
are never touched by the generator.

### Main steps

1. **Requirements.** Eight requirements were assumed for a university campus: five building zones and
   a data centre, separate user groups, no single point of failure, campus-wide Wi-Fi, students kept
   away from management networks, Internet-only guests, a safely published website, and easy growth.
   They are listed in `docs/design.md` with the part of the design that meets each one.
2. **Architecture.** The classic three-tier campus model was chosen: access switches on each floor,
   one Layer 3 distribution switch per building, two core switches, and two Internet edge routers
   connected to two different ISPs.
3. **Addressing rule.** Every address follows `10.<block>.<VLAN>.<host>`. The data centre and Wi-Fi
   use block 1, the buildings use blocks 11–15, and block 0 holds the point-to-point links and
   loopbacks. `10.14.50.37` can be read at a glance: library (14), student VLAN (50).
4. **VLAN catalogue.** 15 VLANs, with the same number meaning the same thing in every building
   (management, AP management, admin, faculty, labs, students, voice, CCTV, servers, DMZ, and staff,
   student and guest Wi-Fi). Subnet sizes follow the expected number of users.
5. **The plan file.** All of this went into `plan/campus.json`: VLANs, buildings with their access
   switch counts and port maps, servers, ISPs and the public addresses.
6. **The validator.** Before writing anything, `generate.py` checks the plan: subnets match their VLAN
   number, no ranges overlap, the ACL-protected VLANs are `/24`, servers sit inside their VLANs, and
   the port and building counts fit the hardware. If anything is wrong it lists the problems and stops.
7. **The config generator.** One function per device role (edge router, core switch, data-centre
   switch, distribution switch, access switch, lab ISP) builds the full IOS configuration: interfaces,
   VLANs, trunks, EtherChannels, OSPF, HSRP, DHCP relay, ACLs, NAT, SSH and port security.
8. **Documentation and diagram.** The same plan produces the address tables, DHCP scopes, the cable
   list with exact port numbers, the CSV and the SVG diagram. Because everything comes from one source,
   the configs, tables and drawing can never disagree.
9. **The written design.** `docs/design.md` explains the reasons: architecture, routing, redundancy,
   security, wireless, limitations and a bill of materials.
10. **The lab guide.** `docs/packet-tracer-guide.md` turns the design into a lab: where to find each
    device in Packet Tracer, the paste order, server setup, wireless, and 16 verification tests
    (OSPF, HSRP, EtherChannel, DHCP, ACL isolation, NAT, ISP and core failover, port security, SSH).
11. **Checks.** The generator was run repeatedly to confirm that the plan validates and that a second
    run produces exactly the same files.

### Design choices

| Choice | Why |
| --- | --- |
| **Layer 3 at the distribution layer** | VLANs stop at the building. Spanning tree never crosses buildings, so a loop stays local, and both uplinks are used at once through OSPF equal-cost routing instead of one being blocked by STP. |
| **Single-area OSPF** with passive interfaces by default | Simple to configure and to explain in a lab. Each building is one `/16`, so moving to multi-area OSPF with one summary per building is easy later. |
| **HSRP on the core** for the data-centre and Wi-Fi VLANs | Servers and wireless users keep their gateway if one core switch fails. |
| **LACP EtherChannel** (2 links) to every access switch | More bandwidth and no outage if one cable fails. |
| **Two ISPs and two edge routers** | The default route comes from EDGE-R1 (primary) with EDGE-R2 as backup, so the Internet stays up if one ISP or router fails. |
| **Stateless ACLs** at the student, lab and guest gateways | Students and guests cannot reach management, office, phone or CCTV networks. The DMZ cannot open connections inwards. |
| **RFC 5737 documentation addresses** for the "public" side | Safe example addresses that do not belong to any real network. |
| **Generated, not hand-typed, configs** | 20 devices with hundreds of lines each would be easy to get wrong by hand. Changing the plan and re-running the script updates everything consistently. |
| **Lab-only password placeholder** | The configs use the clearly fake secret `CHANGE-ME-lab-only`. Real passwords never belong in a public repository. |

### About the Packet Tracer (.pkt) file

A `.pkt` file is a binary format that only Cisco Packet Tracer can create. Packet Tracer was not
installed on the computer used to build this repository, so the repository has no `.pkt` file yet.
Everything needed to make one is here: every device has a ready-to-paste config, and the build guide
lists every step. Step 5 below shows how to build it.

---

## Part 2: Install, run and use it offline

Everything in this repository is plain text (Markdown, JSON, CSV, SVG and Cisco configs). Nothing in it
needs the internet.

### Step 1: Get the project

Choose one:

- **With Git:** `git clone https://github.com/Mezba1565/diu-campus-network-design.git`
- **Without Git:** on the GitHub page click **Code → Download ZIP**, then unzip it.
- **No internet on the target computer:** do either of the above on a computer that is online, then
  copy the folder over with a USB stick.

### Step 2: Read the design offline

You need no special software to read the design:

1. **Diagram:** double-click `docs/topology.svg`. It opens in any web browser, without internet.
2. **Documents:** open the `.md` files in any text editor. For nicely formatted pages, open the folder
   in **VS Code** and press **Ctrl+Shift+V** on a Markdown file for the preview.
3. **IP plan as a table:** open `plan/ip-plan.csv` in Excel or LibreOffice Calc.
4. **Configs:** open any file in `configs/` in a text editor.

A good reading order:

1. `docs/design.md`: what the network does and why.
2. `docs/topology.svg`: the picture of it.
3. `docs/ip-vlan-plan.md` and `docs/dhcp-pools.md`: the addresses.
4. `docs/cabling.md`: which port connects to which.
5. One building's configs, for example `configs/DIST-AB1.txt` and `configs/ACC-AB1-1.txt`.

### Step 3: Install Python (only to change the design)

Reading the design and building the lab do not need Python. You only need it to change the plan and
regenerate the files.

1. Install **Python 3.9 or newer** from [python.org](https://www.python.org/downloads/). For a computer
   with no internet, download the installer on another computer and copy it over.
2. On Windows, tick **"Add python.exe to PATH"** in the installer.
3. Nothing else to install: the generator uses only Python's standard library.

### Step 4: Change the plan and regenerate

1. Open a terminal (PowerShell on Windows) in the project folder.
2. Check that the current plan is valid:

   ```bash
   python tools/generate.py --check
   ```

   It prints `Plan OK: 5 buildings, 35 subnets, no overlaps.`
3. Edit `plan/campus.json`. For example, to add a building, copy one entry in `"buildings"`, give it a
   new `id` (such as `16`) and a new `code`, and set its `access_switches`.
4. Validate again with `--check`. If something is wrong, it lists each problem, and nothing is written.
5. Regenerate everything:

   ```bash
   python tools/generate.py
   ```

   It prints how many configs, cables and docs it wrote. The configs, tables, CSV and diagram now
   match the new plan, and configs of devices that no longer exist are removed.
6. If you use Git, check what changed with `git diff`, then commit.

### Step 5: Build the lab in Cisco Packet Tracer

**Getting Packet Tracer.** Packet Tracer is free from Cisco Networking Academy, but downloading it needs
a free account and an internet connection. Packet Tracer may also ask you to sign in when it starts.
After that, building and testing the lab works offline. Use version **8.2 or newer**.

**Building the lab.** Follow [docs/packet-tracer-guide.md](docs/packet-tracer-guide.md). In short:

1. **(Optional) Start small.** Build one building plus the core first (the guide lists the devices).
   The configs work unchanged, and interfaces to missing devices simply stay down.
2. **Place the devices** listed in the inventory in `docs/cabling.md`. Set each display name to the
   hostname, for example `DIST-AB1`.
3. **Add power supplies** to all seven Catalyst 3650 switches (*Physical* tab → drag
   **AC-POWER-SUPPLY** into the empty slot). Without this their ports stay red.
4. **Cable everything** exactly as in the cable table in `docs/cabling.md`. Port numbers matter,
   because the configs refer to them.
5. **Paste the configs** in this order: the two ISP routers, the edge routers, the core switches,
   DC-SW1, the distribution switches, then the access switches. For each device: *CLI* tab, answer
   `no` to the setup dialog, then paste the whole matching file from `configs/`.
6. **Set up the servers**: the DHCP pools from `docs/dhcp-pools.md` and the DNS records on
   SRV-DHCP-DNS. Switch DHCP **off** on every other server.
7. **(Optional) Wireless**: the WLC and three SSIDs, as described in the guide.
8. **Add the test PCs** from `docs/cabling.md` and set them to DHCP.
9. **Run the 16 verification tests** in the guide's table, for example `show ip ospf neighbor`,
   `show standby brief`, pings that must succeed or fail, and the ISP and core failover tests.

Expect about 1–2 hours for the full campus, or about 30 minutes for the small version.

### Step 6: Save and share the .pkt file

1. In Packet Tracer, choose **File → Save As** and save it as
   `packet-tracer/diu-campus-network.pkt` inside this project.
2. Commit and push it, so others can open the finished lab with one click:

   ```bash
   git add packet-tracer/diu-campus-network.pkt
   git commit -m "Add the Packet Tracer lab"
   git push
   ```

3. Then remove the "no .pkt yet" notes from `README.md` and `docs/packet-tracer-guide.md`.

### Troubleshooting

| Problem | What to do |
| --- | --- |
| `generate.py` lists problems in `campus.json` | Each line says where the problem is and what is wrong, such as an overlap or a subnet that does not match its VLAN. Fix it and run `--check` again. |
| `python` is not recognised | Install Python with "Add python.exe to PATH" ticked, then open a new terminal. |
| Catalyst 3650 ports stay red in Packet Tracer | Add the power supply (Step 5, point 3). |
| A PC gets a `169.254.x.x` address | The DHCP service or its pool is missing on SRV-DHCP-DNS, or another server still has DHCP on. |
| A pasted line shows `% Invalid input` under *Optional* | Your Packet Tracer version does not support that command. It is safe to ignore. |
| More problems | See the troubleshooting table at the end of `docs/packet-tracer-guide.md`. |

# Building the design in Cisco Packet Tracer

There is no `.pkt` file in this repository yet. A `.pkt` is a binary file that only Cisco Packet Tracer can create, and Packet Tracer was not available when this repository was generated. Instead, everything needed to build the lab is here. Every device has a ready-to-paste configuration, so the build is mostly placing devices, cabling and pasting. Expect about **1–2 hours** for the full campus, or about 30 minutes for a reduced version (see [step 0](#0-optional-build-a-smaller-version-first)).

**You need:** Cisco Packet Tracer **8.2 or newer** (free from Cisco Networking Academy / Skills for All).

## 0. Optional: build a smaller version first

To learn the design step by step, start with: ISP-A, EDGE-R1, CORE-SW1, CORE-SW2, DC-SW1, SRV-DHCP-DNS, INTERNET-SRV, one building (DIST-AB1 with ACC-AB1-1), and two PCs. The configs work unchanged. Interfaces pointing at devices that aren't there simply stay down.

## 1. Place the devices

Use the inventory in [cabling.md](cabling.md#inventory). For each device, set the **display name** to the hostname (e.g. `DIST-AB1`). That makes the cabling table easy to follow.

| Device | Where to find it in Packet Tracer |
| --- | --- |
| ISR4331 | Network Devices → Routers → 4331 |
| 3650-24PS | Network Devices → Switches → 3650-24PS |
| 2960-24TT | Network Devices → Switches → 2960 |
| WLC-2504 | Network Devices → Wireless Devices → WLC-2504 |
| Server-PT / PC-PT | End Devices |

> ⚠️ **Catalyst 3650 power supply.** A new 3650-24PS has no power supply. Open the switch → *Physical* tab → drag **AC-POWER-SUPPLY** into the empty slot on the back. Do this for all seven 3650s before cabling.

## 2. Cable everything

Follow the [cable table](cabling.md#cables) exactly: the port numbers matter because the configurations refer to them. Use the cable type in the table: **Copper Cross-Over** for switch↔switch, router↔router and router↔server, and **Copper Straight-Through** for everything else.

Tip: hold **Ctrl** while picking a cable type to place several cables of the same type in a row.

## 3. Paste the configurations

Paste in this order, so each device's neighbours are already running:

1. `configs/lab-internet/ISP-A.txt`, `ISP-B.txt`
2. `EDGE-R1.txt`, `EDGE-R2.txt`
3. `CORE-SW1.txt`, `CORE-SW2.txt`
4. `DC-SW1.txt`
5. every `DIST-*.txt`
6. every `ACC-*.txt`

For each device:

1. Click the device → **CLI** tab. If asked *"Would you like to enter the initial configuration dialog?"*, type `no` and press Enter.
2. Open the matching `.txt` file, copy **all** of it, and paste it into the CLI window (right-click → Paste, or Ctrl+V).
3. Wait until the prompt returns, then press Enter once.

Notes:

- Lines that begin with `!` are comments; IOS ignores them.
- If a line under **"Optional"** shows `% Invalid input`, your Packet Tracer version does not support it. It is safe to ignore.
- `crypto key generate rsa general-keys modulus 2048` can take a few seconds. If your version prompts for the key size, type `2048`.
- To paste a config again later, you will be asked for the enable secret, which is `CHANGE-ME-lab-only` in these lab files.

## 4. Configure the servers

For each server: *Desktop → IP Configuration*, then set the static address, mask, gateway and DNS from the [test endpoints table](cabling.md#test-endpoints).

**SRV-DHCP-DNS (10.1.80.10)**

- *Services → DHCP*: switch the service **On**, then add one pool per row of [dhcp-pools.md](dhcp-pools.md) (name, default gateway, DNS `10.1.80.10`, start IP, mask, max users, and the WLC address for AP pools). Delete or disable the default `serverPool`.
- *Services → DNS*: switch **On** and add A records, for example:

  | Name | Address |
  | --- | --- |
  | `portal.diu-campus.lab` | 10.1.80.20 |
  | `lms.diu-campus.lab` | 10.1.80.21 |
  | `www.diu-campus.lab` | 10.1.90.10 |
  | `test.internet` | 192.0.2.10 |

- On **every other server**, switch *Services → DHCP* **off**. Packet Tracer servers have DHCP on by default, and a second DHCP server would conflict.

**SRV-LMS, SRV-ERP, DMZ-WEB, INTERNET-SRV**: leave *Services → HTTP* on and, if you like, edit `index.html` so each page says which server it is. That makes the tests below easy to read.

## 5. Wireless (optional)

1. **WLC-1:** *Config → Management* (or the GUI from a PC on VLAN 10 at `https://10.1.10.20`): address `10.1.10.20/24`, gateway `10.1.10.1`, management VLAN untagged.
2. Create dynamic interfaces for VLAN 112, 128 and 192 (addresses `.4` in each subnet, gateways `.1`, DHCP server `10.1.80.10`).
3. Create WLANs **DIU-Staff** → VLAN 112, **DIU-Student** → VLAN 128 and **DIU-Guest** → VLAN 192, each with WPA2-PSK in the lab.
4. Connect **LAP-PT** or **3702i** access points to the AP ports (Fa0/19–20 on ACC-ADMIN, AB1 and AB2; Fa0/17–20 on LIB and HALL). They get an address from the AP-MGMT pool, find the WLC through the WLC-address option, and join it.
5. Give a laptop a wireless NIC (*Physical* tab: power off, swap the module, power on), then connect it to an SSID.

## 6. Test endpoints

Add the PCs listed in [test endpoints](cabling.md#test-endpoints) and set *IP Configuration* to **DHCP**. Each PC should get an address from its VLAN (e.g. `10.12.40.11` for `PC-AB1-LAB`).

## 7. Verify

| # | Check | Command / action | Expected result |
| --- | --- | --- | --- |
| 1 | OSPF adjacencies | `show ip ospf neighbor` on CORE-SW1 | 8 neighbours in `FULL` state: 2 edge routers, CORE-SW2 and 5 distribution switches |
| 2 | Default route | `show ip route 0.0.0.0` on DIST-AB1 | `O*E2` via **both** cores, learned from EDGE-R1 (metric 10) |
| 3 | HSRP | `show standby brief` on CORE-SW1 / CORE-SW2 | CORE-SW1 *Active*, CORE-SW2 *Standby*, for VLANs 10, 80, 90, 112, 128 and 192 |
| 4 | EtherChannel | `show etherchannel summary` on DIST-AB1 | `Po1(SU)` and `Po2(SU)` with both members flagged `(P)` |
| 5 | Spanning tree | `show spanning-tree vlan 40` on ACC-AB1-1 | Root bridge is DIST-AB1; Port-channel1 is the root port |
| 6 | DHCP | PC-AB1-LAB → *ipconfig* | `10.12.40.x`, gateway `10.12.40.1`, DNS `10.1.80.10` |
| 7 | Inter-building routing | PC-AB1-LAB → `ping 10.1.80.21` (LMS) | Replies |
| 8 | Student isolation (ACL) | PC-AB1-LAB → `ping 10.11.20.11` (an ADMIN PC) | *Destination host unreachable*; hit counters rise in `show access-lists USER-RESTRICT` on DIST-AB1 |
| 9 | Staff access | PC-ADMIN-ADMIN → `ping 10.12.40.11` | Requests reach the lab PC but replies are dropped (ACLs are stateless) |
| 10 | Internet + NAT | PC-AB1-LAB → `ping 192.0.2.10`, browse `http://192.0.2.10` | Works; `show ip nat translations` on EDGE-R1 shows the 203.0.113.2 mapping |
| 11 | Published website | INTERNET-SRV → browse `http://203.0.113.70` | DMZ-WEB page |
| 12 | DMZ cannot start connections | DMZ-WEB → `ping 10.1.80.21` | Fails (DMZ-RESTRICT); `ping 192.0.2.10` works |
| 13 | ISP failover | `shutdown` on EDGE-R1 Gi0/0/0, then repeat test 10 | Still works, now translated to 198.51.100.2 on EDGE-R2 |
| 14 | Core failover | Power off CORE-SW1, then ping 10.1.80.10 from a PC | A few drops, then replies; CORE-SW2 becomes HSRP *Active* |
| 15 | Port security | Plug a third PC into a hub on a lab port | `show port-security interface Fa0/7` shows violations; the extra MAC is dropped |
| 16 | SSH | From PC-ADMIN-ADMIN: `ssh -l netadmin 10.11.10.1` | Login works; `telnet 10.11.10.1` is refused |

Tip: Packet Tracer's **Simulation** mode (with only ICMP/DHCP selected in the event list filter) shows each packet hop by hop, which is handy for explaining tests 7, 8 and 13.

## 8. Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| 3650 ports stay red | No power supply: see step 1 |
| `Po1(SD)` / members `(I)` or `(s)` | The two sides don't match: check both ports are trunks with the same allowed VLANs and `channel-group … mode active` |
| PC gets `169.254.x.x` | DHCP service off or missing pool on SRV-DHCP-DNS; pool gateway must equal the VLAN gateway; check `ip helper-address` on the SVI; on the access switch, `ip dhcp snooping trust` must be on the uplink |
| OSPF neighbour missing | Interface still `passive`, a /30 typo, or the cable is on the wrong port: compare with [cabling.md](cabling.md) |
| Internet unreachable but OSPF fine | `show ip nat translations` empty → check `ip nat inside` / `outside` on EDGE-R1, and the ISP routers have their routes |
| SSH refused | RSA keys missing (`show crypto key mypubkey rsa`), or `ip domain-name` not set before key generation |

## 9. Save your work

Save the finished lab as `packet-tracer/diu-campus-network.pkt` and commit it. That gives later readers a one-click demo, and you can then remove the "no .pkt yet" note from the README.

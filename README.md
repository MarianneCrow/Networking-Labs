# Networking & Packet Analysis Labs

Hands-on network traffic captures, protocol analysis, and host firewall configurations completed during my Information Technology and Cybersecurity coursework.

---

## Lab 01: Capturing and Analyzing Local vs. Remote ICMP Traffic

* **Full Lab Report & Packet Captures:** [View Sanitized PDF](./wireshark-icmp-packet-analysis.pdf)
* **Tools Used:** Wireshark, Windows Command Prompt (`ipconfig`, `ping`), Windows Defender Firewall with Advanced Security

### Objective
Capture and inspect Internet Control Message Protocol (ICMP) echo requests and replies to observe how Layer 2 Ethernet frames and Layer 3 IPv4 packets operate across local and remote networks.

### Key Findings

| Target Host | Destination IPv4 (Layer 3) | Destination MAC (Layer 2) | Traffic Scope |
| :--- | :--- | :--- | :--- |
| **Default Gateway** | `192.168.1.1` | `3c:37:86:XX:XX:XX` (Netgear) | Local LAN |
| **https://yahoo.com** | `74.6.231.20` | `3c:37:86:XX:XX:XX` (Netgear) | Remote WAN |
| **https://cisco.com** | `72.163.4.185` | `3c:37:86:XX:XX:XX` (Netgear) | Remote WAN |
| **www.google.com** | `142.251.34.206` | `3c:37:86:XX:XX:XX` (Netgear) | Remote WAN |

* **ARP Resolution:** Verified how a workstation checks its local ARP cache and broadcasts an ARP request to resolve the physical MAC address of the default gateway (`192.168.1.1`) before encapsulating outbound frames.
* **Hop-by-Hop vs. End-to-End Addressing:** Confirmed that public destination IPv4 addresses change for every remote web server, while the Layer 2 destination MAC address stays fixed on the local default gateway router (`3c:37:86:XX:XX:XX`).
* **Host Firewall Hardening:** Created a custom inbound ICMPv4 rule in Windows Defender Firewall to allow echo replies during testing, then disabled the rule immediately afterward to maintain host security.
---

## Lab 02: Examining Switch MAC Address Tables & ARP Resolution

* **Full Lab Report & Packet Tracer Captures:** [View Lab Report (PDF)](./switch-mac-address-table.pdf)
* **Tools Used:** Cisco Packet Tracer, Cisco IOS CLI (`show mac address-table`, `clear mac address-table dynamic`, `show interface`), Windows Command Prompt (`arp -a`, `ping`)

### Objective
Build a multi-switch topology using Cisco Catalyst 2960 switches and inspect how Layer 2 switches dynamically learn, age, and map host MAC addresses to physical switch ports alongside host ARP caches.

### Key Findings

| Device | Interface | IPv4 Address | Simulated MAC Address | Learned on S2 Port |
| :--- | :--- | :--- | :--- | :--- |
| **PC-A** | NIC | `192.168.20.1` | `0001.c9ea.cb21` | `Fa0/1` (Trunk/Uplink) |
| **PC-B** | NIC | `192.168.20.2` | `000b.be34.3a4c` | `Fa0/18` (Access) |
| **Switch S1** | `VLAN 1` (SVI) | `192.168.20.11` | `0060.2f92.27e9` | `Fa0/1` (Trunk/Uplink) |
| **Switch S1** | `FastEthernet0/1` | — | `00e0.f7be.4b01` | `Fa0/1` (Trunk/Uplink) |
| **Switch S2** | `VLAN 1` (SVI) | `192.168.20.12` | `0001.9787.a2b0` | Local SVI |

* **Dynamic CAM Table Learning:** Observed how Switch S2 maps remote MAC addresses (`PC-A` and `S1`) to its uplink port (`Fa0/1`) while mapping directly connected endpoints (`PC-B`) to their local access port (`Fa0/18`).
* **Control-Plane Re-Learning:** Verified that clearing the dynamic MAC table (`clear mac address-table dynamic`) immediately triggers control-plane traffic between interconnected switches, repopulating `S1`'s uplink MAC (`00e0.f7be.4b01`) on `Fa0/1`.
* **Security & Scale Implications:** Analyzed how large Layer 2 broadcast domains increase ARP broadcast overhead and create operational risks such as CAM table exhaustion (MAC flooding) and endpoint tracking challenges.


---

*Note: Device-specific MAC address octets and link-local identifiers in the attached report have been redacted for operational security.*

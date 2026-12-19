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

*Note: Device-specific MAC address octets and link-local identifiers in the attached report have been redacted for operational security.*

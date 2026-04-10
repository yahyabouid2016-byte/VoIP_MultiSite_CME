# Multi-Site VoIP Architecture — Cisco CME & Dial-Peer

> A network simulation project built with **Cisco Packet Tracer** — Deploying a complete Voice over IP (VoIP) infrastructure connecting two geographically separated sites using Dial-Peer VoIP and OSPF dynamic routing.

---

## Table of Contents

- [Overview](#-overview)
- [Network Architecture](#-network-architecture)
- [Technologies Used](#-technologies-used)
- [Requirements](#-requirements)
- [Project Structure](#-project-structure)
- [Configuration Details](#-configuration-details)
- [Testing & Verification](#-testing--verification)
- [Author](#-author)

---

##  Overview

This project demonstrates the deployment of a **VoIP (Voice over IP)** infrastructure connecting two geographically separated sites — **Site-A** and **Site-B** — through an ISP core network.

The solution is built on:
- **Cisco CME (CallManager Express)** for local call management on each site
- **Dial-Peer VoIP** for inter-site call routing
- **OSPF** for dynamic route convergence between both sites
- **Data/Voice VLANs** for network segmentation and Quality of Service (QoS)

---

## Network Architecture

```
[IP Phones Site-A]
  └── Switch (VLAN 10/11)
        └── CME Router-A (192.168.90.1)
              └── ISP Router
                    └── CME Router-B (192.168.100.1)
                          └── Switch (VLAN 30/31)
                                └── [IP Phones Site-B]
```

### IP Addressing Plan

| Site   | Data Network     | Voice Network      | CME Gateway    |
|--------|------------------|--------------------|----------------|
| Site-A | 10.10.10.0/24    | 192.168.90.0/24    | 192.168.90.1   |
| Site-B | 10.20.10.0/24    | 192.168.100.0/24   | 192.168.100.1  |

### Dial Plan

| Site   | Extensions  |
|--------|-------------|
| Site-A | 1001 – 1XXX |
| Site-B | 2001 – 2XXX |

---

##  Technologies Used

| Technology | Role |
|---|---|
| Cisco Packet Tracer | Network simulation |
| Cisco CME (CallManager Express) | Local IP-PBX per site |
| Dial-Peer VoIP | Inter-site call routing |
| OSPF (Area 0) | Dynamic routing |
| VLANs 802.1Q | Data / Voice segmentation |
| DHCP Option 150 | TFTP provisioning for IP Phones |
| Cisco Catalyst 2960 | Layer 2 switching with Voice VLAN |
| Cisco IP Phone 7960 | VoIP endpoints |

---

##  Requirements

- **Cisco Packet Tracer** version 8.x or higher
- Basic knowledge of: VLANs, IP routing, voice protocols (SCCP/SIP)

---

##  Project Structure

```
VoIP-MultiSite-CME/
├── README.md
├── Dial-Peering___OSPF.pkt          # Cisco Packet Tracer simulation file
├── rapport/
│   └── Rapport_voIP_Multi-Sites.docx
└── configs/
    ├── switch-site-a.txt             # Site-A Switch configuration
    ├── switch-site-b.txt             # Site-B Switch configuration
    ├── router-cme-a.txt              # Site-A CME Router configuration
    ├── router-cme-b.txt              # Site-B CME Router configuration
    └── router-isp.txt                # ISP Router configuration
```

---

##  Configuration Details

### VLANs & Segmentation

```
Site-A : VLAN 10 (Data: 10.10.10.0/24)  |  VLAN 11 (Voice: 192.168.90.0/24)
Site-B : VLAN 30 (Data: 10.20.10.0/24)  |  VLAN 31 (Voice: 192.168.100.0/24)
```

### Switch Configuration


# Create VLANs
vlan 10
 name DATA_A
vlan 11
 name VOICE_A
exit

# Access ports (PC + IP Phone)
interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 11
 spanning-tree portfast

# Trunk uplink to CME Router
interface FastEthernet0/1
 switchport mode trunk
```

### CME Router — DHCP & Inter-VLAN

```bash
# Voice sub-interface (Router-on-a-Stick)
interface FastEthernet0/1.11
 encapsulation dot1Q 11
 ip address 192.168.90.1 255.255.255.0

# DHCP pool with Option 150 (TFTP for IP Phones)
ip dhcp pool VOICE
 network 192.168.90.0 255.255.255.0
 default-router 192.168.90.1
 option 150 ip 192.168.90.1
```

### Cisco CallManager Express (CME)

telephony-service
 max-ephones 10
 max-dn 10
 ip source-address 192.168.90.1 port 2000
 auto assign 1 to 10

ephone-dn 1
 number 1001

ephone 1
 mac-address 0001.632E.78EB
 type 7960
 button 1:1
```

### OSPF Routing

router ospf 30
 router-id 1.1.1.1
 network 20.20.20.0 0.0.0.3 area 0
 network 192.168.90.0 0.0.0.255 area 0
```

### Dial-Peer VoIP

# On Site-A Router — to reach Site-B extensions (2XXX)
dial-peer voice 1 voip
 destination-pattern 2...
 session target ipv4:192.168.100.1
```

---

##  Testing & Verification

# Verify IP Phone registration
show ephone summary

# Check OSPF learned routes
show ip route ospf

# Validate dial-peer paths
show dial-peer voice summary
```

**Result:** Successful call between extension **1001** (Site-A) and **2001** (Site-B) with bidirectional audio stream. 

---

##  Author

> Project built as part of a network/VoIP lab.
> Full simulation available in the Cisco Packet Tracer `.pkt` file.

---

*Multi-Site VoIP Architecture — Cisco CME & Dial-Peer over OSPF*

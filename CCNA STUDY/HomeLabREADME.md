# Home Lab

A physical networking lab built to practice CCNA concepts, Cisco IOS configuration, Windows Server administration, and enterprise network design principles.

The goal of this lab is to build, document, troubleshoot, and evolve a small enterprise-style environment.

---

# Hardware Inventory

| Device | Model | Role | Notes |
|---|---|---|---|
| Switch | Cisco Catalyst 3650-48PS PoE+ | Core / Layer 3 Switch | Multilayer switch used for VLANs, routing and Cisco IOS practice |
| Server | Lenovo T590 | Windows Server 2016 Lab Server | Planned domain controller, services testing and server administration |
| Router | ISP-provided Fibre Router | Internet Edge / WAN Gateway | Provides internet connectivity and upstream routing |

---

# Network Topology

## Current Logical Design
                Internet
                   |
           ISP Fibre Router
              192.168.1.1
                   |
              Cisco Catalyst
                LAB-SW1
           Layer 3 Switching
                   |
    --------------------------------
    |              |               |
 VLAN 10        VLAN 20        VLAN 30
  USERS        SERVERS      MANAGEMENT
  
Diagram:

(Link to Draw.io diagram)

---

# VLAN Design

| VLAN | Name | Purpose | Network | Gateway |
|---|---|---|---|---|
| 10 | USERS | Client devices | 192.168.10.0/24 | 192.168.10.1 |
| 20 | SERVERS | Lab servers | 192.168.20.0/24 | 192.168.20.1 |
| 30 | MANAGEMENT | Network device management | 192.168.30.0/24 | 192.168.30.2 |

---

# Current Capabilities Implemented

✅ Cisco Catalyst 3650 factory reset  
✅ Basic device security configuration  
✅ Hostname configuration  
✅ Local user authentication  
✅ Enable secret configured  
✅ VLAN creation  
✅ Layer 3 routing enabled  
✅ SVI interfaces configured  
✅ Default route configured  
✅ Configuration saved to startup-config  
✅ Lab documentation started  

---

# Current Goals

- [x] Establish baseline connectivity
- [x] Configure Catalyst 3650
- [x] Create VLAN structure
- [x] Enable Layer 3 switching
- [x] Document configuration and topology
- [ ] Assign switch ports to VLANs
- [ ] Configure Windows Server VLAN
- [ ] Configure DHCP services
- [ ] Configure DHCP relay (`ip helper-address`)
- [ ] Configure trunk links
- [ ] Practice Spanning Tree Protocol
- [ ] Configure EtherChannel
- [ ] Implement ACL security policies
- [ ] Add firewall/router layer for enterprise-style edge design
- [ ] Expand lab with additional switches/devices

---

# Important Lessons Learned

## Layer 3 Switching vs Routing/NAT

During initial VLAN deployment, internet access from internal VLANs highlighted the difference between:

- Layer 3 switching (routing between networks)
- Edge routing/firewall functions (NAT, security, internet access)

The Catalyst 3650 successfully performs internal routing, while NAT is normally handled by an edge router or firewall.

Enterprise model:
Internet
|
Firewall / Router
(NAT + Security)
|
Layer 3 Switch
(Inter-VLAN Routing)
|
Access VLANs

---

# Change Log

| Date | Change | Reason |
|---|---|---|
| 15-07-2026 | Lab started — Catalyst 3650 connected, initial connectivity established | Begin physical networking lab |
| 18-07-2026 | Factory reset performed, baseline Cisco IOS configuration created | Start clean CCNA practice environment |
| 18-07-2026 | Created VLAN 10 USERS, VLAN 20 SERVERS, VLAN 30 MANAGEMENT | Practice logical network segmentation |
| 18-07-2026 | Enabled Layer 3 routing and configured SVIs | Practice inter-VLAN routing concepts |
| 18-07-2026 | Configured default route toward ISP router | Practice upstream routing |
| 18-07-2026 | Documented NAT/routing boundary troubleshooting | Understand enterprise network design |

---

# Lab Documentation

Detailed labs:

- [Lab 01 - Catalyst 3650 Initial Layer 3 Setup](./CCNA-Study/Lab-01-Catalyst3650-Initial-Setup/README.md)

Configuration backups:

- Running configuration
- Startup configuration

---

# Future Expansion Ideas

Possible additions:

- Second Cisco switch for trunking and STP labs
- Firewall appliance (pfSense/OPNsense)
- Virtual machines
- Active Directory domain environment
- Monitoring tools
- Security testing environment
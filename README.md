# Inter-VLAN Routing using Router on a Stick

This project demonstrates Inter-VLAN Routing using Router on a Stick in Cisco Packet Tracer.

## Topology
- 1 Router (2911)
- 4 Switches (2960)
- 6 PCs in 3 VLANs

## VLANs
- VLAN 10 - 192.168.1.0/24
- VLAN 20 - 192.168.2.0/24
- VLAN 30 - 192.168.3.0/24

## Key Concepts Used
- VLAN Creation
- Trunk Ports (802.1Q)
- Router Sub-interfaces (Gig0/0.10, .20, .30)
- Encapsulation dot1Q
- Default Gateway Configuration

## Result
Successful ping between different VLANs - PC0 (VLAN 10) to PC3 (VLAN 20) Successful.

## Screenshot
![Topology](Screenshot%20(169).png)

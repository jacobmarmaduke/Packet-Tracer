# VLANs and Trunking: Cisco Packet Tracer Lab

## Overview
I built a small network with two VLANs and connected two switches with a trunk link so devices in the same VLAN could talk to each other across switches

## Equipment
- 2 Cisco 2960 switches
- 4 PCs
- Copper straight-through cables

## VLANs

| VLAN | Network |
|---|---|
| 10 | 192.168.10.0/24 |
| 20 | 192.168.20.0/24 |

## What I Did
- Created VLANs 10 and 20
- Assigned switch ports to each VLAN as access ports
- Set up a trunk between the two switches
- Checked the VLAN and trunk configs

## Commands Used
- `vlan 10` / `vlan 20`
- `switchport mode access`
- `switchport access vlan 10` / `switchport access vlan 20`
- `switchport mode trunk`
- `show vlan brief`
- `show interfaces trunk`

## Testing
- Used `show vlan brief` to confirm the VLANs and port assignments
- Used `show interfaces trunk` to confirm the trunk was up and carrying both VLANs
- Pinged between PCs in the same VLAN on different switches
- Confirmed PCs in different VLANs couldn't ping each other, since there's no inter-VLAN routing


## Conclusion
This lab covered the basics of VLAN segmentation and trunking between switches


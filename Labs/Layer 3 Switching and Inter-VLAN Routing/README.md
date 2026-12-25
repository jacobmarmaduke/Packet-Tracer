# Layer 3 Switching: Cisco Packet Tracer Lab

## Overview
I set up a Cisco 3560 multilayer switch to route between two VLANs using SVIs, so no separate router was needed

## Equipment
- 1 Cisco 3560 multilayer switch
- 2 Cisco 2960 switches
- 4 PCs

## VLANs

| VLAN | Network | Default Gateway |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |

## Addressing

| Device | IP Address | VLAN |
|---|---|---|
| PC1 | 192.168.10.11 | 10 |
| PC2 | 192.168.10.12 | 10 |
| PC3 | 192.168.20.11 | 20 |
| PC4 | 192.168.20.12 | 20 |

Subnet mask: 255.255.255.0

## What I Did
- Created VLANs 10 and 20 and assigned the PC ports to them
- Set up trunks between the switches
- Created an SVI for each VLAN on the 3560 to act as the default gateway
- Turned on `ip routing` so the 3560 could route between the VLANs
- Tested pings within each VLAN and between the two VLANs

## Testing
- `show vlan brief` to check the VLAN assignments
- `show interfaces trunk` to check the trunks
- `show ip interface brief` to check the SVIs
- `show ip route` to check the connected routes
- Pinged between PCs in the same VLAN
- Pinged between PCs in different VLANs

## Takeaway
A Layer 3 switch can do the inter-VLAN routing itself with SVIs and `ip routing` so you don't need a router

# ACL (Extended) - Cisco Packet Tracer Lab

## Overview
I set up inter-VLAN routing on a router and then used an extended ACL to block PC1 and PC2 from reaching PC4, while everything else could still communicate

## Equipment
- 1 Cisco 1941 router
- 2 Cisco 2960 switches
- 4 PCs

## VLANs

| VLAN | Network | Default Gateway |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 | 192.168.30.0/24 | 192.168.30.1 |

## Addressing

| Device | IP Address | VLAN |
|---|---|---|
| PC1 | 192.168.10.11 | 10 |
| PC2 | 192.168.10.12 | 10 |
| PC3 | 192.168.20.11 | 20 |
| PC4 | 192.168.30.11 | 30 |

Subnet mask: 255.255.255.0

## What I Did
- Created VLANs 10, 20, and 30 and set up the trunk to the router
- Configured router subinterfaces for inter-VLAN routing
- Tested connectivity between the VLANs before adding the ACL
- Made an extended ACL that blocks PC1 and PC2 from reaching PC4 and permits everything else
- Tested again to confirm PC1 and PC2 were blocked from PC4 and the other traffic still worked

## Testing
- Pinged between devices before applying the ACL
- Pinged each PC's default gateway
- Pinged between the VLANs
- Applied the ACL and pinged PC4 from PC1 and PC2 to confirm it failed
- Pinged between the other devices to confirm they still worked
- `show access-lists` to check the ACL matches

## Takeaway
An extended ACL can match on both source and destination, it can block specific devices from reaching each other without cutting off the whole VLAN


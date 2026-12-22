# ACL (Standard) - Cisco Packet Tracer Lab

## Overview
I set up a standard ACL on a router to block traffic from one PC while letting everything else communicate normally

## Equipment
- 1 Cisco 1941 router
- 2 Cisco 2960 switches
- 3 PCs

## Topology
- R1 G0/0 connects to SW1
- R1 G0/1 connects to SW2
- PC1 and PC2 connect to SW1
- PC3 connects to SW2

## Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 192.168.10.1 |
| R1 | G0/1 | 192.168.20.1 |
| PC1 | NIC | 192.168.10.11 |
| PC2 | NIC | 192.168.10.12 |
| PC3 | NIC | 192.168.20.11 |

Subnet mask: `255.255.255.0`

## What I Did
- Configured the router interfaces and IP addresses
- Made a numbered standard ACL that denies PC3 and permits everything else
- Applied the ACL inbound on R1's G0/1, the interface PC3 connects through
- Tested that PC1 and PC2 could still talk to each other and that PC3 was blocked

## Testing
- `show ip interface brief` to check the router interfaces
- `show access-lists` to see the configured ACL
- `show running-config` to confirm where the ACL was applied
- Pinged between PC1 and PC2
- Pinged from PC3 to PC1 and PC2 and confirmed it failed

## Takeaway
A standard ACL only looks at the source IP, so it needs the right host address and has to be applied to an interface in the right direction


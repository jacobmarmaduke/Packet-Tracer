# OSPF Routing: Cisco Packet Tracer Lab

## Overview
I set up OSPF on three routers so the LANs on each end could reach each other without any static routes

## Equipment
- 3 Cisco 1941 routers
- 2 Cisco 2960 switches
- 4 PCs

## Router Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 10.0.0.1/30 |
| R1 | G0/1 | 192.168.10.1/24 |
| R2 | G0/0 | 10.0.0.2/30 |
| R2 | G0/1 | 10.0.0.5/30 |
| R3 | G0/0 | 192.168.20.1/24 |
| R3 | G0/1 | 10.0.0.6/30 |

## PC Addressing

| Device | IP Address | Default Gateway |
|---|---|---|
| PC1 | 192.168.10.11 | 192.168.10.1 |
| PC2 | 192.168.10.12 | 192.168.10.1 |
| PC3 | 192.168.20.11 | 192.168.20.1 |
| PC4 | 192.168.20.12 | 192.168.20.1 |

Subnet mask for all PCs: 255.255.255.0

## What I Did
- Configured the router interfaces and IP addresses
- Turned on OSPF in Area 0 on all three routers and added the network statements
- Checked that the neighbors came up and the routes showed up in the routing tables
- Tested connectivity between PCs on different networks

## Testing
- Used `show ip interface brief` to check the interfaces
- Used `show ip ospf neighbor` to check the neighbors
- Used `show ip route` to check the OSPF routes
- Used `show ip protocols` to check the OSPF config
- Pinged between all the PCs across the different networks

## Takeaway
With OSPF the routers learn each other's networks on their own, so there's no need to type in static routes on every router

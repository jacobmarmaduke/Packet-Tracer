# Static Routing: Cisco Packet Tracer Lab

## Overview
I connected two separate LANs with two routers and set up static routes so PCs on each side could reach each other

## Equipment
- 2 Cisco 1941 routers
- 2 Cisco 2960 switches
- 4 PCs

## Router Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/1 | 192.168.10.1/24 |
| R1 | G0/0 | 10.0.0.1/30 |
| R2 | G0/1 | 192.168.20.1/24 |
| R2 | G0/0 | 10.0.0.2/30 |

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
- Added a static route on each router pointing to the other LAN through the next hop
- Checked the routing tables
- Tested connectivity between the routers and between PCs on different networks

## Testing
- Used `show ip interface brief` to check the interfaces
- Used `show ip route` to check the routing tables
- Used `show running-config` to confirm the static routes
- Pinged between the two routers
- Pinged between PCs on separate networks

## Takeaway
Routers only know about networks they're connected to, so static routes with a next-hop address are needed to reach the others



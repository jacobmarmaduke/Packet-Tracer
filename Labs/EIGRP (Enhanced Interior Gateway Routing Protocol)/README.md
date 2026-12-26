# EIGRP Configuration - Cisco Packet Tracer Lab

## Overview
I set up EIGRP on three routers so the three LANs could reach each other without any static routes

## Equipment
- 2 Cisco 1941 routers (R1 and R3)
- 1 Cisco 2911 router (R2)
- 3 Cisco 2960 switches
- 9 PCs

## Topology
Three routers in a line, each with its own LAN

- R1 connects to SW1 and the first LAN
- R2 connects to R1, R3, and SW2, serving the middle LAN
- R3 connects to R2 and SW3, serving the third LAN

## Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 10.0.0.1 | 255.255.255.0 |
| R1 | G0/1 | 192.168.10.1 | 255.255.255.252 |
| R2 | G0/0 | 10.0.0.2 | 255.255.255.252 |
| R2 | G0/1 | 192.168.20.1 | 255.255.255.252 |
| R2 | G0/2 | 10.0.0.5 | 255.255.255.0 |
| R3 | G0/0 | 10.0.0.6 | 255.255.255.252 |
| R3 | G0/1 | 192.168.30.1 | 255.255.255.0 |

## LANs

| Network | Subnet | Default Gateway |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 2 | 192.168.20.0/24 | 192.168.20.1 |
| LAN 3 | 192.168.30.0/24 | 192.168.30.1 |

## What I Did
- Configured the router interfaces and IP addresses
- Turned on EIGRP on all three routers and advertised the networks
- Checked that the neighbors came up and the routes showed up in the routing tables
- Pinged between PCs on different LANs

## Testing
- `show ip eigrp neighbors` to check the neighbors
- `show ip route` to see the learned routes
- `show ip protocols` to check the EIGRP config

## Takeaway
With EIGRP the routers find each other and learn the remote networks on their own, so you don't have to type in static routes


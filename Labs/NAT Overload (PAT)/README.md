# NAT Overload (PAT) - Cisco Packet Tracer Lab

## Overview
I set up NAT overload (PAT) on a router so two PCs on a private LAN can share one outside IP address to reach a server on another network

## Equipment
- 2 Cisco 1941 routers (R1 and ISP)
- 2 Cisco 2960 switches (SW1 and SW2)
- 2 PCs (PC1 and PC2)
- 1 server

## Topology
- PC1 and PC2 connect to SW1
- SW1 connects to R1 G0/0
- R1 G0/1 connects to ISP G0/0
- ISP G0/1 connects to SW2
- The server connects to SW2

## Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| ISP | G0/0 | 10.0.0.1 | 255.255.255.252 |
| ISP | G0/1 | 192.168.50.1 | 255.255.255.0 |
| Server | NIC | 192.168.50.10 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.10.11 | 255.255.255.0 |
| PC2 | FastEthernet0 | 192.168.10.12 | 255.255.255.0 |

## Default Gateways

| Device | Default Gateway |
|---|---|
| PC1 | 192.168.10.1 |
| PC2 | 192.168.10.1 |
| Server | 192.168.50.1 |

## NAT Setup
- Inside interface: R1 G0/0
- Outside interface: R1 G0/1
- ACL 1 permits the inside network `192.168.10.0/24`
- NAT overload uses R1's outside interface address, `10.0.0.2`, so PC1 and PC2 share it

## What I Did
- Configured the interfaces and IP addresses on both routers
- Added a static route on R1 so it knows how to reach the server's network
- Marked R1 G0/0 as the NAT inside interface and G0/1 as the outside interface
- Made ACL 1 to match the inside network and set up NAT overload on R1's outside interface
- Pinged the server from both PCs and checked the NAT translations

## Testing
- `show ip nat translations` to see the active translations
- `show ip nat statistics` to check the NAT stats and interface assignments
- `show ip route` to check the routing table
- `show running-config` to review the NAT config
- `ping 192.168.50.10` from the PCs to test the connection to the server

## Takeaway
With PAT, every device on the private LAN goes out as the same outside address, and the router keeps track of them by port number

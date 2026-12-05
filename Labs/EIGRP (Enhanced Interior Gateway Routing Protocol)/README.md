# EIGRP Configuration – Cisco Packet Tracer Lab

## Objective
Configure Enhanced Interior Gateway Routing Protocol (EIGRP) across three routers to enable dynamic routing between three separate LAN networks. This lab demonstrates how EIGRP automatically discovers neighboring routers and exchanges routing information.

## Network Equipment
- 2 Cisco 1941 Routers (R1 and R3)
- 1 Cisco 2911 Router (R2)
- 3 Cisco 2960 Switches
- 9 PCs

## Network Topology
Three routers connected in a linear topology, with each router serving its own LAN.

- R1 connects to SW1 and the first LAN.
- R2 connects to R1, R3, and SW2, serving the middle LAN.
- R3 connects to R2 and SW3, serving the third LAN.

## IP Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 10.0.0.1 | 255.255.255.0 |
| R1 | G0/1 | 192.168.10.1 | 255.255.255.252 |
| R2 | G0/0 | 10.0.0.2 | 255.255.255.252 |
| R2 | G0/1 | 192.168.20.1 | 255.255.255.252 |
| R2 | G0/2 | 10.0.0.5 | 255.255.255.0 |
| R3 | G0/0 | 10.0.0.6 | 255.255.255.252 |
| R3 | G0/1 | 192.168.30.1 | 255.255.255.0 |

### LAN Addressing

| Network | Subnet | Default Gateway |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 2 | 192.168.20.0/24 | 192.168.20.1 |
| LAN 3 | 192.168.30.0/24 | 192.168.30.1 |

## Skills Demonstrated
- Configuring EIGRP dynamic routing
- Establishing EIGRP neighbor relationships
- Configuring router interfaces and IP addressing
- Advertising networks through EIGRP
- Verifying dynamically learned routes
- Testing end-to-end connectivity between LANs

## Cisco Technologies
- EIGRP
- Dynamic Routing
- IPv4 Addressing
- /30 Point-to-Point Subnets
- Cisco IOS

## Testing and Verification
The following commands were used to verify the configuration:

- `show ip eigrp neighbors` – Verify EIGRP neighbor relationships.
- `show ip route` – View the routing table and dynamically learned routes.
- `show ip protocols` – Verify EIGRP configuration.
- `show ip eigrp topology` – View EIGRP topology information.
- `ping` – Test connectivity between PCs on different LANs.

## Conclusion
This lab demonstrates how EIGRP provides dynamic routing between multiple networks. All three routers exchange routing information and learn remote network routes automatically, allowing devices across all three LANs to communicate without manually configuring static routes.


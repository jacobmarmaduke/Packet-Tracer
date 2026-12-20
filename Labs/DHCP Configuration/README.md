# DHCP Configuration - Cisco Packet Tracer Lab

## Overview
I set up a Cisco router as a DHCP server for two LANs so the PCs get their IP settings automatically instead of being configured by hand

## Equipment
- 1 Cisco 1941 router
- 2 Cisco 2960 switches
- 4 PCs

## Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1 | 192.168.20.1 | 255.255.255.0 |
| PC1 | DHCP | Automatic | Automatic |
| PC2 | DHCP | Automatic | Automatic |
| PC3 | DHCP | Automatic | Automatic |
| PC4 | DHCP | Automatic | Automatic |

## Networks

| Network | Subnet | Default Gateway |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 2 | 192.168.20.0/24 | 192.168.20.1 |

## What I Did
- Set static IPs on the router interfaces
- Created two DHCP pools: `LAN1` for 192.168.10.0/24 and `LAN2` for 192.168.20.0/24
- Excluded the addresses reserved for network devices, 192.168.10.1 - 192.168.10.10 and 192.168.20.1 - 192.168.20.10
- Set the default gateway and DNS server in each pool
- Checked that the PCs picked up their settings and could ping across the LANs

## Testing
- `show ip dhcp pool` to check the pools
- `show ip dhcp binding` to see which addresses were handed out
- `show ip dhcp server statistics` to check the DHCP server stats
- `ipconfig` on a PC to see the settings it received

## Takeaway
A router can act as the DHCP server for multiple LANs, with a separate pool for each one


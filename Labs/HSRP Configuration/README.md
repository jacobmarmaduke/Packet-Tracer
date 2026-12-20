# HSRP Configuration - Cisco Packet Tracer Lab

## Overview
I set up HSRP on two routers so the PCs have a backup default gateway if one router goes down

## Equipment
- 2 Cisco 1941 routers
- 2 Cisco 2960 switches
- 4 PCs

## Addressing

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/1 | 192.168.10.2 |
| R2 | G0/1 | 192.168.10.3 |
| HSRP Virtual IP | — | 192.168.10.1 |
| PCs | NIC | 192.168.10.x |

Subnet mask: `255.255.255.0`

Default gateway for all PCs: `192.168.10.1`

## HSRP Settings

| Setting | Value |
|---|---|
| HSRP Group | 1 |
| Virtual IP | 192.168.10.1 |
| R1 Priority | 110 |
| R2 Priority | 100 |
| Active Router | R1 |
| Standby Router | R2 |

## What I Did
- Configured the router interfaces and IP addresses
- Set up HSRP group 1 with a shared virtual IP of 192.168.10.1
- Gave R1 a higher priority so it's the Active router, with R2 as Standby
- Pointed all the PCs at the virtual IP as their default gateway
- Tested failover by shutting down R1's interface

## Testing
- `show standby brief` to check HSRP status
- `show standby` for the detailed HSRP info
- `show ip interface brief` to check the router interfaces
- Pinged the virtual IP from all the PCs
- Shut down R1's interface and confirmed R2 took over as Active
- Brought R1 back up and confirmed it took the Active role back

## Takeaway
The PCs only ever point at the virtual IP, so if the Active router fails the Standby one takes over and nothing has to change on the PCs

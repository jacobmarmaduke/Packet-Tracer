# NAT Overload (PAT) – Cisco Packet Tracer Lab

## Objective
Configure Network Address Translation (NAT) Overload, also known as Port Address Translation (PAT), to allow multiple devices on a private network to share a single outside IP address when accessing an external network.

## Network Equipment
- 2 Cisco 1941 Routers (R1 and ISP)
- 2 Cisco 2960 Switches (SW1 and SW2)
- 2 PCs (PC1 and PC2)
- 1 Server

## Network Topology
- PC1 and PC2 connect to SW1.
- SW1 connects to R1 G0/0.
- R1 G0/1 connects to ISP G0/0.
- ISP G0/1 connects to SW2.
- Server connects to SW2.

## IP Addressing

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| ISP | G0/0 | 10.0.0.1 | 255.255.255.252 |
| ISP | G0/1 | 192.168.50.1 | 255.255.255.0 |
| Server | NIC | 192.168.50.10 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.10.11 | 255.255.255.0 |
| PC2 | FastEthernet0 | 192.168.10.12 | 255.255.255.0 |

### Default Gateways

| Device | Default Gateway |
|---|---|
| PC1 | 192.168.10.1 |
| PC2 | 192.168.10.1 |
| Server | 192.168.50.1 |

## Skills Demonstrated
- Configuring NAT Overload (PAT)
- Identifying NAT inside and outside interfaces
- Creating standard access lists for NAT
- Configuring static routing
- Understanding private and public IP addressing
- Sharing one outside IP address between multiple devices
- Verifying NAT translations and statistics
- Testing end-to-end connectivity

## Cisco Technologies
- Network Address Translation (NAT)
- Port Address Translation (PAT)
- NAT Overload
- Standard Access Control Lists (ACLs)
- Static Routing
- IPv4 Addressing

## NAT Configuration Overview

**NAT Inside Interface:**
- R1 G0/0

**NAT Outside Interface:**
- R1 G0/1

**Access Control List:**
- ACL 1 permits the internal network `192.168.10.0/24`.

**NAT Overload:**
- Uses R1's outside interface address `10.0.0.2`.
- Allows PC1 and PC2 to share the same outside IP address.

## Testing and Verification

The following commands were used to verify the configuration:

- `show ip nat translations` – View active NAT translations.
- `show ip nat statistics` – View NAT statistics and interface assignments.
- `show ip route` – Verify routing table entries.
- `show running-config` – Review the NAT configuration.
- `ping 192.168.50.10` – Test connectivity to the external server.

## Conclusion
This lab demonstrates how NAT Overload (PAT) allows multiple devices on a private LAN to access an external network using a single outside IP address. By configuring NAT inside and outside interfaces, a standard ACL, and NAT overload, both PCs can communicate with the external server while sharing R1's outside interface address.


# Layer 3 Switching – Cisco Packet Tracer Lab

## Objective
Configure a Cisco 3560 multilayer switch to perform inter-VLAN routing using Switch Virtual Interfaces (SVIs). This lab demonstrates how a Layer 3 switch can route traffic between multiple VLANs without requiring an external router.

## Network Equipment
- 1 Cisco 3560 Multilayer Switch
- 2 Cisco 2960 Switches
- 4 PCs

## Skills Demonstrated
- VLAN configuration
- Layer 2 switching
- Layer 3 switching
- Inter-VLAN routing
- Switch Virtual Interfaces (SVIs)
- 802.1Q trunking
- IP routing configuration
- Network troubleshooting

## VLAN Configuration

| VLAN | Network | Default Gateway |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |

## IP Addressing

| Device | IP Address | VLAN |
|---|---|---|
| PC1 | 192.168.10.11 | 10 |
| PC2 | 192.168.10.12 | 10 |
| PC3 | 192.168.20.11 | 20 |
| PC4 | 192.168.20.12 | 20 |

Subnet Mask: 255.255.255.0

## Cisco Technologies
- Cisco Catalyst 3560 Multilayer Switching
- VLANs 10 and 20
- Switch Virtual Interfaces (SVIs)
- `ip routing`
- 802.1Q Trunking
- Inter-VLAN Routing

## Testing and Verification
- Verified VLAN assignments using `show vlan brief`.
- Verified trunk connections using `show interfaces trunk`.
- Verified SVI configuration using `show ip interface brief`.
- Verified connected routes using `show ip route`.
- Successfully tested communication between PCs in the same VLAN.
- Successfully tested communication between PCs in different VLANs.

## Conclusion
Successfully configured a Cisco 3560 multilayer switch to perform inter-VLAN routing using SVIs. This lab demonstrates how enterprise networks can use Layer 3 switches to route traffic between VLANs without relying on an external router.


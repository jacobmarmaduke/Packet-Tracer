# EtherChannel Configuration - Cisco Packet Tracer Lab

## Overview
I set up an EtherChannel between two switches using LACP, so two physical links work as one logical link with some redundancy

## Equipment
- 2 Cisco 2960 switches
- 4 PCs

## Topology
- PC1 and PC2 connect to SW1
- PC3 and PC4 connect to SW2
- SW1 Fa0/23 connects to SW2 Fa0/23
- SW1 Fa0/24 connects to SW2 Fa0/24
- Both links are bundled into Port-channel 1

## What I Did
- Connected the two switches with two links on Fa0/23 and Fa0/24
- Configured both links as an LACP EtherChannel on each switch
- Checked that the ports bundled into Port-channel 1
- Tested connectivity between PCs on different switches
- Unplugged one of the links to confirm traffic kept flowing over the other

## Testing
- `show etherchannel summary` to check the bundle
- `show lacp neighbor` to check the LACP neighbors
- `show interfaces port-channel 1` to check the port-channel
- `show interfaces status` to check the switch interfaces
- Pinged between PCs on different switches
- Disconnected one link and confirmed the ping still worked over the remaining one

## Takeaway
EtherChannel combines multiple links into one logical link, so you get more bandwidth and the link stays up if one cable fails


# SSH Configuration - Cisco Packet Tracer Lab

## Overview
I set up SSH on a router so it can be managed remotely over an encrypted connection instead of Telnet

## Equipment
- 1 Cisco 1941 router (R1)
- 1 Cisco 2960 switch (SW1)
- 1 PC (PC1)
- 1 laptop (Laptop0)

## Topology
- R1 G0/0 connects to SW1 Gi0/1
- PC1 connects to SW1 Fa0/1
- Laptop0 connects to SW1 Fa0/2
- Laptop0 also has a console cable to R1 for the initial setup

## Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/1 | 192.168.10.1 | 255.255.255.0 | N/A |
| PC1 | Fa0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |

## Login Credentials

| Setting | Value |
|---|---|
| Username | admin |
| SSH Password | Lab123! |
| Enable Secret | Cisco123! |

## What I Did
- Set a hostname and domain name on R1 and generated the RSA keys
- Turned on SSH version 2
- Created a local user account for logins
- Set the VTY lines to use local login and only allow SSH
- Connected from the laptop over SSH, then confirmed Telnet was blocked

## Testing
- `show ip ssh` to check SSH is on and which version
- `show ip interface brief` to check the router interfaces
- `show running-config` to review the SSH and VTY config
- `ssh -l admin 192.168.10.1` from the laptop to test remote access
- `telnet 192.168.10.1` to confirm Telnet is refused

## Takeaway
SSH works like Telnet for managing a router remotely, but the session is encrypted, and you can lock the VTY lines to SSH only


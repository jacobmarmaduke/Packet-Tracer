# SSH Configuration – Cisco Packet Tracer Lab

## Objective
Configure Secure Shell (SSH) on a Cisco router to allow secure remote management over an IP network. This lab demonstrates how SSH provides encrypted remote access as a safer alternative to Telnet.

## Network Equipment
- 1 Cisco 1941 Router (R1)
- 1 Cisco 2960 Switch (SW1)
- 1 PC (PC1)
- 1 Laptop (Laptop0)

## Network Topology
- R1 G0/0 connects to SW1 Gi0/1.
- PC1 connects to SW1 Fa0/1.
- Laptop0 connects to SW1 Fa0/2.
- Laptop0 also uses a console cable for initial local router configuration.

## IP Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/1 | 192.168.10.1 | 255.255.255.0 | N/A |
| PC1 | Fa0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |

## SSH Login Credentials

| Setting | Value |
|---|---|
| Username | admin |
| SSH Password | Lab123! |
| Enable Secret | Cisco123! |

## Skills Demonstrated
- Configuring SSH version 2
- Generating RSA encryption keys
- Creating local user accounts
- Configuring domain names
- Securing VTY lines
- Restricting remote access to SSH
- Testing remote router management
- Understanding console access versus remote access

## Cisco Technologies
- Secure Shell (SSH)
- RSA Encryption
- Cisco IOS
- Local Authentication
- Virtual Terminal (VTY) Lines
- IPv4 Addressing

## Testing and Verification

The following commands were used to verify the configuration:

- `show ip ssh` – Verify SSH status and version.
- `show ip interface brief` – Verify router interface status.
- `show running-config` – Review SSH and VTY configuration.
- `ssh -l admin 192.168.10.1` – Test remote SSH access from the laptop.
- `telnet 192.168.10.1` – Verify that Telnet access is blocked.

## Conclusion
This lab demonstrates how to configure secure remote management on a Cisco router using SSH. RSA encryption keys, local authentication, and restricted VTY access provide a more secure alternative to Telnet. Successful SSH access confirms that the router can be managed remotely over the network.

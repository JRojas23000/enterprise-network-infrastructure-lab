# enterprise-network-infrastructure-lab
Hands-on enterprise networking, Windows Server, Linux administration and infrastructure monitoring lab.

# Enterprise Network Infrastructure Lab

## Project Overview

This project is part of my personal IT infrastructure
laboratory, focused on developing practical networking
and systems administration skills.

The environment simulates a small enterprise network
using Cisco Packet Tracer.

## Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs
- IEEE 802.1Q Trunking
- Inter-VLAN Routing
- IPv4 Addressing
- Network Troubleshooting

## Network Architecture

The network consists of:

- 1 Cisco 2911 Router
- 1 Cisco Switch
- 8 End Devices
- 4 VLANs

## VLAN Configuration

| VLAN | Department | Network |
|------|------------|---------|
| 10 | Administration | 192.168.10.0/24 |
| 20 | Finance | 192.168.20.0/24 |
| 30 | Operations | 192.168.30.0/24 |
| 40 | IT | 192.168.40.0/24 |

## Implemented Features

- VLAN creation and port assignment
- Trunk configuration
- Router subinterfaces using IEEE 802.1Q
- Static IPv4 addressing
- Default gateway configuration

## Verification

Configuration verification includes:

- show vlan brief
- show interfaces trunk
- show ip interface brief

End-to-end connectivity tests will be documented
after validation.

## Future Improvements

- DHCP implementation
- Access Control Lists (ACLs)
- Network security policies
- Windows Server integration
- Linux Server integration
- Infrastructure monitoring

## Author

Jorge Rojas Sigüenza

Computer Science Student
Universidad Don Bosco

GitHub: JRojas23000

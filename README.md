# Smart Enterprise Network

## Project Overview
A simulated enterprise network infrastructure built with Cisco Packet Tracer, with Python-based network information tools.

The project demonstrates network design, configuration, security, troubleshooting, and basic automation.

## Network Topology
- 1 Cisco 2911 Router
- 1 Cisco 3560 Multilayer Switch
- 3 Cisco 2960 Access Switches
- 6 Client PCs
- 1 Central Server

## Network Architecture
The network is divided into three departmental VLANs:

| VLAN | Department | Network |
|---|---|---|
| 10 | HR | 192.168.10.0/24 |
| 20 | IT | 192.168.20.0/24 |
| 30 | Finance | 192.168.30.0/24 |
| 99 | Management | 192.168.99.0/24 |

## Technologies and Features
- VLANs and trunking
- Inter-VLAN routing
- DHCP and DNS
- SSH remote management
- Spanning Tree Protocol
- Port Security
- DHCP Snooping
- Dynamic ARP Inspection
- Python fundamentals

## Testing
- Inter-VLAN connectivity
- DHCP address assignment
- Server connectivity
- DNS name resolution
- Internal web server access
- SSH remote access

## Project Tools
- Cisco Packet Tracer
- Visual Studio Code
- Python
- GitHub

## Project Status
Under development. Python network automation and additional documentation are planned.
- Core network configuration and connectivity testing completed.
- Python automation and project documentation in progress.

# Standard ACL Configuration – Cisco Packet Tracer

## Project Overview
This project demonstrates how to configure a Standard Access Control List (ACL) on a Cisco router using Cisco Packet Tracer.

The purpose of this lab is to control network traffic by denying a specific host while allowing other traffic.

## Network Topology
- 1 Cisco Router
- 2 Switches
- 2 PCs

## IP Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| Router G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router G0/1 | 192.168.2.1 | 255.255.255.0 | N/A |

## Configuration

### Standard ACL Commands

```cisco
access-list 10 deny host 192.168.1.10
access-list 10 permit any

interface g0/0
ip access-group 10 in
```

## Testing and Verification

The following tests were performed:

- Initial connectivity between PC0 and PC1 was successful.
- PC0 was denied communication with PC1 after applying the ACL.
- PC1 could still communicate with PC0.
- ACL verification was performed using `show access-lists` and `show ip interface g0/0`.

## Learning Outcomes

- Understanding Standard ACLs.
- Blocking traffic from a specific host.
- Applying ACLs to router interfaces.
- Understanding inbound ACL filtering.
- Testing and troubleshooting network connectivity.

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI

## Project Files
- `ACL-Lab.pkt` – Packet Tracer topology and configuration.
- `screenshots/` – Evidence of configuration and testing.

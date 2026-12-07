# Lab 04: Standard ACL Configuration

## Objective
Configure a Standard Access Control List (ACL) in Cisco Packet Tracer to block a specific host while allowing other hosts to communicate.

## Tools
- Cisco Packet Tracer 9.0.1
- Cisco 2911 Router
- Cisco 2960 Switches

## Network Topology
Three LANs connected through a Cisco 2911 router.

![Standard ACL Network Topology](topology.png)

## IP Addressing

| Device | IP Address |
|---|---|
| PC1 | 192.168.10.10 |
| PC2 | 192.168.20.10 |
| PC3 | 192.168.30.10 |

## Configuration
- ACL Number: 10
- Denied Host: 192.168.20.10
- Permitted Traffic: All other source addresses
- Applied Interface: GigabitEthernet 0/2
- Direction: Outbound

## Commands Practised

```cisco
access-list 10 deny host 192.168.20.10
access-list 10 permit any

interface gigabitEthernet 0/2
ip access-group 10 out

show access-lists
show ip interface gigabitEthernet 0/2
```

## Verification Results
- PC1 to PC3: Successful (permitted).
- PC2 to PC3: Blocked by ACL.
- ACL 10 verified on the outgoing interface G0/2.

## Learning Outcomes
- Learned Standard ACL configuration.
- Controlled network traffic using source IP addresses.
- Applied ACL rules to router interfaces.
- Verified ACL application and interface status.
- Practised network access testing.

## Project File
Download and open `Standard-ACL.pkt` using Cisco Packet Tracer to inspect the complete network configuration.

---
id: e9c1bb90-0125-4d6e-984a-e1d97c22918e
created: 2026-07-22T20:10:52
---

# TOC
- [[#Pivoting|Pivoting]]
  - [[#IP Addressing & NICs|IP Addressing & NICs]]
  - [[#Routing|Routing]]
- [[#Tunneling|Tunneling]]
- [[#Next|Next]]

# Pivoting
- **moving to other networks through compromised host to find more targets on diff network segments**
- defeat segmentation (phys & virt) to access isolated network

## IP Addressing & NICs
- IP assigned through DHCP server or static to NIC

## Routing
- `netstat -r` / `ip route` -> routing table

# Tunneling
- subset of pivoting
- encapsulates network traffic into another protocol and routes traffic through it
- eg: **VPN**

# Next
- [[Starting Tunnels]]
- [[socat]]

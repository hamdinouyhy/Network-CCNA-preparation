# Day 24: IPv6 Addressing and Dual-Stack Configuration

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Enable IPv6 routing on a Cisco router, configure IPv6 addresses (Global Unicast) on router interfaces and end hosts, and establish a dual-stack network alongside existing IPv4 configurations. Verify end-to-end connectivity using both IPv4 and IPv6.

## Network Topology

![Lab Topology](lab-day-24-screenshot.png)

## Devices Used

| Device | Type | IPv4 Address | IPv6 Address | Role |
|--------|------|--------------|--------------|------|
| R1 | Router | 192.168.1.1/24 | 2001:DB8:0:1::1/64 | Default Gateway for all LANs |
| R1 | Router | 192.168.2.1/24 | 2001:DB8:0:2::1/64 | Default Gateway for all LANs |
| R1 | Router | 192.168.3.1/24 | 2001:DB8:0:3::1/64 | Default Gateway for all LANs |
| SW1, SW2, SW3 | Switch | N/A | N/A | Layer 2 Switches |
| PC1 | Host | 192.168.1.1/24 | 2001:DB8:0:1::/64 | End User |
| PC2 | Host | 192.168.2.1/24 | 2001:DB8:0:2::/64 | End User |
| PC3 | Host | 192.168.3.1/24 | 2001:DB8:0:3::/64 | End User |

*Note: PC addresses are configured as per the subnet. The exact host portion depends on the PC's configuration (SLAAC or manual).*

## Configuration Steps

### Task 1: Enable IPv6 Routing on R1
By default, IPv6 routing is disabled on Cisco routers.

    configure terminal
    ipv6 unicast-routing

### Task 2 & 3: Configure IPv6 Addresses on R1 Interfaces
Configure the Global Unicast Addresses on the router interfaces facing the LANs. (Note: Link-local addresses are automatically generated).

**On R1:**

    configure terminal
    interface g0/0
     ipv6 address 2001:DB8:0:1::1/64
     no shutdown
    interface g0/1
     ipv6 address 2001:DB8:0:2::1/64
     no shutdown
    interface g0/2
     ipv6 address 2001:DB8:0:3::1/64
     no shutdown

### Task 4: Configure IPv6 on PCs
You must manually configure the IPv6 address and default gateway on each PC via the Packet Tracer GUI (Desktop -> IP Configuration). 
*Alternatively, if the router is configured with `ipv6 nd other-config-flag` or similar, PCs can use SLAAC, but manual configuration is safer for this lab.*

- **PC1:** IPv6: `2001:DB8:0:1::2/64`, Gateway: `FE80::1` (or the router's link-local address)
- **PC2:** IPv6: `2001:DB8:0:2::2/64`, Gateway: `FE80::1`
- **PC3:** IPv6: `2001:DB8:0:3::2/64`, Gateway: `FE80::1`

*(Tip: You can set the router's link-local address manually on each interface using `ipv6 address fe80::1 link-local` to make it easy for the PCs).*

### Task 5: Verification
Test connectivity between PCs using both IPv4 and IPv6.

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify IPv6 Interface | `show ipv6 interface brief` | Interfaces are `up/up` and show the configured IPv6 addresses. |
| Verify IPv6 Routing | `show ipv6 route` | Connected routes (`C`) for 2001:DB8:0:1::/64, etc., are present. |
| IPv4 Ping | `ping 192.168.2.1` (from PC1) | Successful reply from PC2. |
| IPv6 Ping | `ping 2001:DB8:0:2::2` (from PC1) | Successful reply from PC2. |

## What I Learned

- **IPv6 Routing:** The `ipv6 unicast-routing` command is mandatory for the router to forward IPv6 packets; it also enables Router Advertisements (RA).
- **Dual-Stack:** How to run IPv4 and IPv6 concurrently on the same interfaces without conflicts.
- **Link-Local Addresses:** The importance of `FE80::/10` addresses for IPv6 neighbor discovery and as the default gateway for end hosts.
- **Interface Configuration:** IPv6 addresses are configured directly on the interface, replacing the need for secondary IP addresses.

---

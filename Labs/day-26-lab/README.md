# Day 26: IPv6 SLAAC and Static Routing Path Selection

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Enable IPv6 routing, configure end hosts to obtain IPv6 addresses dynamically using Stateless Address Autoconfiguration (SLAAC), and configure IPv6 static routes to establish connectivity while ensuring a specific path is used as the primary route and another as a backup.

## Network Topology

![Lab Topology](lab-day-26-screenshot.png)

## Devices Used

| Device | Type | IP Address | Role |
|--------|------|------------|------|
| R1 | Router | 2001:db8:0:1::1/64 (G0/0), 2001:db8:0:13::1/64 (S0/0/0) | Edge Router (Top) |
| R2 | Router | 2001:db8:0:12::1/64 (S0/0/0), Link-Local (S0/0/1) | Backup Path Router |
| R3 | Router | 2001:db8:0:13::2/64 (G0/1), 2001:db8:0:3::1/64 (G0/0) | Core/Edge Router (Right) |
| SW1 | Switch | N/A | LAN Switch for PC1 |
| SW2 | Switch | N/A | LAN Switch for PC2 |
| PC1 | Host | SLAAC (2001:db8:0:1::/64) | End User |
| PC2 | Host | SLAAC (2001:db8:0:3::/64) | End User |

## Configuration Steps

### Task 1: Enable IPv6 Routing on Each Router
By default, IPv6 routing is disabled on Cisco routers. This also enables Router Advertisements (RA) necessary for SLAAC.

**On R1, R2, and R3:**

    configure terminal
    ipv6 unicast-routing

### Task 2: Configure SLAAC on the PCs
Go to the GUI of **PC1** and **PC2** (Desktop -> IP Configuration) and set the IPv6 configuration to **Auto Config** or **DHCP** (depending on the Packet Tracer version, SLAAC is usually obtained automatically when IPv6 is set to Auto/DHCP). 

*The PCs will use the Prefix advertised by the router (R1 for PC1, R3 for PC2) and generate their own Interface ID using EUI-64 or a random value.*

### Task 3: Configure IPv6 Static Routes
To allow PC1 to ping PC2, we need routing. The requirement states that the path via **R1 <-> R3** should be the primary path, and the path via **R2** should be the backup path.

**On R1 (Primary route to PC2's network via R3):**

    configure terminal
    ! Primary Route
    ipv6 route 2001:db8:0:3::/64 2001:db8:0:13::2
    ! Backup Route via R2 (using a higher Administrative Distance)
    ipv6 route 2001:db8:0:3::/64 2001:db8:0:12::1 200

**On R3 (Primary route to PC1's network via R1):**

    configure terminal
    ! Primary Route
    ipv6 route 2001:db8:0:1::/64 2001:db8:0:13::1
    ! Backup Route via R2 (using a higher Administrative Distance)
    ipv6 route 2001:db8:0:1::/64 2001:db8:0:12::2 200

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify SLAAC | `ipconfig /all` (on PC1/PC2) | PCs have obtained a Global Unicast IPv6 address and a default gateway. |
| Verify Routing Table | `show ipv6 route` (on R1) | The route via R3 is installed (metric 0). The route via R2 is a floating static route (AD 200) and is not active. |
| End-to-End Ping | `ping 2001:db8:0:3::2` (from PC1) | Successful replies from PC2 (via the primary path). |
| Path Tracing | `traceroute 2001:db8:0:3::2` (from PC1) | The path goes through R1 -> R3 directly (not through R2). |

## What I Learned

- **SLAAC:** How routers use Router Advertisements (RAs) to provide network prefixes to end hosts, allowing them to generate their own IPv6 addresses without a DHCP server.
- **Floating Static Routes (IPv6):** How to configure a backup path by appending a higher Administrative Distance (AD) at the end of the `ipv6 route` command.
- **Path Selection:** How the router chooses the path with the lowest Administrative Distance and metric.
- **Link-Local Routing:** Using link-local addresses as next-hops for IPv6 static routes.


---
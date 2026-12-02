# Day 25: IPv6 EUI-64 Addressing & Static Routing

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Configure IPv6 addresses using the EUI-64 format on router interfaces, enable IPv6 link-local addressing without explicit global addresses, and configure IPv6 static routes to enable end-to-end connectivity between two separate IPv6 subnets.

## Network Topology

![Lab Topology](lab-day-25-screenshot.png)

## Devices Used

| Device | Type | IP Address | Role |
|--------|------|------------|------|
| R1 | Router | 2001:db8:0:1::/64 (G0/1 via EUI-64), Link-Local (G0/0) | Edge Router (Left) |
| R2 | Router | 2001:db8:0:2::/64 (G0/1 via EUI-64), Link-Local (G0/0) | Edge Router (Right) |
| SW1 | Switch | N/A | LAN Switch for PC1 |
| SW2 | Switch | N/A | LAN Switch for PC2 |
| PC1 | Host | 2001:db8:0:1::/64 (Static) | End User |
| PC2 | Host | 2001:db8:0:2::/64 (Static) | End User |

## Configuration Steps

### Task 1: Configure IPv6 Addresses using EUI-64 on R1 and R2
*(Note: The `eui-64` keyword tells the router to automatically generate the host portion of the IPv6 address based on the interface's MAC address).*

**On R1:**

    configure terminal
    ipv6 unicast-routing
    interface g0/1
     ipv6 address 2001:db8:0:1::/64 eui-64
     no shutdown

**On R2:**

    configure terminal
    ipv6 unicast-routing
    interface g0/1
     ipv6 address 2001:db8:0:2::/64 eui-64
     no shutdown

### Task 2: Configure IPv6 Addresses and Default Gateways on PCs
Go to the GUI of **PC1** and **PC2** (Desktop -> IP Configuration) and set the following:

- **PC1:** IPv6 Address: `2001:db8:0:1::2`, Prefix: `/64`, Default Gateway: *(Use the Link-Local address of R1's G0/1 interface. You can find it by running `show ipv6 interface brief` on R1).*
- **PC2:** IPv6 Address: `2001:db8:0:2::2`, Prefix: `/64`, Default Gateway: *(Use the Link-Local address of R2's G0/1 interface).*

### Task 3: Enable IPv6 on the Link between Routers (G0/0)
We need to enable IPv6 on the point-to-point link, but we don't need a global unicast address. Link-local addresses are sufficient for routing between directly connected routers.

**On R1:**

    configure terminal
    interface g0/0
     ipv6 enable
     no shutdown

**On R2:**

    configure terminal
    interface g0/0
     ipv6 enable
     no shutdown

### Task 4: Configure IPv6 Static Routes
To allow PC1 to ping PC2, R1 needs a route to the `2001:db8:0:2::/64` network, and R2 needs a route to the `2001:db8:0:1::/64` network.

**On R1:**
*(Replace `FE80::...` with the actual link-local address of R2's G0/0 interface).*

    configure terminal
    ipv6 route 2001:db8:0:2::/64 FE80::XXXX:XXXX:XXXX:XXXX

**On R2:**
*(Replace `FE80::...` with the actual link-local address of R1's G0/0 interface).*

    configure terminal
    ipv6 route 2001:db8:0:1::/64 FE80::XXXX:XXXX:XXXX:XXXX

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify EUI-64 | `show ipv6 interface g0/1` | The Global Unicast address shows the MAC address embedded in the host portion (e.g., `...FF:FE...`). |
| Verify Link-Local | `show ipv6 interface brief` | G0/0 interfaces have `FE80::` addresses (automatically generated). |
| Verify Routing | `show ipv6 route` | Static routes (`S`) to the remote subnets are present. |
| End-to-End Ping | `ping 2001:db8:0:2::2` (from PC1) | Successful replies from PC2. |

## What I Learned

- **EUI-64 Format:** How IPv6 addresses are automatically generated using the interface's 48-bit MAC address by inserting `FF:FE` in the middle and flipping the 7th bit.
- **IPv6 Link-Local:** The importance of link-local addresses (`FE80::/10`) for communication between directly connected routers.
- **`ipv6 enable` command:** How to enable IPv6 processing on an interface without assigning a global unicast address.
- **IPv6 Static Routing:** How to use link-local addresses as the next-hop for IPv6 static routes.


---

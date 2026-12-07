# Day 27: Standard and Numbered ACL Configuration

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Configure OSPF to ensure full network connectivity between all PCs and servers, then implement Standard Numbered ACLs (on R1) and Standard Named ACLs (on R2) to enforce specific network security policies and restrict traffic based on source IP addresses.

## Network Topology

![Lab Topology](lab-day-27-screenshot.png)

## Devices Used

| Device | Type | IP Address | Role |
|--------|------|------------|------|
| R1 | Router | 172.16.1.254/24, 203.0.113.1/30 | Edge Router (Left) |
| R2 | Router | 192.168.2.254/24, 203.0.113.2/30, 192.168.1.254/24 | Edge Router (Right) |
| SW1, SW2, SW3, SW4 | Switch | N/A | Layer 2 Switches |
| PC1 | Host | 172.16.1.1/24 | End User |
| PC2 | Host | 172.16.1.2/24 | End User |
| PC3 | Host | 172.16.2.1/24 | End User |
| PC4 | Host | 172.16.2.2/24 | End User |
| SRV1 | Server | 192.168.1.100/24 | Internal Server 1 |
| SRV2 | Server | 192.168.2.100/24 | Internal Server 2 |

## Configuration Steps

### Task 1: Configure OSPF for Full Connectivity
We need to enable OSPF on R1 and R2 so all subnets are reachable before applying ACLs.

**On R1:**

    configure terminal
    router ospf 1
     network 172.16.1.0 0.0.0.255 area 0
     network 172.16.2.0 0.0.0.255 area 0
     network 203.0.113.0 0.0.0.3 area 0

**On R2:**

    configure terminal
    router ospf 1
     network 192.168.1.0 0.0.0.255 area 0
     network 192.168.2.0 0.0.0.255 area 0
     network 203.0.113.0 0.0.0.3 area 0

### Task 2: Configure ACLs

**Policy 1: Only PC1 (172.16.1.1) and PC3 (172.16.2.1) can access 192.168.1.0/24.**
Since this is a **Standard ACL** (filters only by Source IP), it must be placed **closest to the destination** (on R2, outbound towards the 192.168.1.0 network).

**On R2 (Standard Named ACL):**

    configure terminal
    ip access-list standard ALLOW_PC1_PC3_TO_SRV1
     permit host 172.16.1.1
     permit host 172.16.2.1
     deny any
     exit
    interface g0/0
     ip access-group ALLOW_PC1_PC3_TO_SRV1 out

**Policies 2, 3, & 4: Block traffic between specific subnets.**
The rules state:
- Hosts in 172.16.2.0/24 cannot access 192.168.2.0/24.
- 172.16.1.0/24 cannot access 172.16.2.0/24.
- 172.16.2.0/24 cannot access 172.16.1.0/24.

Since these are between 172.16.1.0 and 172.16.2.0, we can use a Standard ACL on **R1** to block the 172.16.2.0/24 network from accessing the other two networks.

**On R1 (Standard Numbered ACL):**

    configure terminal
    access-list 10 deny 172.16.2.0 0.0.0.255
    access-list 10 permit any
    interface s0/0/0
     ip access-group 10 in

*(Note: Placing this inbound on R1's S0/0/0 interface prevents traffic from the 172.16.2.0 network from reaching ANY other network via R1, fulfilling rules 2, 3, and 4 simultaneously).*

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify OSPF | `show ip route` | All networks should be visible in the routing table. |
| Verify ACLs | `show access-lists` | ACLs 10 and ALLOW_PC1_PC3_TO_SRV1 are present with hit counts. |
| Ping Rule 1 | `ping 192.168.1.100` (from PC1/PC3) | **Success** |
| Ping Rule 1 (Deny) | `ping 192.168.1.100` (from PC2/PC4) | **Destination Unreachable (Blocked)** |
| Ping Rule 2,3,4 | `ping 172.16.2.1` (from PC1) | **Destination Unreachable (Blocked)** |

## What I Learned

- **Standard ACLs:** They filter based ONLY on the source IP address.
- **Placement Rule:** Standard ACLs should be placed as close to the destination as possible to avoid blocking traffic to unintended destinations.
- **Named vs Numbered:** How to configure both `ip access-list standard <name>` and `access-list <number>` syntax.
- **Implicit Deny:** The importance of the `deny any` (named) or `permit any` (numbered) commands at the end, and understanding the implicit deny at the end of every ACL.


---

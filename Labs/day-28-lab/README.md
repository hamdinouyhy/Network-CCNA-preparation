# Day 28: Extended ACL Configuration

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Configure Extended Access Control Lists (ACLs) to filter network traffic based on source IP, destination IP, and specific protocols/ports. The goal is to restrict specific hosts from communicating with specific servers based on service types.

## Network Topology

![Lab Topology](lab-day-28-screenshot.png)

## Devices Used

| Device | Type | IP Address | Role |
|--------|------|------------|------|
| R1 | Router | 172.16.1.254/24, 172.16.2.254/24, 203.0.113.1/30 | Edge Router (Left) |
| R2 | Router | 192.168.1.254/24, 192.168.2.254/24, 203.0.113.2/30 | Edge Router (Right) |
| SW1, SW2, SW3, SW4 | Switch | N/A | Layer 2 Switches |
| PC1 | Host | 172.16.1.1/24 | End User |
| PC2 | Host | 172.16.1.2/24 | End User |
| PC3 | Host | 172.16.2.1/24 | End User |
| PC4 | Host | 172.16.2.2/24 | End User |
| SRV1 | Server | 192.168.1.100/24 | Internal Server 1 (DNS) |
| SRV2 | Server | 192.168.2.100/24 | Internal Server 2 (HTTP/HTTPS) |

## Configuration Steps

### Task 1: Configure Extended ACLs on R1
According to Cisco best practices, Extended ACLs should be placed **as close to the source as possible**. Therefore, we will configure these ACLs on **R1** (specifically, inbound on the LAN interfaces).

**Policy A: Hosts in 172.16.2.0/24 cannot communicate with PC1 (172.16.1.1).**
This must be applied on R1's G0/1 interface (inbound) facing the 172.16.2.0/24 network.

**On R1:**

    configure terminal
    ip access-list extended BLOCK_TO_PC1
     deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1
     permit ip any any
     exit
    interface g0/1
     ip access-group BLOCK_TO_PC1 in

**Policy B: Hosts in 172.16.1.0/24 cannot access the DNS service on SRV1 (192.168.1.100).**
This must be applied on R1's G0/0 interface (inbound) facing the 172.16.1.0/24 network. DNS uses UDP and TCP port 53.

**On R1:**

    configure terminal
    ip access-list extended BLOCK_DNS_SRV1
     deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
     deny tcp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
     permit ip any any
     exit
    interface g0/0
     ip access-group BLOCK_DNS_SRV1 in

**Policy C: Hosts in 172.16.2.0/24 cannot access the HTTP or HTTPS services on SRV2 (192.168.2.100).**
Apply this to R1's G0/1 interface (inbound). HTTP is TCP port 80, and HTTPS is TCP port 443.

**On R1:**

    configure terminal
    ip access-list extended BLOCK_WEB_SRV2
     deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 80
     deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443
     permit ip any any
     exit
    interface g0/1
     ip access-group BLOCK_WEB_SRV2 in

*(Note: In a real scenario, you would combine these into a single efficient ACL per interface. For clarity in this lab, separate ACLs were created).*

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify ACLs | `show access-lists` | The defined Extended ACLs are present with hit counts increasing as traffic flows. |
| Test Policy A | `ping 172.16.1.1` (from PC3) | **Destination Unreachable (Blocked)** |
| Test Policy B | Web browser to `http://192.168.1.100` | Fails to connect (DNS port 53 is blocked, though direct HTTP might work if it doesn't need DNS resolution). |
| Test Policy C | Web browser to `http://192.168.2.100` | **Request Timeout (Blocked)** |
| Implicit Permit | `ping 192.168.1.100` (from PC1) | **Success** (Allowed by the `permit ip any any` statement). |

## What I Learned

- **Extended ACLs:** Unlike standard ACLs, these allow filtering based on Source IP, Destination IP, Protocol (IP, TCP, UDP, ICMP), and Port numbers.
- **ACL Placement:** Extended ACLs should be placed as close to the source network as possible to prevent unnecessary traffic from traversing the network.
- **Port Matching:** How to use `eq <port-number>` (e.g., `eq 80` for HTTP, `eq 53` for DNS) or name keywords (e.g., `eq www`, `eq domain`) in ACL statements.
- **Traffic Direction:** The importance of applying the `ip access-group` command inbound on the interface closest to the source.

---

# Day 31: DNS (Domain Name System)

---

## Course Reference

This lab is part of **Jeremy's IT Lab — CCNA 200-301 (Cisco Certified Network Associate)** course.

---

## Objective

Configure a default route to the Internet on R1, set `1.1.1.1` as the DNS server on both end hosts and R1, create static local host entries on R1, and analyze DNS query/response and ICMP traffic in Packet Tracer Simulation Mode.

---

## Network Topology

![Day 31 DNS Topology](lab-day-31-screenshot.png)

---

## Devices Used

| Device | Type | IP Address | Role |
| --- | --- | --- | --- |
| `1.1.1.1` | Server | 1.1.1.1 (via Internet) | External DNS Server |
| `youtube.com` | Server | Resolved via DNS (via Internet) | External Target Server |
| `R1` | Router | G0/0: 203.0.113.1/30, G0/1: 192.168.0.254/24 | Edge Router / Default Gateway |
| `SW1` | Switch | N/A | Layer 2 Switch (`192.168.0.0/24` LAN) |
| `PC1` | Host | 192.168.0.1/24 | End User |
| `PC2` | Host | 192.168.0.2/24 | End User |
| `PC3` | Host | 192.168.0.3/24 | End User |

---

## Configuration Steps

### Task 1: Configure a Default Route to the Internet on R1

Point all unknown destination traffic from R1 toward the next-hop IP on the `203.0.113.0/30` Internet link (`203.0.113.2`).

**On R1:**

```ios
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

### Task 2: Configure PC1, PC2, and PC3 to Use `1.1.1.1` as DNS Server

On **PC1**, **PC2**, and **PC3**:

- Open **Desktop → IP Configuration**
- Set **DNS Server** to **`1.1.1.1`**

### Task 3: Configure DNS and Local Host Entries on R1

Enable DNS lookup on R1, point it to `1.1.1.1`, and add static host table entries for R1, PC1, PC2, and PC3.

**On R1:**

```ios
configure terminal
ip domain-lookup
ip name-server 1.1.1.1
ip host R1 192.168.0.254
ip host PC1 192.168.0.1
ip host PC2 192.168.0.2
ip host PC3 192.168.0.3
end
ping PC1
```

### Task 4: Analyze DNS & ICMP in Simulation Mode

Switch Packet Tracer to **Simulation Mode**, open **PC1 → Desktop → Command Prompt**, and run:

```cmd
ping youtube.com
```

Observe the packet flow step by step:

1. **ARP** (if needed) resolves the MAC address of the default gateway (`192.168.0.254`).
2. **DNS Query (UDP port 53)** is sent from `PC1` to `1.1.1.1` asking for the IPv4 address of `youtube.com`.
3. **DNS Response** returns from `1.1.1.1` with the IP address of `youtube.com`.
4. **ICMP Echo Request / Reply** packets are then exchanged directly between `PC1` and `youtube.com`.

---

## Verification

| Test | Command | Expected Result |
| --- | --- | --- |
| Check Default Route | `show ip route` (on R1) | Shows `S* 0.0.0.0/0 [1/0] via 203.0.113.2` |
| Check Host Table | `show hosts` (on R1) | Lists `R1`, `PC1`, `PC2`, `PC3`, and DNS server `1.1.1.1` |
| Ping by Hostname | `ping PC1` (on R1) | Resolves `PC1` to `192.168.0.1` and receives replies |
| Simulation DNS Trace | `ping youtube.com` (on PC1) | Shows DNS query/response (UDP 53) followed by ICMP |
| Save Config | `write memory` (on R1) | Configuration saved to NVRAM |

---

## What I Learned

- **DNS Purpose:** Translates human-readable domain names (like `youtube.com`) into IP addresses over UDP port 53 so hosts can communicate.
- **Static Host Table (`ip host`):** Routers check their local host table first before sending a DNS query to the configured `ip name-server`.
- **Default Route (`0.0.0.0/0`):** Required so LAN hosts and the edge router can reach external DNS servers and Internet destinations.
- **Simulation Mode Visibility:** Tracing `ping youtube.com` confirms that name resolution (DNS) completes **before** the first ICMP Echo Request is sent.
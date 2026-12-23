# Day 32 Lab — DHCP (Server, Client & Relay Agent)

**Packet Tracer File:** `day32.pkt`

---

## Topology & Addressing

| Device | Interface | IP Address / Mask | Notes |
| :--- | :--- | :--- | :--- |
| **R2** | `G0/1` | `192.168.2.1 /24` | LAN gateway (`192.168.2.0/24`) |
| **R2** | `G0/0` | `203.0.113.1 /30` | WAN link toward R1 |
| **R1** | `G0/0` | DHCP (`203.0.113.2 /30`) | Configured as DHCP client |
| **R1** | `G0/1` | `192.168.1.1 /24` | LAN gateway (`192.168.1.0/24`) & relay agent |
| **PC1** | `Fa0` | DHCP (`192.168.1.11 /24`) | Via R1 relay to R2 (`POOL1`) |
| **PC2** | `Fa0` | DHCP (`192.168.2.11 /24`) | Directly from R2 (`POOL2`) |

---

## Lab Objectives

1. Configure DHCP excluded addresses and pools (`POOL1`, `POOL2`, `POOL3`) on **R2**.
2. Configure **R1** `G0/0` as a DHCP client and identify the leased IP address.
3. Configure **R1** as a DHCP relay agent for the `192.168.1.0/24` subnet.
4. Request DHCP leases from the CLI on **PC1** and **PC2**.

---

## Configuration

### 1. R2 — DHCP Pools & Excluded Addresses

```cisco
enable
configure terminal
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp excluded-address 203.0.113.1

ip dhcp pool POOL1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 domain-name jeremysitlab.com
exit

ip dhcp pool POOL2
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
 domain-name jeremysitlab.com
exit

ip dhcp pool POOL3
 network 203.0.113.0 255.255.255.252
exit

interface g0/0
 no shutdown
end
copy running-config startup-config
```

### 2. R1 — DHCP Client (`G0/0`) & Relay Agent (`G0/1`)

```cisco
enable
configure terminal
interface g0/0
 ip address dhcp
 no shutdown
exit

interface g0/1
 ip helper-address 203.0.113.1
exit
end
copy running-config startup-config
```

> **Answer (Task 2):** R1's `G0/0` interface received **`203.0.113.2`** (`255.255.255.252` / `/30`) from `POOL3` on R2.

### 3. PC1 & PC2 — Request DHCP Address (CLI)

On both **PC1** and **PC2** (`Desktop → Command Prompt`):

```cmd
ipconfig /renew
ipconfig /all
```

---

## Verification Commands

### On R2 (DHCP Server)
```cisco
show ip dhcp binding
show ip dhcp pool
```

### On R1 (DHCP Client & Relay)
```cisco
show ip interface brief
show running-config interface g0/1
```

### On PC1 & PC2
```cmd
ipconfig /all
ping 192.168.2.11
```

---

## Key Takeaways

- **`ip dhcp excluded-address`** reserves static IPs (gateways, servers, router links) so they are not leased to clients.
- **`ip address dhcp`** lets a router interface dynamically obtain its IP configuration from an upstream DHCP server.
- **`ip helper-address <server-ip>`** converts client DHCP broadcasts into unicast packets forwarded to a remote DHCP server across subnets (configured on the router interface facing the clients).
- **`show ip dhcp binding`** displays active leases (`IP ↔ MAC`).
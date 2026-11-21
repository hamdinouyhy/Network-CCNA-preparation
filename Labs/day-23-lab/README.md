# Day 23: HSRPv2 Configuration & Failover Testing

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Configure Hot Standby Router Protocol version 2 (HSRPv2) between two routers to provide first-hop redundancy for end hosts. Adjust priorities and enable preemption to control the active router, then test failover by shutting down the primary gateway.

## Network Topology

![Lab Topology](lab-day-23-screenshot.png)

## Devices Used

| Device | Type | IP Address | Role |
|--------|------|------------|------|
| R1 | Router | 10.0.1.253/24 | HSRP Standby / Backup Gateway |
| R2 | Router | 10.0.1.252/24 | HSRP Active / Primary Gateway |
| R3 | Router | 203.0.113.2/30, 203.0.113.5/30, 203.0.113.6/30 | ISP / WAN Router |
| SW1, SW2, SW3, SW4 | Switch | N/A | Layer 2 Switches |
| PC1 | Host | 10.0.1.1/24 | End User (Default GW: 10.0.1.254) |
| PC2 | Host | 10.0.1.2/24 | End User (Default GW: 10.0.1.254) |

*Note: The Virtual IP (VIP) is `10.0.1.254`, as indicated in the topology.*

## Configuration Steps

### Task 1: Pre-configuration Verification
*(Before configuring HSRP, PC1 and PC2 are likely using a specific router's IP as their default gateway. We will change this to the VIP).*

### Task 2: Configure HSRPv2 on R1 and R2
**On R1 (Configuring as Active with higher priority):**

    configure terminal
    interface g0/0
     standby version 2
     standby 1 ip 10.0.1.254
     standby 1 priority 150
     standby 1 preempt

**On R2 (Configuring as Standby with default priority):**

    configure terminal
    interface g0/0
     standby version 2
     standby 1 ip 10.0.1.254
     standby 1 priority 100

### Task 3: Update PC Default Gateways
Set the default gateway on **PC1** and **PC2** to the HSRP Virtual IP: `10.0.1.254`.

### Task 4: Failover Testing
1. Save the configuration on R1: `write memory` or `copy running-config startup-config`.
2. Shut down R1 or the interface: `interface g0/0` -> `shutdown`.
3. From PC1, ping `8.8.8.8` to verify R2 takes over.
4. Check the ARP table on PC1 (`arp -a`) to confirm the MAC address mapped to `10.0.1.254` changes to R2's MAC address.

### Task 5: Preemption Testing
1. Bring R1 back up: `interface g0/0` -> `no shutdown`.
2. Because `preempt` is configured and R1 has a higher priority (150), R1 will immediately reclaim the Active role from R2.

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify HSRP State | `show standby` | On R1: `Active`. On R2: `Standby`. |
| Verify VIP | `show standby brief` | Displays the virtual IP `10.0.1.254` and priorities. |
| Failover Test | `ping 8.8.8.8` (from PC1) | Ping continues successfully after R1 is shut down. |
| Preemption Test | `show standby` (on R1 after recovery) | R1 returns to `Active` state. |

## What I Learned

- **First-Hop Redundancy:** How HSRP provides a virtual IP and MAC address to end hosts, eliminating a single point of failure at the default gateway.
- **HSRP Priorities:** How the priority value determines the Active router. Higher is better (default is 100).
- **Preemption:** The critical role of the `preempt` command, which allows a router with a higher priority to take back the Active role if it recovers from a failure.
- **ARP Behavior:** How hosts learn the Virtual MAC address of the HSRP group and how this MAC changes during a failover event.


---
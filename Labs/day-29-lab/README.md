# Day 29: CDP and LLDP Neighbor Discovery Protocols

## Course Reference
This lab is part of **Jeremy's IT Lab** — CCNA 200-301 (Cisco Certified Network Associate) course.

## Objective
Utilize Cisco Discovery Protocol (CDP) to discover and document the network topology. Then, practice administrative tasks by disabling CDP on specific interfaces and globally, while subsequently enabling Link Layer Discovery Protocol (LLDP) globally and on specific interfaces for vendor-neutral discovery.

## Network Topology

![Lab Topology](lab-day-29-screenshot.png)

## Devices Used

| Device | Type | IP Address | Role |
|--------|------|------------|------|
| R1 | Router | 10.0.13.1/30, 192.168.1.254/24 | Edge Router (Left) |
| R2 | Router | 10.0.12.2/30, 10.0.23.2/30, 192.168.2.254/24 | Core Router (Top) |
| R3 | Router | 10.0.13.2/30, 10.0.23.1/30, 192.168.3.254/24 | Core Router (Bottom) |
| SW1, SW2, SW3 | Switch | N/A | Layer 2 Switches |
| PC1, PC2, PC3 | Host | 192.168.1.1, 192.168.2.1, 192.168.3.1 | End Users |

## Configuration Steps

### Task 1: Discover Missing IPs and Interface IDs using CDP
Run `show cdp neighbors detail` on the routers to map out the network and find the missing IP addresses and interface IDs.

*(Example from R1)*:
`show cdp neighbors detail`

### Task 2: Disable CDP on Switch Interfaces Connected to PCs
To prevent CDP advertisements from being sent to end-user devices, disable it on the access ports.

**On SW1, SW2, SW3:**

    configure terminal
    interface f0/10   ! (Adjust interface number based on topology: f0/1, f0/24, etc.)
     no cdp enable

### Task 3: Disable CDP Globally
Disable CDP completely on each network device as part of the lab instructions.

**On R1, R2, R3, SW1, SW2, SW3:**

    configure terminal
    no cdp run

### Task 4: Enable LLDP and Enable Tx/Rx on Interconnected Interfaces
LLDP is disabled by default. We must enable it globally and then enable transmit and receive functions on the interfaces connected to other network devices.

**On R1, R2, R3, SW1, SW2, SW3 (Globally):**

    configure terminal
    lldp run

**On interfaces connecting routers (e.g., R1 to R3):**

    configure terminal
    interface g0/0
     lldp transmit
     lldp receive

**On interfaces connecting switches to routers (e.g., SW1 to R1):**

    configure terminal
    interface g0/1
     lldp transmit
     lldp receive

*(Repeat this on all interconnected interfaces based on the topology).*

## Verification

| Test | Command | Expected Result |
|------|---------|-----------------|
| Verify CDP Off | `show cdp` | CDP is globally disabled. |
| Verify LLDP On | `show lldp` | LLDP is globally enabled. |
| Verify LLDP Neighbors | `show lldp neighbors` | Connected devices are listed. |
| Verify CDP (PC link) | `show cdp neighbors` (on switch) | The PC interface is not listed. |

## What I Learned

- **CDP vs LLDP:** CDP is Cisco proprietary, while LLDP is an open standard (IEEE 802.1AB). Both are Layer 2 discovery protocols.
- **Security Best Practices:** Disabling CDP/LLDP on edge ports facing end hosts prevents malicious actors from gathering information about the network infrastructure.
- **Interface-Level Control:** How to enable or disable protocols globally (`no cdp run`) versus per-interface (`no cdp enable`).
- **LLDP Configuration:** LLDP requires explicit enabling (`lldp run`) and per-interface Tx/Rx enabling, unlike CDP which is on by default.

---

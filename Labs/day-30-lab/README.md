# Day 30: NTP (Network Time Protocol)

---

## Course Reference

This lab is part of **Jeremy's IT Lab — CCNA 200-301 (Cisco Certified Network Associate)** course.

---

## Objective

Configure software clocks and local time zones on Cisco routers, synchronize R1 to an external NTP server over the Internet, configure R1 as a stratum 8 NTP master with authentication for R2 and R3, and enable NTP hardware calendar updates.

---

## Network Topology

![Day 30 NTP Topology](lab-day-30-screenshot.png)

---

## Devices Used

| Device | Type | IP Address | Role |
| --- | --- | --- | --- |
| SRV1 | Server | 1.1.1.1 (via Internet) | External NTP Server |
| R1 | Router | G0/0: 203.0.113.1/30, G0/1: 192.168.12.1/30, G0/2: 192.168.13.1/30 | Edge Router / Stratum 8 NTP Master |
| R2 | Router | G0/0: 192.168.12.2/30, G0/1: 192.168.23.1/30 | NTP Client (Authenticated) |
| R3 | Router | G0/0: 192.168.13.2/30, G0/1: 192.168.23.2/30 | NTP Client (Authenticated) |

---

## Configuration Steps

### Task 1: Configure the Software Clock (UTC)

Set the software clock on R1, R2, and R3 to 12:00:00 Dec 30 2020 (UTC).

**On R1, R2, R3 (Privileged EXEC Mode):**

```ios
clock set 12:00:00 30 Dec 2020
```

### Task 2: Configure the Local Time Zone

Configure the local time zone to match Mauritania (GMT / UTC+0).

**On R1, R2, R3:**

```ios
configure terminal
clock timezone GMT 0
```

### Task 3: Synchronize R1 to External NTP Server 1.1.1.1

Configure R1 to synchronize with NTP server `1.1.1.1` over the Internet.

**On R1:**

```ios
configure terminal
ntp server 1.1.1.1
```

*(Verify the stratum of `1.1.1.1` and R1 using `show ntp associations` and `show ntp status`.)*

### Task 4: Configure R1 as a Stratum 8 NTP Master with Authentication

Since `ntp source` is not available in Packet Tracer, R2 and R3 use R1's physical interface IP addresses (`192.168.12.1` and `192.168.13.1`).

**On R1:**

```ios
configure terminal
ntp master 8
ntp authenticate
ntp authentication-key 1 md5 <your-key>
ntp trusted-key 1
```

**On R2:**

```ios
configure terminal
ntp authenticate
ntp authentication-key 1 md5 <your-key>
ntp trusted-key 1
ntp server 192.168.12.1 key 1
```

**On R3:**

```ios
configure terminal
ntp authenticate
ntp authentication-key 1 md5 <your-key>
ntp trusted-key 1
ntp server 192.168.13.1 key 1
```

### Task 5: Update Hardware Calendars via NTP

Enable NTP to update the hardware calendars *(cannot be viewed in Packet Tracer)*.

**On R1, R2, R3:**

```ios
configure terminal
ntp update-calendar
```

---

## Verification

| Test | Command | Expected Result |
| --- | --- | --- |
| Check Software Clock | `show clock` | Displays configured time and GMT timezone |
| Check NTP Status | `show ntp status` | Clock is synchronized with active stratum |
| Check NTP Associations | `show ntp associations` | Active NTP server marked with `*~` (synced) |
| Save Config | `write memory` | Configuration saved to NVRAM |

---

## What I Learned

- **NTP Hierarchy (Stratum):** Stratum 0 is the reference clock, stratum 1 connects directly to it, and each client operates one stratum higher than its server.
- **Software Clock & Timezone:** Configure `clock set` in privileged EXEC mode and `clock timezone` in global config mode.
- **NTP Authentication:** Enabling `ntp authenticate`, `ntp authentication-key`, and `ntp trusted-key` protects routers from rogue NTP spoofing.
- **Hardware Calendar Sync:** `ntp update-calendar` keeps the router's hardware clock synchronized with NTP time.
<div align="center">

# 🎭 VLAN Hopping: Native VLAN & Trunk Port Exposure
### How a Host on a Trunk Port Reaches a VLAN Without Any VLAN Setup – Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-blue?style=for-the-badge)
![CCNA](https://img.shields.io/badge/CCNA-CCNP-orange?style=for-the-badge)
![Security](https://img.shields.io/badge/Layer%202-VLAN%20Hopping-red?style=for-the-badge)
![Switching](https://img.shields.io/badge/Topic-Switching-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Topology](#-topology)
4. [Addressing & VLAN Plan](#-addressing--vlan-plan)
5. [Theory: VLAN Hopping](#-theory-vlan-hopping)
6. [Configuration](#-configuration)
7. [Stage-by-Stage Verification](#-stage-by-stage-verification)
8. [Why It Works](#-why-it-works)
9. [Mitigation Guide](#-mitigation-guide)
10. [Key Takeaways](#-key-takeaways)
11. [Troubleshooting](#-troubleshooting)
12. [Possible Improvements](#-possible-improvements)
13. [Files in this Repository](#-files-in-this-repository)
14. [Author](#-author)

---

## 🎯 Project Overview

VLANs separate traffic at Layer 2, but the separation is only as strong as the switch port configuration. **VLAN hopping** is a family of attacks where a host ends up in a VLAN it should not reach.

In this lab, a Cisco **2950-24** switch (`SW`) connects two PCs:

- **PC0** is on **Fa0/1**, an access port in **VLAN 10**.
- **PC1** is on **Fa0/24**, a **trunk port** (allowed VLANs 1 and 10, **native VLAN 10**).

PC1 has no VLAN configuration, yet it can talk to PC0 in VLAN 10, because the switch places PC1's **untagged** frames into the **native VLAN**. This is the exposure that VLAN hopping attacks depend on.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer |
| Devices | 1 × Cisco 2950-24 switch (`SW`), 2 × PC-PT |
| VLAN | VLAN 10 (default name `VLAN0010`) |
| PC0 | Fa0/1, access, VLAN 10 |
| PC1 | Fa0/24, **trunk**, allowed 1,10, **native VLAN 10** |
| Result | Ping works both ways with 0% loss |

---

## 🎯 Objectives

- ✅ Create a VLAN and assign an access port to it
- ✅ Configure a trunk port with a custom native VLAN
- ✅ Connect an end device to the trunk port
- ✅ Show that the device reaches VLAN 10 without any VLAN configuration
- ✅ Verify with `show vlan brief` and `show interfaces trunk`
- ✅ Understand the two classic VLAN hopping techniques
- ✅ Learn the mitigation checklist

---

## 🗺️ Topology

```
                      ┌────────────────────────┐
                      │ PC1                    │
                      │ 192.168.1.2            │
                      │ no VLAN configuration  │
                      └───────────┬────────────┘
                                  │  Fa0/24  TRUNK
                                  │  allowed 1,10 · native VLAN 10
                            ┌─────┴─────┐
                            │    SW     │
                            │  2950-24  │
                            └─────┬─────┘
                                  │  Fa0/1  ACCESS VLAN 10
                      ┌───────────┴────────────┐
                      │ PC0                    │
                      │ 192.168.1.3  (VLAN 10) │
                      └────────────────────────┘
```

![Topology](topology.png)

> 📝 The Packet Tracer label says "Trunk Port F1/24". The configured port is **Fa0/24**, as the commands and `show interfaces trunk` confirm.

---

## 🧾 Addressing & VLAN Plan

| Device | IP Address | Switch Port | Port Mode | VLAN |
|---|---|---|---|---|
| PC0 | 192.168.1.3/24 | Fa0/1 | Access | 10 |
| PC1 | 192.168.1.2/24 | Fa0/24 | **Trunk** | Native VLAN 10 (untagged) |

> The subnet mask is not shown in the screenshots. /24 is assumed, because both hosts are in the same 192.168.1.0 network and ping each other.

### Port settings

| Port | Mode | Access VLAN | Allowed VLANs | Native VLAN |
|---|---|---|---|---|
| Fa0/1 | access | 10 | n/a | n/a |
| Fa0/24 | trunk | n/a | 1,10 | **10** |
| Fa0/2 – Fa0/23 | default (VLAN 1) | 1 | n/a | n/a |

---

## 📚 Theory: VLAN Hopping

### Native VLAN in one minute

On an 802.1Q trunk, every frame carries a VLAN tag **except** frames of the **native VLAN**, which are sent **untagged**. When a switch receives an **untagged** frame on a trunk port, it assigns the frame to the native VLAN. The default native VLAN is **VLAN 1**.

### The two classic VLAN hopping techniques

| Technique | How it works | What the attacker needs |
|---|---|---|
| **Switch spoofing** | The attacker's device pretends to be a switch and negotiates a trunk using **DTP**. The port becomes a trunk and carries traffic for every allowed VLAN. | A user port in `dynamic auto` or `dynamic desirable` mode |
| **Double tagging** | The attacker sends a frame with **two** 802.1Q tags. The first switch removes the outer tag (because it matches the native VLAN) and forwards the frame on the trunk. The next switch reads the inner tag and delivers the frame into the **target VLAN**. | The attacker's port is in the **native VLAN**, and the target VLAN is allowed on the trunk. Works one way only (no replies). |

### How this lab relates

| Condition | In this lab |
|---|---|
| An end device is connected to a **trunk port** | ✅ PC1 on Fa0/24 |
| The native VLAN is **the same VLAN real hosts use** | ✅ Native VLAN 10 = VLAN of PC0 |
| The device needs no VLAN configuration | ✅ Untagged frames are enough |

The screenshots show the **exposure** (reachability into VLAN 10). They do not show a crafted double-tagged frame.

---

## ⚙️ Configuration

### 🔹 Switch `SW`

```cisco
SW(config)# vlan 10

! ---- PC0: access port in VLAN 10 ----
SW(config)# interface fastEthernet 0/1
SW(config-if)# switchport mode access
SW(config-if)# switchport access vlan 10

! ---- PC1: trunk port with native VLAN 10 ----
SW(config)# interface fastEthernet 0/24
SW(config-if)# switchport mode trunk
SW(config-if)# switchport trunk allowed vlan 1,10
SW(config-if)# switchport trunk native vlan 10
```

### 🔹 End devices

| Device | IP Address | Gateway / VLAN settings |
|---|---|---|
| PC0 | 192.168.1.3 | None needed |
| PC1 | 192.168.1.2 | **No VLAN configuration** (that is the point of the lab) |

---

## ✅ Stage-by-Stage Verification

### 🧪 Stage 1: VLAN table

```text
SW#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/2, Fa0/3, Fa0/4, Fa0/5
                                                Fa0/6, Fa0/7, Fa0/8, Fa0/9
                                                Fa0/10, Fa0/11, Fa0/12, Fa0/13
                                                Fa0/14, Fa0/15, Fa0/16, Fa0/17
                                                Fa0/18, Fa0/19, Fa0/20, Fa0/21
                                                Fa0/22, Fa0/23
10   VLAN0010                         active    Fa0/1
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

| Line | Meaning |
|---|---|
| `10 VLAN0010 active Fa0/1` | VLAN 10 exists (default name `VLAN0010`) and holds PC0's port |
| `1 default ... Fa0/2 – Fa0/23` | All unused ports are still in VLAN 1 and not shut down |
| Fa0/24 is **not listed** | Trunk ports do not belong to a single VLAN, so `show vlan brief` hides them |

---

### 🧪 Stage 2: Trunk status

```text
SW#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Fa0/24      on           802.1q         trunking      10

Port        Vlans allowed on trunk
Fa0/24      1,10

Port        Vlans allowed and active in management domain
Fa0/24      1,10

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/24      1,10
```

| Line | Meaning |
|---|---|
| `Mode on` | The port is a **hard-coded trunk** (`switchport mode trunk`) |
| `Encapsulation 802.1q` | Standard VLAN tagging |
| `Status trunking` | A trunk is **up** on the port where PC1 is connected |
| `Native vlan 10` | Untagged frames received here are placed in **VLAN 10** |
| `Vlans allowed 1,10` | Only VLANs 1 and 10 can cross this trunk |
| `STP forwarding 1,10` | Both VLANs are forwarding on Fa0/24 |

---

### 🧪 Stage 3: PC0 → PC1

```text
C:\>ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:

Reply from 192.168.1.2: bytes=32 time<1ms TTL=128
Reply from 192.168.1.2: bytes=32 time<1ms TTL=128
Reply from 192.168.1.2: bytes=32 time<1ms TTL=128
Reply from 192.168.1.2: bytes=32 time=13ms TTL=128

Ping statistics for 192.168.1.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 13ms, Average = 3ms
```

| Line | Meaning |
|---|---|
| `Reply from 192.168.1.2` | PC0 (VLAN 10) reaches PC1 on the trunk port |
| `Received = 4, Lost = 0` | No packet loss in either direction |
| `time=13ms` | A slower reply, typical of the first exchange while MAC addresses are learned |
| `TTL=128` | Same Layer 3 segment. No router was crossed. |

---

### 🧪 Stage 4: PC1 → PC0

```text
C:\>ping 192.168.1.3

Pinging 192.168.1.3 with 32 bytes of data:

Reply from 192.168.1.3: bytes=32 time<1ms TTL=128
Reply from 192.168.1.3: bytes=32 time<1ms TTL=128
Reply from 192.168.1.3: bytes=32 time<1ms TTL=128
Reply from 192.168.1.3: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

| Line | Meaning |
|---|---|
| `Reply from 192.168.1.3` | ✅ PC1 reaches PC0, a host in VLAN 10 |
| `Lost = 0 (0% loss)` | Two-way communication |

✅ **Result:** a device connected to a trunk port, with no VLAN configuration, is in the same Layer 2 domain as VLAN 10.

---

## 🔍 Why It Works

```
 PC1 sends a normal (untagged) frame
        │
        ▼
 Fa0/24  (TRUNK, native VLAN 10)
        │  untagged frame on a trunk → assigned to the NATIVE VLAN
        ▼
 Frame is placed in VLAN 10
        │
        ▼
 Switch forwards it to Fa0/1 (access VLAN 10) → PC0 receives it
        │
        ▼
 PC0 replies untagged on Fa0/1 → VLAN 10 → leaves Fa0/24 untagged (native VLAN) → PC1
```

| Fact | Consequence |
|---|---|
| Untagged frames on a trunk join the native VLAN | PC1 needs no tagging |
| Native VLAN (10) = access VLAN of PC0 (10) | PC1 and PC0 share a broadcast domain |
| Fa0/24 is a hard trunk | Nothing on the port checks that the device is a real switch |

---

## 🛡️ Mitigation Guide

> The commands in this section were **not** run in the screenshots. They are the recommended hardening steps. Run them and add your own screenshots.

### 🔹 1. Use a dedicated, unused native VLAN

```cisco
SW(config)# vlan 999
SW(config-vlan)# name NATIVE-UNUSED
SW(config)# interface fastEthernet 0/24
SW(config-if)# switchport trunk native vlan 999
```

**Expected result:** PC1's untagged frames land in VLAN 999 (no hosts), so the ping to PC0 in VLAN 10 should **fail**.

### 🔹 2. Hard-set user ports to access mode and turn DTP off

```cisco
SW(config)# interface range fastEthernet 0/2 - 23
SW(config-if-range)# switchport mode access
SW(config-if-range)# switchport nonegotiate
```

This blocks **switch spoofing**. A user port can never become a trunk.

### 🔹 3. Shut down unused ports and park them in a black-hole VLAN

```cisco
SW(config)# vlan 998
SW(config-vlan)# name BLACKHOLE
SW(config)# interface range fastEthernet 0/2 - 23
SW(config-if-range)# switchport access vlan 998
SW(config-if-range)# shutdown
```

### 🔹 4. Prune the trunk's allowed VLAN list

```cisco
SW(config-if)# switchport trunk allowed vlan 10
```

Only allow the VLANs that truly need to cross the trunk.

### 🔹 5. Tag the native VLAN (where supported)

```cisco
SW(config)# vlan dot1q tag native
```

This forces tagging of native VLAN frames, which defeats **double tagging**. It is not available on every platform (for example older 2950 images).

### 🔹 6. Never put users in VLAN 1

Leave VLAN 1 for control-plane traffic only.

### Mitigation matrix

| Attack | Main defence |
|---|---|
| Switch spoofing (DTP) | `switchport mode access` + `switchport nonegotiate` on user ports |
| Double tagging | Unused native VLAN, tag the native VLAN, no user ports in the native VLAN |
| Exposed trunk | Only connect real switches to trunk ports, and prune allowed VLANs |
| Unused ports | Shut down and move to a black-hole VLAN |

---

## 🏆 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | Untagged frames received on a trunk port are placed in the **native VLAN**. |
| 2 | A host on a trunk port can reach the native VLAN without any VLAN configuration. |
| 3 | A trunk port should connect **only** to switches (or other trusted network devices). |
| 4 | **Switch spoofing** abuses DTP. **Double tagging** abuses the native VLAN. |
| 5 | Use an **unused** native VLAN. Never a user VLAN and never VLAN 1. |
| 6 | Set `switchport mode access` and `switchport nonegotiate` on every user port. |
| 7 | `show interfaces trunk` is the quickest way to see where trunks are up and what native VLAN they use. |
| 8 | Security configuration should be **verified**. Test it, then prove it fails after hardening. |

---

## 🛠️ Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| Native VLAN mismatch log between switches | Different native VLAN on each end | Use the same native VLAN on both trunk ends |
| Host on trunk cannot reach the VLAN | Native VLAN not in the allowed list | Add it to `switchport trunk allowed vlan` |
| Trunk port missing from `show vlan brief` | Normal behaviour for trunk ports | Use `show interfaces trunk` |
| Port unexpectedly becomes a trunk | Port left in `dynamic auto/desirable` | Set `switchport mode access` and `switchport nonegotiate` |
| VLAN has a generic name | `vlan 10` entered without a name | `name <label>` under the VLAN |

**Useful commands**

```cisco
show vlan brief
show interfaces trunk
show interfaces fa0/24 switchport
show running-config interface fa0/24
```

---

## 🚀 Possible Improvements

| Idea | Benefit |
|---|---|
| Move the native VLAN to an unused VLAN and **re-run the ping** | Proves the mitigation works |
| Add a **second switch** and a host in a different VLAN | Reproduce a real double-tagging path across two switches |
| Test a port in `dynamic desirable` mode | Show switch spoofing through DTP |
| Shut down Fa0/2 – Fa0/23 | Remove the unused-port exposure visible in `show vlan brief` |
| Add **port security** and **DHCP snooping** | Layer 2 defence in depth |
| Name the VLAN (`name USERS`) | Clearer documentation |

---

## 📁 Files in this Repository

| File | Description |
|---|---|
| `VLAN-HOPPING-ATTACK.pkt` | Packet Tracer lab file |
| `topology.png` | Topology with the configuration box |
| `01-vlan-and-trunk-verification.png` | `show vlan brief` and `show interfaces trunk` |
| `02-pc1-ping-pc0.png` | Ping from PC1 to PC0 |
| `03-pc0-ping-pc1.png` | Ping from PC0 to PC1 |
| `README.md` | This documentation |

---

## 📸 Screenshots

**VLAN and trunk verification**

![VLAN and trunk verification](01-vlan-and-trunk-verification.png)

**PC1 ping PC0**

![PC1 ping PC0](02-pc1-ping-pc0.png)

**PC0 ping PC1**

![PC0 ping PC1](03-pc0-ping-pc1.png)

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)

⭐ If this lab helped you, please star the repository!

</div>

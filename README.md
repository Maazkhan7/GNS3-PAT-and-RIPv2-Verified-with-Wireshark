<div align="center">

# GNS3: PAT and RIPv2, Verified with Wireshark

![Lab](https://img.shields.io/badge/Lab-GNS3-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-GNS3-2ea44f)

</div>

---

## Overview

Four VLANs reach the outside through PAT on R1. Wireshark on the serial link proves that no private address leaves the network.

| Item | Detail |
|---|---|
| **Lab date** | 12 May 2026 |
| **Switch** | IOU1, multilayer, with SVIs for the VLANs |
| **Routing** | RIPv2 without auto-summary |
| **NAT router** | R1, inside Fa0/0 (20.1.1.1), outside S0/0 (1.1.1.1) |
| **ISP** | R2, with the host 10.1.1.2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
interface FastEthernet0/0
 ip address 20.1.1.1 255.255.255.0
 ip nat inside
interface Serial0/0
 ip address 1.1.1.1 255.255.255.0
 ip nat outside
!
router rip
 version 2
 network 1.0.0.0
 network 20.0.0.0
 no auto-summary
!
access-list 10 permit 192.168.1.0 0.0.0.255
access-list 10 permit 192.168.2.0 0.0.0.255
access-list 10 permit 192.168.3.0 0.0.0.255
access-list 10 permit 192.168.4.0 0.0.0.255
```

## Verification

### Wireshark serial link

On the wire the source is 20.1.1.1. RIPv2 updates go to 224.0.0.9.

![Wireshark serial link](01-wireshark-serial-link.png)

### NAT translations and statistics

Each ping of 192.168.3.2 has its own port number. 5 active translations.

![NAT translations and statistics](02-nat-translations-and-statistics.png)

### R1 route table

R1 learns the VLANs from the switch and 10.1.1.0 from the ISP.

![R1 route table](03-r1-route-table.png)

### Switch route table

The switch is a router too: SVIs and RIP routes.

![Switch route table](04-switch-route-table.png)

### R2 route table

The ISP router.

![R2 route table](05-r2-route-table.png)

### PC1 DHCP after retries

PC1 gets an address on the third try, when the DHCP service was ready.

![PC1 DHCP after retries](06-pc1-dhcp-after-retries.png)

### PC4 DHCP after retries

The same on PC4.

![PC4 DHCP after retries](07-pc4-dhcp-after-retries.png)

### PC3 DHCP

PC3 gets its address at once.

![PC3 DHCP](08-pc3-dhcp.png)

### PC1 ping outside

PC1 pings 10.1.1.2. The first two packets are lost.

![PC1 ping outside](09-pc1-ping-outside.png)

### PC3 ping outside

PC3: 5 of 5.

![PC3 ping outside](10-pc3-ping-outside.png)

> 📝 **Note:** PAT uses the address of Fa0/0 (20.1.1.1), not the outside interface. It works here because RIP advertises 20.1.1.0. The usual form is `interface Serial0/0 overload`.

## Key Takeaways

- A packet capture on the outside link is the strongest proof for NAT.
- With `ping`, PAT uses the ICMP id instead of a port number.
- RIPv2 uses multicast 224.0.0.9, not broadcast like RIPv1.

## Files

| File | Description |
|---|---|
| `gns3-project.gns3` | GNS3 project file |
| `captures/R1-R2-serial.pcap` | Wireshark capture |
| `configs/R1.cfg` | Saved router configuration, passwords removed |
| `configs/R2.cfg` | Saved router configuration, passwords removed |
| `topology.png` | Network diagram |
| `01-wireshark-serial-link.png` to `10-pc3-ping-outside.png` | Verification screenshots |

*Lab completed on 12 May 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>

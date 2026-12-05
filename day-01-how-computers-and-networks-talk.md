# Day 1: How computers and networks talk

- **Track:** SOC Analyst L1 and VAPT foundation
- **Lab run:** Fri Dec 4 to Sat Dec 5, 2026
- **Scope:** my own lab only (Windows host, two VirtualBox VMs, one Ubuntu laptop, one router used as a switch)

## Objective
Understand packets, IP addresses and networks. Inventory every interface in my lab, predict who can reach whom, then verify with ping.

## Lab setup
| Machine | Role |
|---|---|
| Windows 11 laptop (TUF) | Host. Wired to the router; Wi-Fi to a phone hotspot for internet. |
| Win11-Lab (VM) | NAT adapter plus bridged adapter |
| Kali (VM) | NAT adapter plus bridged adapter |
| Ubuntu laptop (Pavilion) | Wired to the router; Wi-Fi to the hotspot |
| Router | Used as a switch for 192.168.50.0/24, no internet uplink |

## Inventory (masked)
| Machine | Interface | Type | Mode / link | IPv4 | Gateway | MAC | Assigned |
|---|---|---|---|---|---|---|---|
| Windows host | Ethernet | Physical | Cable to router | 192.168.50.10/24 | none | BC:FC:E7:XX:XX:XX | Static |
| Windows host | Wi-Fi | Physical | Phone hotspot | 10.98.60.203/24 | 10.98.60.75 | F8:3D:C6:XX:XX:XX | DHCP |
| Windows host | Ethernet 3 | Virtual | Host-only #2, unused | 10.9.8.1/24 | none | 0A:00:27:XX:XX:XX | Static |
| Windows host | not captured | Virtual | Host-only #1, unused | 192.168.56.1 | none | not captured | not captured |
| DESKTOP-1PARG47 | Ethernet | Virtual | NAT | 10.0.2.15/24 | 10.0.2.2 | 08:00:27:XX:XX:XX | DHCP |
| DESKTOP-1PARG47 | Ethernet 2 | Virtual | Bridged | 192.168.50.30/24 | none | 08:00:27:XX:XX:XX | Static |
| kali | eth0 | Virtual | NAT | 10.0.2.15/24 | 10.0.2.2 | 08:00:27:XX:XX:XX | DHCP |
| kali | eth1 | Virtual | Bridged | 192.168.50.31/24 | none | 08:00:27:XX:XX:XX | Static |
| Ubuntu laptop | eno1 | Physical | Cable to router | 192.168.50.20/24 | none | 38:EA:A7:XX:XX:XX | Static |
| Ubuntu laptop | wlo1 | Physical | Phone hotspot | 10.98.60.5/24 | 10.98.60.75 | F4:B7:E2:XX:XX:XX | DHCP |

## Networks found
| Network | Interfaces | Gateway |
|---|---|---|
| 192.168.50.0/24 (lab, via router) | Host Ethernet, Ubuntu eno1, Win11-Lab Ethernet 2, Kali eth1 | none |
| 10.98.60.0/24 (hotspot) | Host Wi-Fi, Ubuntu wlo1 | 10.98.60.75 (shared) |
| 10.0.2.0/24 (Win11-Lab NAT) | Win11-Lab Ethernet | 10.0.2.2 |
| 10.0.2.0/24 (Kali NAT) | Kali eth0 | 10.0.2.2 |

The two NAT networks share an address range but are separate networks.

## Results

### Lab network (192.168.50.0/24), all 12 directed pairs
| From \ To | .10 Host | .20 Ubuntu | .30 Win11-Lab | .31 Kali |
|---|---|---|---|---|
| **Host** | – | Reply, TTL 64 | Reply, TTL 128 | Reply, TTL 64 |
| **Ubuntu** | Reply, TTL 128 | – | Reply, TTL 128 | Reply, TTL 64 |
| **Win11-Lab** | Reply, TTL 128 | Reply, TTL 64 | – | Reply, TTL 64 |
| **Kali** | Reply, TTL 128 | Reply, TTL 64 | Reply, TTL 128 | – |

The predicted matrix was not recorded before testing.

### Other tests
| Test | Result |
|---|---|
| NAT gateway 10.0.2.2 from each VM | Replied (Kali TTL 64, Win11-Lab TTL 128) |
| Each VM pinging its own 10.0.2.15 | Replied; Kali 0.03 ms (never left the machine) |
| Host Wi-Fi to Ubuntu Wi-Fi (hotspot) | Replied, times from 2 ms to 935 ms |
| Ubuntu Wi-Fi to host Wi-Fi (hotspot) | **100% loss** |
| Both to hotspot gateway 10.98.60.75 | Replied |
| 8.8.8.8 from all four machines | Replied (TTL 117; Ubuntu 112) |
| Loopback 127.0.0.1 on host | Replied, under 1 ms, TTL 128 |

## Findings
| # | Observation | Cause | Status |
|---|---|---|---|
| 1 | Both Windows machines answered ping | Custom inbound ICMP rule enabled during setup | Confirmed |
| 2 | Ubuntu to host over Wi-Fi failed; host to Ubuntu worked | The rule only accepts ping from 192.168.50.0/24; the host's own request let the reply back in (stateful firewall) | Confirmed |
| 3 | Slow, erratic hotspot replies | Wi-Fi power save is on | Probable, untested |
| 4 | Ubuntu TTL 112 vs 117 on the others | Unknown | Open |
| 5 | NAT gateway returned TTL matching the sender's OS | May reuse the sender's TTL | Hypothesis |
| 6 | Both VMs hold 10.0.2.15 | Separate NAT networks | Confirmed |
| 7 | The lab network has no internet | No default gateway on any 192.168.50.x interface | Confirmed |

**Hypotheses I ruled out with evidence:** firewall profile (Public or Private), hotspot client isolation, a changed Wi-Fi address, a disabled firewall.

## Reflection
1. **A packet is a labelled chunk of data:** a header (source, destination, protocol, TTL) plus a payload. Every ping in my lab was one small packet each way.
2. **An IP belongs to an interface, not a machine,** and the same range can exist on separate networks. My two VMs both hold 10.0.2.15 without clashing.
3. **A failed ping proves less than it seems.** The Ubuntu laptop could not ping the host's Wi-Fi address even though the host was on. A firewall rule scoped to one subnet was the cause, and checking the rule's filters, not guessing, found it.

## Takeaways
- Hosts on the same network deliver directly; everything else goes through a gateway.
- Windows blocks incoming ping by default; allowing it for one subnet follows least privilege.
- TTL hints at the operating system (64 Linux, 128 Windows) but is not proof.
- Always record a prediction before testing; the surprises are where the learning is.

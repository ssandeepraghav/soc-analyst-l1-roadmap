# Day 1 — Dec 1, 2026: Home Lab Verification

Goal

Understand what a packet, an IP address and a network are, tell IP, MAC and hostname apart, and prove it by mapping my own lab and testing which machines can reach each other.

Lab setup

Two physical laptops and two VMs. A home router is used only as a switch (no routing, no gateway on the lab wire).

TUF laptop (Windows, hostname SKYLINE) runs two VirtualBox VMs: Win11-Lab and Kali.
Pavilion laptop (Ubuntu) is wired to the same switch.
All lab devices share one network: 192.168.50.0/24.
Internet access comes only through the TUF's Wi-Fi and the VMs' NAT cards. The Pavilion has no path out.
Lab inventory
Device	Type	Adapter	Mode	IP / mask	MAC	Gateway
TUF (SKYLINE)	Physical, Windows	Ethernet	Wired to switch, static	192.168.50.10 /24	BC-FC-E7-D0-A0-BA	none
TUF (SKYLINE)	Physical, Windows	Wi-Fi	DHCP, internet side	10.98.60.203 /24	F8-3D-C6-AC-96-8E	10.98.60.75
Pavilion	Physical, Ubuntu	eno1	Wired to switch, static	192.168.50.20 /24	38:ea:a7:ef:25:47	none
Win11-Lab (DESKTOP-1PARG47)	VM on TUF	Card 1	NAT, DHCP	10.0.2.15 /24	08-00-27-48-C6-2D	10.0.2.2
Win11-Lab	VM on TUF	Card 2	Bridged (confirmed in VirtualBox), static	192.168.50.30 /24	08-00-27-5F-9F-19	none
Kali (kali)	VM on TUF	eth0	NAT, DHCP	10.0.2.15 /24	08:00:27:82:f3:04	10.0.2.2
Kali	VM on TUF	eth1	Bridged (same lab range, to be confirmed in settings), static	192.168.50.31 /24	08:00:27:4f:5a:54	none

Also on the TUF: two VirtualBox host-only adapters (192.168.56.1/24 and 10.9.8.1/24) with no devices attached yet.

Network diagram
TUF laptop SKYLINE (Windows)
Kali VM
Win11-Lab VM
Internet 8.8.8.8
Wi-Fi gateway 10.98.60.75
Switch (router used asswitch) 192.168.50.0/24
Pavilion (Ubuntu)192.168.50.20, no gateway
Wi-Fi 10.98.60.203
Ethernet 192.168.50.10
Card 1 NAT 10.0.2.15, gw10.0.2.2
Card 2 Bridged192.168.50.30
eth0 NAT 10.0.2.15, gw10.0.2.2
eth1 Bridged 192.168.50.31

Hand-drawn version: images/diagram.jpg (add photo here).

Note: both VMs show 10.0.2.15 on their NAT card. That is not a conflict, because each VM sits in its own private NAT network.

Predictions and results
Reachability on the lab wire (192.168.50.0/24)

I predicted all six pairs would reach each other. All 12 directed tests passed, so the predictions were right.

From \ To	TUF .10	Pavilion .20	Win11 .30	Kali .31
TUF	n/a	OK (TTL 64)	OK (TTL 128)	OK (TTL 64)
Pavilion	OK (TTL 128)	n/a	OK (TTL 128)	OK (TTL 64)
Win11-Lab	OK (TTL 128)	OK (TTL 64)	n/a	OK (TTL 64)
Kali	OK (TTL 128)	OK (TTL 64)	OK (TTL 128)	n/a

All replies came back in under about 2 ms.

Internet (ping 8.8.8.8)

I was not sure about these before testing. I used each host's routing table to explain the results afterwards.

Host	Result	Reason
TUF	Works, TTL 117, about 51 to 76 ms	Wi-Fi gateway 10.98.60.75
Win11-Lab	Works, TTL 117, about 74 to 482 ms	NAT card, gateway 10.0.2.2
Kali	Works, TTL 117, about 56 to 100 ms	NAT card, gateway 10.0.2.2
Pavilion	Network is unreachable	No default route in ip route
Findings
The Pavilion has no way out. Its only route is 192.168.50.0/24 dev eno1. With no default line there is no gateway to hand 8.8.8.8 traffic to, so the kernel fails immediately and sends no packet.
TTL shows the OS. Windows replies with TTL 128 and Linux with TTL 64. Replies from 8.8.8.8 arrived with TTL 117, so they crossed about 11 routers. The lab wire showed no hop loss because the router acts only as a switch.
Identical IPs can coexist. Win11-Lab and Kali both use 10.0.2.15 because each VM has its own separate NAT network.
Lease times differ. The TUF's Wi-Fi lease is about 2 hours and the VM NAT lease is 24 hours. The DHCP server decides the length, not the device.
VirtualBox MACs start with 08:00:27. A quick way to spot a VM.
Wrong clock on the Pavilion. Its top bar showed Nov 28 when the date was Dec 1. Clock errors matter when building log timelines later.
What I learned
What happens when I ping

My host sends an ICMP echo request to the target. The target replies with an ICMP echo reply. The output shows round-trip time (how long the request and reply took), TTL, and packet loss. The path works if replies come back.

TTL

A counter inside the packet. Windows starts at 128 and Linux at 64. Each router subtracts 1. At 0 the router drops the packet and sends back an ICMP Time Exceeded message. It exists to stop packets looping forever. Example: a packet leaves Kali with TTL 64 and crosses 3 routers, so it arrives with 61.

Packet loss

The percentage of packets sent that got no reply: (sent − received) ÷ sent × 100. If 4 are sent and 3 come back, loss is 25%. Network-side causes include a bad cable or a weak Wi-Fi signal. A target-side cause is a firewall dropping ICMP.

Network is unreachable vs Request timed out
Unreachable: the sender's routing table has no match, so no packet is sent.
Timed out: a packet was sent and nothing came back, for example because a firewall dropped it.

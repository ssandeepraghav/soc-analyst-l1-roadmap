# Day 1: Home Lab Network Mapping and Reachability Testing

**Goal:** map my own lab, tell IP, MAC and hostname apart, and prove which machines can reach each other.

**Skills practiced:** IP addressing, routing tables and gateways, ICMP and TTL, VirtualBox network modes (NAT and Bridged).

## Lab

Two physical laptops and two VirtualBox VMs. A home router acts only as a switch (no routing, no gateway on the lab wire).

| Device | Network | IP / mask | Gateway |
|---|---|---|---|
| TUF laptop (Windows) | Lab wire | 192.168.50.10 /24 | none |
| TUF laptop (Windows) | Wi-Fi (internet) | 10.98.60.203 /24 | 10.98.60.75 |
| Pavilion laptop (Ubuntu) | Lab wire | 192.168.50.20 /24 | none |
| Win11-Lab (VM) | NAT | 10.0.2.15 /24 | 10.0.2.2 |
| Win11-Lab (VM) | Bridged to lab wire | 192.168.50.30 /24 | none |
| Kali (VM) | NAT | 10.0.2.15 /24 | 10.0.2.2 |
| Kali (VM) | Bridged to lab wire | 192.168.50.31 /24 | none |

MAC addresses are omitted for privacy.

## Diagram

```mermaid
flowchart TB
  NET(("Internet 8.8.8.8"))
  GW["Wi-Fi gateway 10.98.60.75"]
  SW["Switch 192.168.50.0/24"]
  PAV["Pavilion 192.168.50.20, no gateway"]
  subgraph TUF["TUF laptop (Windows)"]
    WIFI["Wi-Fi 10.98.60.203"]
    ETH["Ethernet 192.168.50.10"]
    subgraph WIN["Win11-Lab VM"]
      W1["NAT 10.0.2.15, gw 10.0.2.2"]
      W2["Bridged 192.168.50.30"]
    end
    subgraph KALI["Kali VM"]
      K1["NAT 10.0.2.15, gw 10.0.2.2"]
      K2["Bridged 192.168.50.31"]
    end
  end
  NET --- GW --- WIFI
  ETH --- SW
  W2 --- SW
  K2 --- SW
  PAV --- SW
```

Hand-drawn version: `images/diagram.jpg`

## Results

I predicted all six pairs on the lab wire would reach each other. All 12 directed tests passed (under 2 ms), so the predictions were correct.

| From \ To | TUF .10 | Pavilion .20 | Win11 .30 | Kali .31 |
|---|---|---|---|---|
| **TUF** | n/a | OK | OK | OK |
| **Pavilion** | OK | n/a | OK | OK |
| **Win11-Lab** | OK | OK | n/a | OK |
| **Kali** | OK | OK | OK | n/a |

**Internet (ping 8.8.8.8):**

| Host | Result | Why |
|---|---|---|
| TUF | Works, TTL 117 | Wi-Fi gateway |
| Win11-Lab | Works, TTL 117 | NAT gateway |
| Kali | Works, TTL 117 | NAT gateway |
| Pavilion | `Network is unreachable` | No default route |

## Key findings

1. **No default route means no internet.** The Pavilion's only route is the lab subnet, so the kernel fails immediately and sends no packet.
2. **TTL reveals the OS and the distance.** Windows replies with 128 and Linux with 64. A reply of 117 from 8.8.8.8 means about 11 routers.
3. **Identical IPs can coexist.** Both VMs use `10.0.2.15` because each has its own private NAT network.
4. **`Network is unreachable` is not `Request timed out`.** The first means no packet was sent. The second means a packet left and nothing came back, for example when a firewall drops ICMP.

## Concepts

- **IP:** logical 32-bit address, shows the network, changes when you move.
- **MAC:** physical 48-bit address, used on the local network only.
- **Hostname:** human-readable name, resolved to an IP by DNS.
- **TTL:** hop counter inside the packet. Each router subtracts 1, and at 0 the packet is dropped with an ICMP Time Exceeded message.
- **Packet loss:** (sent − received) ÷ sent × 100.

## Commands

| Command | OS | Shows |
|---|---|---|
| `ipconfig /all`, `getmac` | Windows | IP, mask, gateway, DHCP, MAC |
| `ip a`, `ip link`, `ip route` | Linux | IPs, interface state, routing table |
| `hostname` | Both | Machine name |
| `ping` / `ping -c 4` | Windows / Linux | Reachability, round-trip time, TTL, loss |

## Screenshots

- `screenshots/01-tuf-ipconfig.png`
- `screenshots/02-win11-ipconfig.png`
- `screenshots/03-win11-virtualbox-adapter2-bridged.png`
- `screenshots/04-kali-ip-a-route.png`
- `screenshots/05-pavilion-ip-route.png`
- `screenshots/06-pings-lab-wire.png`
- `screenshots/07-pings-8.8.8.8.png`
- `screenshots/08-pavilion-network-unreachable.png`

## Next

Day 2: binary and IP addresses.

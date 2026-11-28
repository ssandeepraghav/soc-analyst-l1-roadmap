# Day 1 — Nov 28, 2026: Home Lab Verification

## What I did
- Verified full lab topology: TUF (host), HP (physical Linux server), Win11-Lab (VM), 
  Kali-Lab (VM), all on the 192.168.50.0/24 segment
- Confirmed Sysmon64 is running and Windows Logon auditing (Success/Failure) is active 
  on Win11-Lab
- Ran a full 4x4 ping matrix across all 4 machines — 0% packet loss on all 12 paths
- Triggered and confirmed Windows Security Event IDs **4625** (failed logon) and 
  **4624** (successful logon) via a manual lock-screen test, filtering the Security 
  log directly for these IDs instead of scanning the full log

## Key things I learned

**NAT isolation is per-VM, not shared.** Each VM's NAT adapter (10.0.2.15) lives in 
its own private bubble created by VirtualBox — two VMs can show the identical NAT 
address and still never be able to reach each other through it. Pinging that address 
from either machine just pings yourself (same mechanism as the loopback address, 
127.0.0.1). To actually reach another machine, you have to use its address on the 
adapter that's genuinely shared — in this lab, the bridged 192.168.50.x network.

**A gateway only exists where there's somewhere to go.** The lab-facing adapter has 
no default gateway on purpose — it has no path to anything beyond the lab segment, 
which physically contains anything risky run inside the lab. The NAT adapter *does* 
have a gateway (10.0.2.2), because VirtualBox acts as a pretend router there, 
forwarding the VM's traffic out to the real internet and routing replies back. Same 
logic applies on the host: the TUF's real Wi-Fi adapter has a gateway (the phone 
hotspot) because the phone is the forwarding door to the internet, while the TUF's 
lab adapter has none, for the same containment reason.

**TTL proved the switch is really just a switch.** Every ping across all 12 paths 
came back with the exact same TTL the sender started with (128 from Windows, 64 
from Linux) — zero decrement. Since a router's job is to subtract 1 from TTL on 
every hop (to prevent infinite routing loops), and nothing in my results ever 
decremented, that's direct evidence the TL-WR840N is operating purely as a switch, 
not a router — not just a label, something I verified from raw data.

**Sysmon and the Windows Event Log are two separate systems.** The built-in Windows 
Security Event Log (source of 4624/4625) exists independently of Sysmon and would 
keep logging logons even if Sysmon were removed. Sysmon adds a different layer — 
detailed process creation, network connection, and DNS query events (IDs 1, 3, 22) 
that the default Event Log never captured well, which is the actual gap Sysmon was 
built to fill.

## Evidence
- `screenshots/ping-matrix-tuf.png` — TUF → HP/Win11-Lab/Kali, 0% loss
- `screenshots/ping-matrix-hp.png` — HP → TUF/Win11-Lab/Kali, 0% loss
- `screenshots/ping-matrix-kali.png` — Kali → TUF/HP/Win11-Lab, 0% loss
- `screenshots/ping-matrix-win11lab.png` — Win11-Lab → TUF/HP/Kali, 0% loss
- `sysmon-status.png` — Sysmon64 Running, Logon auditing Success and Failure
- `screenshots/event-4625-failed-logon.png` — Security log entry, failed logon, raghav
- `screenshots/event-4624-successful-logon.png` — *(to be added — confirmed via 
  direct observation in PowerShell today, screenshot pending)*

# SOC and VAPT 90-Day Roadmap

A public log of my 90-day, hands-on path from cybersecurity fundamentals to SOC Analyst L1 and junior VAPT readiness. Everything is built and tested in my own home lab, and every day ends with a short write-up and evidence.

## Tracks covered

- SOC Analyst L1 (detection, triage, incident response)
- VAPT analyst, fresher level (scanning, web and network testing, reporting)
- Junior pentester foundations (methodology, exploitation, privilege escalation)

Weeks 1 to 3 are the shared foundation for all three tracks.

## How each day runs

| Block | What it is |
|---|---|
| Learn | Concepts in simple words first, then technical words |
| Lab | Hands-on work in my own lab |
| Assignments | Questions I answer first, then get marked |
| Wrap-up | Recap, write-up in this repo, notes and cheat sheet |

Weeks run Sunday to Saturday, and every Saturday is a mini project that uses the whole week. I follow the plan by day number, so the dates inside a write-up can differ from the calendar in the plan.

## Progress

| Day | Topic | Write-up |
|---|---|---|
| 1 | How computers and networks talk | [day-01](day-01-how-computers-and-networks-talk.md) |
| 2 | Binary and IP addresses | [day-02](day-02-binary-and-ip-addresses.md) |

## Plan at a glance

| Week | Theme | Saturday mini project |
|---|---|---|
| 1 | Numbers and IP addressing | Document and subnet-map the lab |
| 2 | Networking protocols made simple | Packet detective: one web visit explained |
| 3 | Windows, Linux, command line and bash | Host baseline: what normal looks like |
| 4 | Logs | Timeline of a test intrusion from raw logs |
| 5 | Security basics, recon and first attacks | Recon-to-attack footprint report |
| 6 | Web application security | Web app assessment report |
| 7 | Pentest methodology and exploitation | Mini pentest of a vulnerable box |
| 8 | Frameworks, threat intel, IR, Python, AD | Incident report 1 (blue-team view of week 7) |
| 9 | Splunk: data, searching, detections | Detection pack and dashboard |
| 10 | Microsoft Sentinel, KQL and SOAR | Alert-to-email playbook with timing proof |
| 11 | Email, phishing and malware basics | Phishing investigation and incident report 2 |
| 12 | Real SOC operations, API and cloud, VAPT reporting | Full shift simulation |
| 13 | Re-test, interviews, capstone | Purple-team capstone |

Day 90 is a final review against my starting baseline.

## Lab environment

A Windows 11 laptop running two VirtualBox VMs (Windows 11 and Kali Linux), an Ubuntu laptop, and a router used as a switch on a private lab network. Internet comes from a phone hotspot.

## Ethics

I test only my own lab and legal practice targets (DVWA, Juice Shop, Metasploitable, TryHackMe, HackTheBox, PortSwigger Academy). I never touch anything I do not own or have written permission to test.

## Privacy and conventions

- MAC addresses are masked to the vendor prefix, DHCPv6 identifiers and public IPv6 addresses are removed, and personal names and hostnames are replaced by roles.
- Files are named `day-NN-topic.md`.
- Each write-up ends with a short reflection and takeaways, including mistakes I made and how I caught them.

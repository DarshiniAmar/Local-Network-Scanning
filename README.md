# Home Network Port Scanning

A small security project where I scanned my own home network with Nmap to find the connected devices, the open ports, and the risks they bring.

> **Privacy note:** IP and MAC addresses are hidden in all files and screenshots. Devices are named by type.

## Tools

- Kali Linux (virtual machine)
- Nmap 7.99

## What I did

| Step | Command | Purpose |
|---|---|---|
| 1 | `ip addr`, `ip route` | Check my network details |
| 2 | `nmap -sn <network>/24` | Find devices that are online |
| 3 | `nmap -sS -T3 <network>/24` | Find open TCP ports (top 1000) |

## Results at a glance

- **Devices found:** 5 (router, 2 Android phones, Windows PC, Kali machine)
- **Open ports:** 4

| Device | Port | Service |
|---|---|---|
| Router | 53 | DNS |
| Router | 80 | HTTP |
| Router | 443 | HTTPS |
| Windows PC | 7070 | Unknown (Nmap guesses "realserver") |

The phones and the Kali machine have no open ports.

## Files in this folder

| File | What it contains |
|---|---|
| `scan_report_overall.md` | The full scan report in simple words |
| `open_ports_explained.md` | The open ports and their purpose |
| `security_risks_and_recommendations.md` | The risk of each open port and how to fix it |

## Main findings

1. The router's login page is available over unencrypted HTTP (port 80), so the admin password could be captured on the Wi-Fi.
2. An unidentified program is listening on port 7070 on the Windows PC and needs to be checked.

## Limits

- Only the 1000 most common TCP ports were scanned.
- UDP ports were not checked.
- Service names are Nmap's guesses and were not confirmed with a version scan (`-sV`).
- The scan shows one moment in time, from inside the network.

## Disclaimer

This scan was done on my own network. Scanning networks without permission may be illegal.

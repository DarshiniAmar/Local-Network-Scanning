# Open Ports in My Network

Source: Nmap SYN scan (`nmap -sS -T3`) of my home network.

| Device | Port | Service | Purpose |
|---|---|---|---|
| Router | 53/tcp | domain (DNS) | Turns website names into IP addresses for devices on the network |
| Router | 80/tcp | http | Router admin login page, not encrypted |
| Router | 443/tcp | https | Router admin login page, encrypted with TLS |
| Windows PC | 7070/tcp | realserver | Nmap's label for this port number. The actual program is not confirmed, and it could be AnyDesk or another application |

The two Android phones and the Kali machine have no open ports.

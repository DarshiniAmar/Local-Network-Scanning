# Home Network Scan Report

**Tool:** Nmap on Kali Linux
**Date:** 12 December 2026
**Network:** My own home network
**Note:** IP and MAC addresses are hidden.

## 1. What I did

1. Checked my own network details with `ip addr` and `ip route`.
2. Found the devices that are online with `nmap -sn`.
3. Checked the open ports on each device with `nmap -sS -T3`.

## 2. Devices found

5 devices were online.

| Device | Notes |
|---|---|
| Router | Made by Zyxel |
| Android phone 1 (OPPO A3x) | Random MAC address, so the vendor is unknown |
| Android phone 2 (OPPO F29 Pro) | Random MAC address, so the vendor is unknown |
| Windows PC | Responded fastest |
| Kali machine | The computer I scanned from |

## 3. Open ports found

| Device | Port | Service | Purpose |
|---|---|---|---|
| Router | 53 | DNS | Turns website names into IP addresses |
| Router | 80 | HTTP | Router login page, not encrypted |
| Router | 443 | HTTPS | Router login page, encrypted |
| Windows PC | 7070 | Unknown | Program not identified yet (Nmap guesses "realserver") |

The phones and the Kali machine have no open ports.

## 4. Security risks

| Port | Risk | Level |
|---|---|---|
| 53 | Could be misused if open to the internet | Low |
| 80 | Admin password can be captured because the page is not encrypted | Medium |
| 443 | Weak password or old firmware | Low |
| 7070 | Unknown program, so the risk can't be judged | Medium |

## 5. Recommendations

**Router**
- Set a strong admin password.
- Use `https://` and turn off HTTP if possible.
- Turn off remote management.
- Update the firmware.

**Windows PC**
- Find the program using port 7070 with `netstat -ano | findstr 7070`.
- If you don't need it, uninstall it. If you do, update it and use a strong password.
- Keep Windows Firewall on.

## 6. Limits of this scan

- Only the 1000 most common TCP ports were checked.
- UDP ports were not checked.
- Service names are Nmap's guesses and were not confirmed.
- It shows one moment in time only.

## 7. Conclusion

The network is mostly safe. Two things need action:

1. Secure the router login.
2. Find out what is using port 7070 on the Windows PC.

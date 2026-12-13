# Security Risks and Recommendations for My Open Ports

**Tool:** Nmap 7.99 on Kali Linux
**Date:** 12 December 2026
**Network:** My own home network
**Privacy note:** IP and MAC addresses are hidden. Devices are named by role.

---

## 1. Summary

| Device | Port | Service | Risk level |
|---|---|---|---|
| Router | 53/tcp | DNS | Low |
| Router | 80/tcp | HTTP | Medium |
| Router | 443/tcp | HTTPS | Low |
| Windows PC | 7070/tcp | Unknown | Medium |
| Phones, Kali machine | None | n/a | None |

**Risk levels**
- **Low:** Normal service, small chance of a problem.
- **Medium:** Could be abused if not handled, so it needs attention.
- **None:** No open ports found.

---

## 2. Security risks

### 2.1 Router, port 53 (DNS): Low

**What it is:** The router answers name lookups for devices on the network.

**Risks**
- **DNS amplification:** If the router answers queries from the internet, attackers can use it to attack others. They send a small request with a fake source address, and the router sends a much larger reply to the victim.
- **DNS hijacking:** If an attacker gets into the router's admin page, they can change the DNS settings and send me to fake websites.

**Why it is low here:** The scan ran from inside the network, so it only proves DNS is reachable locally. It does not show whether it is exposed to the internet.

---

### 2.2 Router, port 80 (HTTP): Medium

**What it is:** The router's admin login page without encryption.

**Risks**
- **Passwords in plain text:** HTTP is not encrypted. Anyone on my Wi-Fi can capture the admin username and password with a packet sniffer such as Wireshark.
- **Man-in-the-middle (MITM):** An attacker on the same network, for example using ARP spoofing, can read or change the traffic between me and the router.
- **Default password:** If the admin password was never changed, an attacker can log in without any hacking.
- **What a takeover allows:** Changing DNS, opening ports to the internet, turning on remote access, or changing the firmware.

---

### 2.3 Router, port 443 (HTTPS): Low

**What it is:** The same admin page, encrypted with TLS.

**Risks**
- **Weak or default password:** Encryption does not help if the password is easy to guess.
- **Outdated firmware:** Old router software often has known vulnerabilities (CVEs) that attackers scan for.
- **Self-signed certificate:** Browsers show a warning, and people tend to click through it. This is common on home routers and is not a flaw by itself.

---

### 2.4 Windows PC, port 7070: Medium

**What it is:** An unidentified service. Nmap labels it `realserver` only because that name is registered to this port number. No version scan was done to confirm it.

**Common real uses:** AnyDesk, a web or development server, or an application's internal service.

**Risks**
- **Unknown attack surface:** I can't judge the real risk until I know what is running.
- **Remote access tools:** If it is AnyDesk or similar, a weak password or unattended access could give an attacker full control of the PC.
- **Vulnerable software:** An outdated service may have bugs that allow remote code execution.
- **Unwanted software:** If I don't recognise it, it could be malware or a bundled program.

**Mitigating factor:** The firewall silently drops the other 999 ports, so only this one port is exposed.

---

### 2.5 Phones and Kali machine: None

- The phones replied with resets on all ports, meaning no service is listening.
- The Kali machine's ports are all filtered.
- This scan found no network exposure on these devices.

---

## 3. Recommendations

### 3.1 Router

| # | Action | Why |
|---|---|---|
| 1 | Change the admin password to a long, unique one | Stops default-password takeover |
| 2 | Use `https://` for the admin page | Encrypts the login |
| 3 | Disable HTTP (port 80) if the router allows it | Removes the unencrypted login |
| 4 | Turn off remote management (WAN access) | Keeps the admin page off the internet |
| 5 | Turn off UPnP if not needed | Stops devices opening ports automatically |
| 6 | Update the router firmware | Fixes known vulnerabilities |
| 7 | Check from outside the network that DNS is not exposed | Prevents DNS amplification abuse |

### 3.2 Windows PC (port 7070)

**Step 1: Find the program that uses the port**

On the PC, open Command Prompt as administrator:

```
netstat -ano | findstr 7070
tasklist /FI "PID eq <PID>"
```

Replace `<PID>` with the number in the last column of the first command.

**Step 2: Confirm the service from Kali**

```bash
sudo nmap -sV -p 7070 <pc-ip>
```

`-sV` asks the service to identify itself and shows its version.

**Step 3: Decide what to do**

| If the program is... | Then... |
|---|---|
| Not needed or not recognised | Uninstall it or disable it |
| Needed (for example AnyDesk) | Update it, set a strong password, and turn off unattended access if not required |
| Unknown and suspicious | Run a full antivirus scan |

**Step 4: Restrict the firewall rule.** If the service must stay on, allow only trusted addresses to reach it.

**Step 5: Keep Windows Firewall turned on.** It is already blocking the other ports.

### 3.3 All devices

1. Keep systems and apps updated.
2. Use strong, different passwords.
3. Remove software and services that are not needed.
4. Repeat the scan after making changes to confirm they worked.

---

## 4. Limitations

- Only the **top 1000 TCP ports** were scanned. Other ports and all UDP services were not checked.
- **No version or OS detection** was run, so service names are not confirmed.
- The scan ran from **inside the network**, so it does not show what the internet can see.
- It is a **snapshot** from one moment. Offline devices were not seen.
- **Filtered** means a firewall dropped the packets, so the real state of those ports is unknown.

---

## 5. Conclusion

The network has a small attack surface: four open ports across five devices. Two actions matter most:

1. **Harden the router's admin access** with a strong password, HTTPS only, and no remote management.
2. **Identify the service on port 7070** on the Windows PC, then remove, update or restrict it.

A follow-up scan with `-sV` will confirm the service names and show whether the fixes worked.

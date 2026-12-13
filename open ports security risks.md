# Open Ports: Security Risks

**Scan type:** Nmap SYN scan (top 1000 TCP ports)
**Network:** My own home network
**Privacy note:** IP and MAC addresses are not shown. Devices are named by type.

---

## 1. Summary

| Device | Open port | Service | Risk level |
|---|---|---|---|
| Router | 53 | DNS | Low |
| Router | 80 | HTTP (login page, not protected) | Medium |
| Router | 443 | HTTPS (login page, protected) | Low |
| Windows PC | 7070 | Unknown (needs checking) | Medium |
| Phone 1 | None | n/a | None |
| Phone 2 | None | n/a | None |
| Kali machine | None | n/a | None |

**Risk levels:**
- **Low:** Normal and expected. Small chance of a problem.
- **Medium:** Could cause a problem if not handled. Needs attention.
- **None:** No open ports found.

---

## 2. Risk details

### Router, port 53 (DNS): Low

**Risks**
- Attackers can sometimes misuse a DNS service to send fake or heavy traffic at other targets. This is called DNS amplification.
- This only works if the service is open to the internet.

**Why the risk is low here**
- Only devices on my home network can reach it.

**What to do**
- Make sure the router does not accept DNS requests from the internet.

---

### Router, port 80 (HTTP): Medium

**Risks**
- The router's login page is not encrypted.
- Someone on my Wi-Fi could watch the traffic and see my admin username and password when I log in.
- If the router still has its default password, an attacker could log in and change my settings.

**What to do**
- Use the `https://` address to open the router page.
- Turn off HTTP (port 80) if the router allows it.
- Change the admin password to a strong one.

---

### Router, port 443 (HTTPS): Low

**Risks**
- The login page is encrypted, so this is much safer than port 80.
- The remaining risks are a weak or default password, and old router software with known bugs.

**What to do**
- Use a strong, unique admin password.
- Keep the router software updated.
- Make sure remote management from the internet is switched off.

---

### Windows PC, port 7070: Medium

**Risks**
- A program on the PC is waiting for connections, and I don't know which one.
- If it is remote-access software (like AnyDesk), an attacker with the right details could control the PC.
- If it is old or unknown software, it may have security bugs that attackers can use.
- If I don't recognise it, it could be unwanted software.

**Good news**
- It is the only open port on the PC. The Windows Firewall blocks all the others.

**What to do**
1. Find out which program uses the port:
   - Run `netstat -ano | findstr 7070`
   - Look up the process ID in Task Manager.
2. If I don't need the program, uninstall it.
3. If I do need it, update it and protect it with a strong password.
4. Keep Windows Firewall turned on.

---

### Phones and Kali machine: None

- No open ports were found, so this scan found no risk.
- Phones and the scanning machine are not running services that listen for connections.

---

## 3. Overall result

The network is **mostly safe**. Two things need action:

1. **Secure the router login** (strong password, use HTTPS, turn off HTTP if possible).
2. **Find out what is using port 7070** on the Windows PC.

---

## 4. Limits of this analysis

- Only the 1000 most common TCP ports were checked.
- UDP ports were not checked.
- Service names are Nmap's guesses and were not confirmed with version detection.
- This is a snapshot from one moment in time.
- "Filtered" ports are blocked by a firewall, so I can't see what is behind them.

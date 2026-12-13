# Open Ports in My Network: Simple Explanation

**Tool:** Nmap 7.99 on Kali Linux
**Date:** 12 December 2026
**Network:** My own home network
**Privacy note:** IP and MAC addresses are hidden. Devices are named by role.

---

## 1. Basic ideas

| Term | Simple meaning |
|---|---|
| **Port** | A numbered entry point into a device (0 to 65,535). Each port is used for a different job. |
| **Service** | The program that listens on a port and answers requests. |
| **Open** | A service is listening and accepts connections. |
| **Closed** | The device is reachable, but no service is listening. It replies with a reset (RST). |
| **Filtered** | A firewall drops the packets, so there is no reply and the state is unknown. |
| **TCP** | A connection-based protocol that sets up a connection before sending data (used by web pages, email and more). |

**Analogy:** A device is a house, a port is a door, and a service is the person behind the door. An open port means someone is behind the door ready to answer.

---

## 2. What I scanned

| Step | Command | What it does |
|---|---|---|
| 1 | `nmap -sn <network>/24` | Finds which devices are online (no port check) |
| 2 | `nmap -sS -T3 <network>/24` | Checks the 1000 most common TCP ports on each device |

`-sS` is a **SYN scan**. Nmap sends the first step of a TCP connection and watches the reply:

| Reply | Meaning |
|---|---|
| SYN/ACK | Port is **open** |
| RST (reset) | Port is **closed** |
| Nothing | Port is **filtered** |

---

## 3. Devices found

5 devices were online.

| Device | Open ports |
|---|---|
| Router | 53, 80, 443 |
| Android phone 1 | None |
| Android phone 2 | None |
| Windows PC | 7070 |
| Kali machine (scanner) | None |

---

## 4. The open ports explained

### Port 53: DNS (on the router)

- **Full name:** Domain Name System.
- **What it does:** Turns website names like `example.com` into IP addresses. It works like a phone book for the internet.
- **Why the router has it:** The router answers name lookups for all devices on the network and passes them on to the internet provider's DNS.
- **Protocol note:** Most lookups use UDP on port 53. TCP on port 53 is used for large answers.
- **Normal?** Yes.

### Port 80: HTTP (on the router)

- **Full name:** Hypertext Transfer Protocol.
- **What it does:** Delivers web pages. Here it serves the **router's admin login page**.
- **Key point:** The data is **not encrypted**, so it travels as readable text.
- **Normal?** Yes for a home router, but it is the less safe way to log in.

### Port 443: HTTPS (on the router)

- **Full name:** HTTP Secure.
- **What it does:** The same admin page as port 80, but protected by **TLS encryption**. The data is scrambled in transit.
- **How to spot it:** The padlock in the browser, and an address starting with `https://`.
- **Normal?** Yes. This is the one to use.

### Port 7070: "realserver" (on the Windows PC)

- **What Nmap says:** `realserver`.
- **What that really means:** Nmap picks the name from a table of registered port numbers. Port 7070 was registered to RealNetworks' streaming server. Nmap did **not** check what is actually running.
- **What it could really be:**
  - AnyDesk (remote desktop software)
  - A web or development server
  - Another application's internal service
- **Normal?** Unknown. I need to check which program owns it.

---

## 5. Why the other devices show no open ports

| Device | What Nmap saw | What it means |
|---|---|---|
| Phones | All ports closed (RST) | Online, but no service is listening. This is normal for phones. |
| Windows PC | 999 ports filtered | The Windows Firewall silently drops them. Only 7070 gets through. |
| Kali machine | All ports filtered | A firewall or filter blocks the scan. |

The phones also showed "Unknown" as the MAC vendor. Android uses a **random MAC address** per Wi-Fi network to protect privacy.

---

## 6. Summary table

| Device | Port | Service | Protected? | Normal? |
|---|---|---|---|---|
| Router | 53 | DNS | n/a | Yes |
| Router | 80 | HTTP | No (plain text) | Yes, but less safe |
| Router | 443 | HTTPS | Yes (TLS) | Yes |
| Windows PC | 7070 | Unknown | Unknown | Needs checking |

---

## 7. Key points

1. A port is a numbered entry point, and open means a service is listening on it.
2. Open ports are normal. What matters is knowing what is behind each one.
3. The router has 3 normal open ports: DNS, HTTP and HTTPS.
4. The Windows PC has 1 open port (7070) that is not yet identified.
5. Nmap's service names are guesses until a version scan (`-sV`) confirms them.

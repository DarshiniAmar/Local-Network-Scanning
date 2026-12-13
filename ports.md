# Ports Explained in Simple Words

---

## 1. What is a port?

Think of a device as a **house**. A **port** is a **door** into that house.

- Each door has a number (from 0 to 65,535).
- Each door is used for one kind of job, like web pages or website names.
- **Open port:** the door is unlocked, and a program is waiting behind it.
- **Closed port:** the door is shut, and nothing is waiting behind it.
- **Filtered port:** a guard (firewall) blocks the door, so you can't tell what is behind it.

Having open ports is normal. The point is to know **what** is behind each one and whether it needs to be open.

---

## 2. What is a service?

A **service** is the program waiting behind an open port. For example, a web server waits behind port 80 for people who want to see a web page.

---

## 3. What is Nmap?

**Nmap** is a tool that knocks on the doors of a device to find out which ones are open. I used it to scan my own home network.

---

## 4. The ports found in my scan

### Port 53: DNS (on the router)

- **Full name:** Domain Name System
- **What it does:** Works like a phone book for the internet. When you type `google.com`, DNS finds the number address of the website so your device can connect.
- **Why the router has it:** The router answers these questions for all the devices at home.
- **Is it normal?** Yes.

### Port 80: HTTP (on the router)

- **Full name:** Hypertext Transfer Protocol
- **What it does:** Shows web pages. Here it shows the **router's login page**.
- **Catch:** It is **not encrypted**, so the information sent can be read by someone watching the network.
- **Is it normal?** Yes, but port 443 is safer.

### Port 443: HTTPS (on the router)

- **Full name:** HTTP Secure
- **What it does:** The same as port 80, but the data is **encrypted** (scrambled), so nobody can read it on the way.
- **Where you see it:** The padlock icon in your browser.
- **Is it normal?** Yes. This is the one you should use.

### Port 7070: "realserver" (on the Windows PC)

- **What Nmap says:** `realserver`
- **What that means:** Nmap picked that name from a list, because the port number was once used by a media streaming program called RealServer.
- **What it could really be:**
  - **AnyDesk** (remote desktop software)
  - A web or development server
  - Another app's internal service
- **Is it normal?** It depends. I need to check which program is using it.

---

## 5. Quick comparison

| Port | Name | Simple meaning | Protected? |
|---|---|---|---|
| 53 | DNS | Phone book for website names | n/a |
| 80 | HTTP | Web page, not encrypted | No |
| 443 | HTTPS | Web page, encrypted | Yes |
| 7070 | realserver (guess) | Unknown program, needs checking | Unknown |

---

## 6. What the scan results mean

| Result in the scan | Simple meaning |
|---|---|
| `open` | Door is unlocked and a program is listening. |
| `closed (reset)` | Door is shut. The device replied "nothing here". |
| `filtered (no-response)` | A guard (firewall) is blocking, so there is no answer. |
| `All ports in ignored states` | Nothing found open on that device. |

---

## 7. Other common ports (for reference)

| Port | Name | What it is for |
|---|---|---|
| 21 | FTP | Transferring files |
| 22 | SSH | Secure remote login to a computer |
| 23 | Telnet | Old, unsecured remote login |
| 25 | SMTP | Sending email |
| 53 | DNS | Looking up website names |
| 80 | HTTP | Web pages (not encrypted) |
| 110 | POP3 | Receiving email |
| 443 | HTTPS | Web pages (encrypted) |
| 3389 | RDP | Windows remote desktop |

---

## 8. Key points to remember

1. A port is a door, and open means a program is listening behind it.
2. Open ports are normal. What matters is knowing what is behind each one.
3. Port 80 is not encrypted, and port 443 is encrypted.
4. Nmap's service names are guesses until you check them.
5. Close or turn off anything you don't need.

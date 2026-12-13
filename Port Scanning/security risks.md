# Security Risks and Recommendations

| Device | Port | Service | Risk | Recommendation |
|---|---|---|---|---|
| Router | 53 | DNS | Low. If open to the internet, attackers can misuse it to send fake traffic at others. | Make sure DNS is not reachable from the internet. |
| Router | 80 | HTTP | Medium. The login page is not encrypted, so someone on the Wi-Fi can capture the admin password. | Use `https://` and turn off HTTP if possible. |
| Router | 443 | HTTPS | Low. The login is encrypted, but a weak password or old firmware is still a risk. | Set a strong admin password and update the firmware. |
| Windows PC | 7070 | Unknown | Medium. The program using it is not identified, so the risk can't be judged. | Find the program, then remove it, or update and secure it. |

## How to check port 7070 on the PC

1. Run `netstat -ano | findstr 7070` and note the process ID (PID).
2. Look up that PID in Task Manager to see the program name.
3. If you don't need the program, uninstall it. If you do, update it and use a strong password.

## General advice

- Turn off remote management on the router.
- Keep Windows Firewall on.
- Keep the router and PC updated.

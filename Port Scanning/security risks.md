# Security Risks and Recommendations

| Device | Port | Service | Risk | Recommendation |
|---|---|---|---|---|
| Router | 53 | DNS | Low. If open to the internet, attackers can misuse it to send fake traffic at others. | Make sure DNS is not reachable from the internet. |
| Router | 80 | HTTP | Medium. The login page is not encrypted, so someone on the Wi-Fi can capture the admin password. | Use `https://` and turn off HTTP if possible. |
| Router | 443 | HTTPS | Low. The login is encrypted, but a weak password or old firmware is still a risk. | Set a strong admin password and update the firmware. |
| Windows PC | 7070 | Unknown | Medium. The program using it is not identified, so the risk can't be judged. | Find the program, then remove it, or update and secure it. |

## General advice

- Turn off remote management on the router.
- Keep Windows Firewall on.
- Keep the router and PC updated.

# Analyzing Insecure Web Traffic with Wireshark

**CS3093 Cryptography and Network Security**, Effat University, Fall 2026
Instructor: Dr. Salman Jan

This project shows how much a web application gives away when it runs over plain HTTP. In an isolated VirtualBox lab we logged in to DVWA (Damn Vulnerable Web Application) on Metasploitable 2, captured the traffic from a Kali Linux machine with Wireshark, and read the username, password and session cookie straight out of the packets. No encryption was broken and no password was guessed: the traffic was simply recorded and read.

![Scenario A: login credentials visible in the captured POST request](screenshots/wireshark/wireshark-scenarioA-credentials.png)

## Team

| Name | Email |
|------|-------|
| Nafeesa Mahek | nmmahek@effat.edu.sa |
| Iqra Khalid | imkhalid@effat.edu.sa |

## Lab setup

| Role | Virtual machine | IP address |
|------|-----------------|------------|
| Attacker | Kali Linux 2026.3 (VirtualBox image) | 192.168.56.102 |
| Target | Metasploitable 2 (Apache 2.2.8, PHP 5.2.4, DVWA) | 192.168.56.101 |
| Host | VirtualBox Host-Only Adapter | 192.168.56.1 |

- **Network:** VirtualBox host-only network, `192.168.56.0/24`, with no route to the internet. This keeps the vulnerable target isolated, while letting the attacker see the full conversation on the shared segment.
- **Tools:** VirtualBox, Wireshark and tshark, curl, gobuster.
- **Target application:** DVWA at `http://192.168.56.101/dvwa/`, default lab login `admin / password`, security level set to low.

### Steps to reproduce

1. Import Kali Linux and Metasploitable 2 into VirtualBox and attach both to the same host-only adapter.
2. Check connectivity: `ip a` on Kali, `ifconfig` on Metasploitable, then `ping -c 4 192.168.56.101`.
3. Start a Wireshark capture on Kali's host-only interface **before** browsing, so ARP, DNS and the TCP handshake are recorded.
4. In Firefox on Kali, log in to DVWA, set the security level to low, and browse a few pages and forms.
5. Stop the capture and save it as `traffic_capture.pcapng`.
6. Analyse it with the display filters below and with *Follow > HTTP Stream*.

## Capture and analysis

The capture in [`capture/traffic_capture.pcapng`](capture/) holds 153 packets: ARP, DNS, TCP and HTTP (8 GET and 4 POST requests).

| Display filter | What it shows |
|----------------|---------------|
| `http` | All web requests and responses, all in plain text |
| `http.request.method == "POST"` | Form submissions, including the login |
| `ip.addr == 192.168.56.101` | Every packet to or from the target |
| `http.cookie contains "PHPSESSID"` | Requests that carry the session cookie |

We also traced the TCP three-way handshake (SYN, SYN-ACK, ACK) before the first HTTP request, and rebuilt full conversations with *Follow HTTP Stream*.

## Findings

**Scenario A: credentials in clear text.** The login POST request shows `username=admin&password=password` in readable form.

**Scenario B: session cookie in clear text.** The `PHPSESSID` cookie travels in every request. Anyone who copies it can act as the logged-in user without knowing the password.

**Bonus work**
- Session hijacking: replaying only the captured cookie gave access to the DVWA admin dashboard.
- Directory enumeration with gobuster found exposed paths such as `/phpMyAdmin` and `/phpinfo.php`.
- Captured requests were replayed from the command line with curl.
- Multiple TCP streams were compared in *Statistics > Conversations*.

| Weakness | Why it matters |
|----------|----------------|
| No encryption (plain HTTP) | Everything on the wire is readable |
| Credentials in clear text | Username and password recovered from one packet |
| Session cookie in clear text | Cookie reused to hijack the session |
| No Secure / HttpOnly cookie flags | Cookie can leak over HTTP and be read by scripts |
| Weak default credentials | `admin / password` is trivial to guess |
| Exposed admin and info pages | phpMyAdmin and phpinfo.php widen the attack surface |
| Outdated server software | Apache 2.2.8 and PHP 5.2.4 have many known flaws |

## Recommendations

1. Serve the whole site over HTTPS (TLS). This alone defeats both scenarios.
2. Mark session cookies `Secure` and `HttpOnly`.
3. Issue a new session ID at login and use short session timeouts.
4. Replace default accounts, require strong passwords and add multi-factor login.
5. Remove or restrict admin and diagnostic pages.
6. Keep the web server and PHP patched.

## Repository layout

```
.
├── report/          Final written report (.docx)
├── presentation/    8-minute slide deck and presenter script
├── capture/         Wireshark capture file (.pcapng)
├── screenshots/
│   ├── lab-setup/   VirtualBox, IP addresses and connectivity checks
│   ├── wireshark/   Filters, TCP handshake, HTTP stream, Scenarios A and B
│   └── bonus/       Session hijack, gobuster and curl replay
└── docs/            Project brief, study guide and demo cheat sheet
```

Each folder has its own README listing its files.

## Ethics

All testing was done on machines we own, inside an isolated host-only network, against an application built for security practice. The credentials and session IDs in the capture are DVWA lab defaults and expired lab sessions, not real accounts. Do not use these techniques on systems you are not authorised to test.

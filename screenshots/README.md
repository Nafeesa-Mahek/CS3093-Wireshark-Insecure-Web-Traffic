# Screenshots

### lab-setup/
| File | Shows |
|------|-------|
| `virtualbox-manager.png` | Both virtual machines in VirtualBox Manager |
| `kali-ip-a.png` | Kali (attacker) address, 192.168.56.102 |
| `metasploitable-ifconfig.png` | Metasploitable 2 (target) address, 192.168.56.101 |
| `kali-ping.png` | Ping from Kali to the target, 4/4 replies |
| `vbox-list-vms.txt` | Output of `VBoxManage list vms` / `list runningvms` |

### wireshark/
| File | Shows |
|------|-------|
| `wireshark-tcp-handshake.png` | TCP three-way handshake (SYN, SYN-ACK, ACK) |
| `wireshark-filter-http.png` | `http` filter |
| `wireshark-filter-post.png` | `http.request.method == "POST"` filter |
| `wireshark-filter-ipaddr.png` | `ip.addr == 192.168.56.101` filter |
| `wireshark-follow-http-stream.png` | Follow HTTP Stream of the login |
| `wireshark-scenarioA-credentials.png` | Scenario A: username and password in clear text |
| `wireshark-scenarioB-cookie.png` | Scenario B: PHPSESSID cookie in clear text |
| `wireshark-tcp-conversations.png` | Statistics > Conversations, comparing TCP streams |

### bonus/
| File | Shows |
|------|-------|
| `bonus-session-hijack.png` | Reusing the captured cookie to reach the admin dashboard |
| `bonus-gobuster.png` | Directory enumeration of the web server |
| `bonus-curl-replay.png` | Replaying captured requests with curl |

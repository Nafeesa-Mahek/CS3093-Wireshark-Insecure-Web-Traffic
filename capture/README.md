# Capture

| File | Description |
|------|-------------|
| `traffic_capture.pcapng` | Wireshark capture taken on Kali's host-only interface while logging in to and browsing DVWA. 153 packets: ARP, DNS, TCP and HTTP. |

Open it in Wireshark and try these filters:

```
http
http.request.method == "POST"
ip.addr == 192.168.56.101
http.cookie contains "PHPSESSID"
```

The login and cookie values inside are DVWA lab defaults from an isolated network.

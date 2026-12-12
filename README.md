# Network Traffic Analysis

I used Nmap and Wireshark to study how network scan traffic appears in packet captures. This project documents scan patterns from a lab environment and compares Nmap's results with the packets visible in Wireshark.

## What I did

- Ran Nmap scans against lab machines and saved packet captures for offline analysis.
- Compared TCP SYN, connect, ACK, window, Maimon, NULL, FIN, and Xmas scan traffic.
- Examined UDP and SCTP scan examples, plus service/version detection and default scripts.
- Used packet flags and responses to understand how scan behavior relates to reported port states.

## Project files

- [`lab/README.md`](lab/README.md) — detailed scan-by-scan notes and analysis.
- `lab/*.pcapng` — captures that can be opened in Wireshark.

## Review the captures

1. Open a `.pcapng` file from `lab/` in Wireshark.
2. Filter by protocol, for example `tcp`, `udp`, or `sctp`.
3. Inspect packet flags and responses, then compare them with the scan notes.

## Scope

These are lab captures for offline study, not a scan of a production or third-party system. Only scan devices and networks you own or are explicitly authorized to assess. The captures and notes focus on Nmap scan traffic; add separate captures and observations before claiming analysis of other protocols such as DNS, ARP, or HTTP/HTTPS.

## References

- [Nmap Port Scanning Techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Nmap Service and Version Detection](https://nmap.org/book/vscan.html)
- [Nmap Scripting Engine](https://nmap.org/book/nse.html)

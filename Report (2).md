# Task 5 Report: Network Traffic Analysis

**Name:** R. Divya
**Date:** 27-12-2026
**Interface:** Wi-Fi (local IP 192.168.1.39)

## Protocols identified
| Protocol | Packet details | Purpose |
|---|---|---|
| DNS | Query from 192.168.1.39 to 8.8.8.8 (frame 1, 85 bytes), name fd.api.iris.microsoft.com | Finds the IP address of a domain |
| UDP | Source port 54150, destination port 53 | Carried the DNS query |
| TCP | 192.168.1.39:59752 and 172.64.150.5:443, flags ACK and PSH, ACK | Reliable data transfer |

## Ping test
`ping google.com` resolved to 172.217.24.110.
Sent 4, received 4, lost 0 (0% loss). Minimum 16 ms, maximum 18 ms, average 16 ms.

## Observations
- The TCP traffic used port 443, which is normally HTTPS (encrypted).
- Data packets from the server carried 1400 bytes each, and my PC replied with ACK packets.
- A TCP Window Update showed my PC increasing its receive window.

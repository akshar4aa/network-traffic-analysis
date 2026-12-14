# Wireshark Analysis Notes

## Capture environment
- Operating system: Windows
- Analyzer: Wireshark
- Interface used for routed traffic: Cloudflare WARP
- The interface was selected after Wi-Fi captures did not show the expected outbound traffic in the tested views.

## ICMP connectivity test
Command:
```cmd
ping -4 -n 4 8.8.8.8
```

Recorded result:
- Sent: 4
- Received: 4
- Lost: 0 (0% loss)
- Average round-trip time in the second recorded run: 27 ms

Wireshark filter:
```wireshark
icmp
```

The WARP-interface capture showed Echo Request and Echo Reply packets between the local WARP address and 8.8.8.8.

## DNS analysis
Wireshark filter:
```wireshark
dns
```

Observed:
- DNS query and response packets.
- A and AAAA record lookups.
- Resolver traffic between the WARP interface and the DNS resolver.
- The selected response packet used UDP source port 53.

Public screenshots should keep queried domain names and addresses redacted.

## TCP analysis
SYN filter:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK filter:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

ACK-only / no-payload filter used:
```wireshark
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```

Observed TCP traffic included connections using destination port 443 and both IPv4 and IPv6. The ACK-only filter can also include FIN-ACK and keep-alive ACK packets. To demonstrate a specific three-way handshake, correlate the SYN, SYN-ACK, and final ACK in the same TCP stream rather than treating separate filtered packet lists as one connection.

## Privacy note
Packet captures can contain browsing-related DNS names, internal addresses, hostnames, and other metadata. Review and sanitize captures before sharing. This repository is intended to publish explanatory notes and sanitized screenshots, not raw packet dumps.

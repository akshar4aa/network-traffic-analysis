# Capture Session Log

This log records observations visible in the screenshots from the practical Wireshark session. Packet counters are snapshots from live captures and are not fixed benchmarks.

## Capture environment
- Operating system: Windows
- Analyzer: Wireshark
- Interface used for the routed traffic: Cloudflare WARP
- Addressing observed: IPv4 and IPv6

## ICMP test
Command:
```cmd
ping -4 -n 4 8.8.8.8
```

Command Prompt result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average round-trip time: 27 ms in the second displayed run

Wireshark filter:
```wireshark
icmp
```

The WARP-interface screenshot showed Echo Request and Echo Reply traffic to/from 8.8.8.8.

## DNS test
Wireshark filter:
```wireshark
dns
```

Screenshot snapshot:
- Total packets captured at that moment: 1,570
- Packets displayed by the DNS filter: 50
- DNS query and response packets were visible.
- A and AAAA lookups were present.
- A selected response used UDP source port 53.

## TCP test
Initial SYN filter:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```
Screenshot snapshot:
- Total packets captured: 10,123
- Packets displayed: 25

SYN-ACK filter:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```
Screenshot snapshot:
- Total packets captured: 11,214
- Packets displayed: 26

ACK-bearing, no-payload filter:
```wireshark
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```
Screenshot snapshot:
- Total packets captured: 12,663
- Packets displayed: 4,553

The TCP packet lists included traffic using port 443 and both IPv4 and IPv6. The ACK-bearing filter is broad and can also match keep-alive ACK and FIN-ACK packets. These separate screenshots do not by themselves prove that a specific final ACK belongs to one particular SYN/SYN-ACK exchange; correlate one `tcp.stream` to verify a complete handshake.

## Notes
- The counts above were recorded from the screenshots and are historical snapshots, not a controlled comparison.
- No raw packet dump is included in this repository.
- Use [capture-workflow.md](capture-workflow.md) to repeat the exercises and [display-filters.txt](display-filters.txt) for the filters.

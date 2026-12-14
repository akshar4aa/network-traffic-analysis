# Network Traffic Analysis Using Wireshark

## Project Overview
A hands-on networking fundamentals project using Wireshark to capture and inspect network traffic across ICMP, DNS, and TCP. The exercises use live packet captures from a Windows laptop, including a Cloudflare WARP virtual interface.

## Objectives
- Observe packet-level network communication.
- Inspect ICMP echo requests and replies.
- Analyze DNS queries and responses.
- Examine TCP connection setup flags (SYN and SYN-ACK) and ACK-bearing traffic.
- Practice Wireshark display filters and packet-detail inspection.

## Tools and Technologies
- Wireshark
- TCP/IP
- ICMP
- DNS
- TCP
- IPv4 and IPv6
- Windows Command Prompt
- Cloudflare WARP (capture interface used for the routed traffic shown)

## Practical Work

### 1. ICMP Connectivity Analysis
Used `ping -4 -n 4 8.8.8.8` to test reachability to Google Public DNS. The command output showed 4 packets sent, 4 received, 0% packet loss, and an average round-trip time of 27 ms in the second recorded test.

Display filter:
```wireshark
icmp
```

### 2. DNS Query and Response Analysis
Captured DNS traffic on the Cloudflare WARP interface, including A and AAAA queries and responses.

Display filter:
```wireshark
dns
```

The observed DNS packet list showed query and response traffic over UDP, including a response using source port 53. Domain names and addresses are intentionally omitted from this summary.

### 3. TCP Connection Analysis
Used SYN and SYN-ACK display filters to inspect TCP connection setup traffic, including connections to destination port 443. Also inspected ACK-bearing packets.

Initial SYN packets:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK packets:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

ACK-bearing packets without SYN flags or TCP payload:
```wireshark
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```

**Note:** The ACK filter can include acknowledgements from many TCP conversations, including keep-alive and FIN-ACK packets. Correlate packets within the same TCP stream before claiming that a particular SYN, SYN-ACK, and final ACK form one complete handshake.

## Key Learnings
- Capturing live traffic on the correct network interface.
- Using display filters to isolate protocol traffic.
- Reading IP addresses, transport ports, packet lengths, and TCP flags.
- Recognizing ICMP echo request/reply traffic.
- Interpreting DNS A and AAAA queries and responses.
- Understanding the purpose of SYN, SYN-ACK, and ACK in TCP connection establishment.

## Documentation
- [Detailed project report](documentation/project-report.md)
- [Analysis notes](documentation/analysis-notes.md)
- [Screenshot folder guidance](screenshots/README.md)
- [Capture folder guide](captures/README.md)
- [Capture workflow](captures/capture-workflow.md)
- [Capture session log](captures/capture-session-log.md)
- [Wireshark display filters](captures/display-filters.txt)

## Repository Structure
```text
network-traffic-analysis/
├── README.md
├── screenshots/
│   └── README.md
├── captures/
│   ├── README.md
│   ├── capture-workflow.md
│   ├── capture-session-log.md
│   └── display-filters.txt
└── documentation/
    ├── analysis-notes.md
    └── project-report.md
```

## Privacy and Responsible Sharing
Packet captures can expose DNS history, internal addresses, hostnames, and other connection metadata. Review and sanitize captures before sharing. The captures folder contains the repeatable capture workflow, session observations, and display-filter reference. Raw packet dumps are not included.

## Reproducing the Exercises
1. Install and open Wireshark.
2. Select the interface carrying the traffic you want to inspect.
3. Start a capture and generate traffic (for example, use ping or nslookup).
4. Stop the capture and apply the relevant display filter.
5. Select packets and inspect the protocol details pane.
6. Save sanitized screenshots and document what the packets demonstrate.

## Author
Akshara Kalivemula

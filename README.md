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

The capture showed ICMP Echo Request and Echo Reply traffic between the WARP virtual interface and the ping destination.

### 2. DNS Query and Response Analysis
Captured DNS traffic on the Cloudflare WARP interface. The packet list included A and AAAA queries and responses, demonstrating both IPv4 and IPv6 name resolution.

Display filter:
```wireshark
dns
```

The capture showed DNS query and response packets between the WARP interface and its resolver. Domain names and addresses should be reviewed and redacted in any screenshots shared publicly.

### 3. TCP Connection Analysis
Used SYN and SYN-ACK display filters to inspect TCP connection setup traffic, including connections to destination port 443. Also inspected ACK-bearing packets without SYN flags or TCP payload.

SYN (initial connection request):
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK (server acknowledgement):
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

ACK-bearing packets without SYN or payload:
```wireshark
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```

**Note:** The last filter can also match packets such as FIN-ACK, and its results may include acknowledgements from many TCP conversations. Correlate packets within the same TCP stream before claiming that a particular SYN, SYN-ACK, and ACK form one complete handshake.

## Key Learnings
- Capturing live traffic on the correct network interface.
- Using display filters to isolate protocol traffic.
- Reading IP addresses, transport ports, packet lengths, and TCP flags.
- Recognizing ICMP echo request/reply traffic.
- Interpreting DNS A and AAAA queries and responses.
- Understanding the purpose of SYN, SYN-ACK, and ACK in TCP connection establishment.

## Repository Structure
```text
network-traffic-analysis/
├── README.md
├── screenshots/
├── captures/
└── documentation/
```

Add your own sanitized screenshots and analysis notes to the folders above. Do not upload raw packet captures until you have reviewed them for personal DNS queries, internal addresses, hostnames, and other private network details.

## Reproducing the Exercises
1. Install and open Wireshark.
2. Select the interface carrying the traffic you want to inspect.
3. Start a capture and generate traffic (for example, use ping or nslookup).
4. Stop the capture and apply the relevant display filter.
5. Select packets and inspect the protocol details pane.
6. Save sanitized screenshots and document what the packets demonstrate.

## Author
Akshara Kalivemula

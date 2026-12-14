# Network Traffic Analysis Using Wireshark

## Project Overview
A hands-on networking fundamentals project using Wireshark to capture and inspect network traffic across ICMP, DNS, and TCP. The exercises use live packet captures from a Windows laptop, including a Cloudflare WARP virtual interface.

## Objectives
- Observe packet-level network communication.
- Inspect ICMP echo requests and replies.
- Analyze DNS queries and responses.
- Examine TCP connection setup flags (SYN and SYN-ACK) and ACK traffic.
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

Observed source and destination addresses on the WARP interface included `172.16.0.2` and `8.8.8.8`.

### 2. DNS Query and Response Analysis
Captured DNS traffic on the Cloudflare WARP interface. The packet list included A and AAAA queries and responses for domains such as `chatgpt.com`, `beacons.gcp.gvt2.com`, and `client.wns.windows.com`.

Display filter:
```wireshark
dns
```

The observed DNS resolver address was `162.159.36.1`. DNS responses included IPv4 and IPv6 records.

### 3. TCP Connection Analysis
Used SYN and SYN-ACK display filters to inspect TCP connection setup traffic, including connections to destination port 443. Also inspected pure ACK packets.

SYN (initial connection request):
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK (server acknowledgement):
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Pure ACK packets without TCP payload:
```wireshark
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```

**Note:** The captures show SYN, SYN-ACK, and ACK packets, but the ACK filter can include acknowledgements from many TCP conversations. A specific three-packet handshake should be correlated using the same stream/connection before claiming that all three packets belong to one handshake.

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

# Project Report: Network Traffic Analysis Using Wireshark

## 1. Introduction
This project explores how common network protocols behave by capturing live traffic and inspecting packet details in Wireshark. The practical exercises cover ICMP connectivity testing, DNS name resolution, and TCP connection-control flags.

## 2. Environment
- Operating system: Windows
- Packet analyzer: Wireshark
- Capture interface: Cloudflare WARP virtual adapter for the routed traffic shown
- Command-line utility: Windows Command Prompt

The capture interface matters: the expected traffic was not visible in the initial Wi-Fi capture. Switching to the WARP interface exposed the routed ICMP, DNS, and TCP packets used for the analysis.

## 3. Methodology and Results

### 3.1 ICMP connectivity test
Command:
```cmd
ping -4 -n 4 8.8.8.8
```

Recorded result from the second test:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average round-trip time: 27 ms

Wireshark display filter:
```wireshark
icmp
```

The capture displayed Echo Request and Echo Reply packets. This demonstrates successful ICMP reachability during the test.

### 3.2 DNS analysis
A DNS lookup was generated with:
```cmd
nslookup example.com 8.8.8.8
```

DNS traffic was then inspected on the active capture interface using:
```wireshark
dns
```

The capture contained DNS standard queries and responses, including A and AAAA record activity. The packet details pane identified DNS over UDP, with the response packet using source port 53. The capture also showed that DNS traffic visible on the WARP interface used the resolver path associated with that interface; it should not be assumed that the command-line resolver argument necessarily appears as the outer destination on a tunnel interface.

### 3.3 TCP analysis
The following display filters were applied.

Initial SYN packets:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

SYN-ACK packets:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

ACK-bearing packets without SYN flags or payload:
```wireshark
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0
```

The packet list showed TCP traffic including connections to port 443 and both IPv4 and IPv6 traffic. The first filter isolated initial SYN packets; the second isolated SYN-ACK packets. The third produced a broader set of ACK-bearing packets and may include keep-alive and FIN-ACK traffic.

**Interpretation caution:** These filtered lists demonstrate that the flags were observed, but they do not alone prove that a specific SYN, SYN-ACK, and final ACK belong to the same TCP connection. To demonstrate one complete three-way handshake, select a packet and use **Follow → TCP Stream** or apply `tcp.stream eq N` using the stream number shown by Wireshark, then verify the three packets within that stream.

## 4. Key Findings
- Selecting the correct capture interface is essential. The routed traffic used in this exercise was visible on the Cloudflare WARP virtual interface.
- ICMP testing completed with 0% packet loss in the recorded test.
- DNS query and response traffic was successfully captured and inspected.
- TCP SYN and SYN-ACK packets were identified, and ACK-bearing traffic was filtered for further inspection.
- Wireshark display filters make it easier to focus on individual protocols and packet types.

## 5. Limitations
- The packet counts shown in the screenshots are snapshots at different moments during live capture. They are not directly comparable totals for a controlled benchmark.
- The ACK-only filter is intentionally broad and can match several kinds of acknowledgement packets.
- A complete TCP handshake must be correlated within one stream before drawing conclusions about an individual connection.
- Results describe this capture session and network configuration; they are not universal performance measurements.

## 6. Privacy and Responsible Sharing
Packet captures can expose DNS history, internal IP addresses, hostnames, connection metadata, and other details. Review captures before sharing them. This repository is intended to contain sanitized screenshots and explanatory notes; do not publish raw capture files unless they have been carefully reviewed and sanitized.

## 7. Conclusion
The project provided practical experience with packet capture, display filters, and the interpretation of ICMP, DNS, and TCP traffic. It reinforced the importance of choosing the correct network interface and correlating packet-level evidence before making protocol-level conclusions.

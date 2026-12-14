# Capture Session Log

This folder records the packet-capture sessions used in the project. Raw packet files are not included in the public repository because they can contain browsing-related DNS names, IP addresses, hostnames, and connection metadata.

## Capture environment
- Operating system: Windows
- Packet analyzer: Wireshark
- Interface used for the routed traffic shown: Cloudflare WARP
- Capture format used locally: PCAPNG

## Capture sessions

| Session | Traffic examined | Wireshark display filter | Evidence |
|---|---|---|---|
| ICMP connectivity | Echo Requests and Echo Replies to 8.8.8.8 | `icmp` | [ICMP screenshot](../screenshots/README.md) |
| DNS analysis | DNS queries and responses, including A and AAAA records | `dns` | [DNS screenshot](../screenshots/README.md) |
| TCP SYN | Initial TCP connection requests | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | [TCP screenshots](../screenshots/README.md) |
| TCP SYN-ACK | TCP connection acknowledgements from servers | `tcp.flags.syn == 1 && tcp.flags.ack == 1` | [TCP screenshots](../screenshots/README.md) |
| TCP ACK | ACK-bearing packets without SYN flags or payload | `tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0` | [TCP screenshots](../screenshots/README.md) |

## Local capture files

The following are suggested local filenames. Add them here only if you decide to publish reviewed, sanitized capture files:

- `icmp-traffic.pcapng`
- `dns-traffic.pcapng`
- `tcp-traffic.pcapng`

## Privacy checklist before publishing PCAPNG files

- Review DNS queries and responses for personal browsing history.
- Review internal IP addresses, hostnames, and device identifiers.
- Remove unrelated background traffic.
- Confirm that the file contains no credentials, tokens, or other sensitive application data.
- Prefer sharing sanitized screenshots and this capture log when raw packet-level data is not essential.

**Current status:** This public folder contains the capture log and privacy guidance. Raw PCAPNG files have not been published.

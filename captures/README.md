# Packet Captures

This folder contains the capture workflow and Wireshark display-filter reference used in the project.

## Files
- [Capture workflow](capture-workflow.md): repeatable steps for capturing ICMP, DNS, and TCP traffic.
- [Wireshark display filters](display-filters.txt): filters used to isolate protocol packets.

## Packet capture files
The original `.pcapng` files are not currently included in this public repository. They must come from the actual local Wireshark capture session; a placeholder or recreated file would not be valid evidence of the analysis.

To save your own captures in Wireshark:
1. Stop the capture.
2. Choose **File → Save As**.
3. Save protocol-specific files locally, for example:
   - `icmp-traffic.pcapng`
   - `dns-traffic.pcapng`
   - `tcp-traffic.pcapng`

## Before uploading raw captures
Wireshark files may contain DNS query history, private/public IP addresses, hostnames, connection metadata, and sometimes payload data. Review the packet list and packet bytes before making any capture public. For a resume portfolio, the sanitized screenshots and written analysis are usually enough; keep raw captures local unless you have deliberately reviewed and sanitized them.

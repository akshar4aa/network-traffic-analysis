# Capture Workflow

This folder documents how the packet captures for this project were produced and how to repeat them. The original packet captures should be saved locally and reviewed before any public upload.

## Capture environment
- Operating system: Windows
- Tool: Wireshark
- Interface used for the observed routed traffic: Cloudflare WARP
- Network tests: ICMP ping, DNS lookup, and normal TCP/HTTPS traffic

## 1. ICMP capture
1. Open Wireshark and select the interface carrying the traffic. For this project, the routed packets were visible on Cloudflare WARP.
2. Start capturing with no capture filter.
3. In Command Prompt, run:

   ```cmd
   ping -4 -n 4 8.8.8.8
   ```

4. Stop the capture and apply the display filter:

   ```wireshark
   icmp
   ```

5. Inspect Echo Request and Echo Reply packets.

## 2. DNS capture
1. Start a fresh capture on the interface carrying the DNS traffic.
2. Generate a lookup:

   ```cmd
   nslookup example.com 8.8.8.8
   ```

3. Apply the display filter:

   ```wireshark
   dns
   ```

4. Inspect query and response packets, including A and AAAA records.
5. Remember: with a VPN or tunnel interface, the resolver visible in the packet capture may differ from the resolver specified to the command because traffic can be routed through the tunnel.

## 3. TCP capture
1. Start capturing on the same interface.
2. Generate normal web traffic by opening a website in a browser.
3. Apply the SYN, SYN-ACK, and ACK filters listed in `display-filters.txt`.
4. To verify a complete handshake, correlate all three packets within the same TCP stream. Separate filter results may contain packets from unrelated connections.

## Suggested local capture filenames
Save separate captures locally using clear names:
- `icmp-traffic.pcapng`
- `dns-traffic.pcapng`
- `tcp-traffic.pcapng`

These are suggested filenames, not files included in this repository.

## Before publishing a capture
Review the capture for:
- DNS query history and hostnames
- Internal/private IP addresses
- Public IP addresses and connection metadata
- Any payload or identifying information

Prefer publishing sanitized screenshots and written findings. Only add a raw `.pcapng` file if you have reviewed it and deliberately decided it is safe to make public.

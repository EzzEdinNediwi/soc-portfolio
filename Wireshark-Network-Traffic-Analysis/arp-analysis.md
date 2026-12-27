# ARP Traffic Analysis

## Objective
Understand how devices discover MAC addresses using ARP and how to identify ARP requests and replies in Wireshark.

## Tool Used
- Wireshark

## Practical Tasks Performed

1. Captured network traffic using Wireshark.
2. Applied the display filter `arp`.
3. Identified ARP Request packets.
4. Identified ARP Reply packets.
5. Inspected the following fields:
   - Sender MAC Address
   - Sender IP Address
   - Target MAC Address
   - Target IP Address
6. Correlated an ARP Request and its corresponding ARP Reply.

## Key Concepts Learned

- ARP stands for Address Resolution Protocol.
- ARP maps an IPv4 address to a MAC address on a local network.
- An ARP Request asks which device owns a particular IPv4 address.
- An ARP Reply provides the corresponding MAC address.
- For traffic going outside the local network, a device generally resolves the MAC address of its default gateway.

## Wireshark Display Filters

| Purpose | Filter |
|---|---|
| All ARP packets | `arp` |
| ARP Requests | `arp.opcode == 1` |
| ARP Replies | `arp.opcode == 2` |

## SOC Relevance

ARP analysis can help analysts:
- Identify devices communicating on a local network.
- Investigate unexpected IP-to-MAC mappings.
- Detect potential ARP spoofing or poisoning activity.

## Practical Experience

Successfully inspected ARP requests and replies and identified sender and target IP/MAC addresses in a personal lab environment.

## Learning Status
Beginner-level practical experience. Further practice is required to identify suspicious ARP behavior confidently.

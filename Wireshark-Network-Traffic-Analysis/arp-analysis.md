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
5. Inspected sender and target protocol (IP) addresses and hardware (MAC) addresses.
6. Correlated an ARP Request with its corresponding ARP Reply.

## Key Concepts Learned
- ARP stands for Address Resolution Protocol.
- ARP maps an IPv4 address to a MAC address on the local IPv4 network.
- An ARP Request asks which device has a particular IPv4 address.
- An ARP Reply provides the corresponding MAC address.
- For traffic going outside the local subnet, a device generally resolves the MAC address of its default gateway, not the remote server's MAC address.

## Illustrative Example (Not Captured Evidence)
The following addresses are reserved for documentation and examples. They do not identify devices on my actual network.

- Example host: `192.0.2.10`
- Example target on the same illustrative LAN: `192.0.2.20`

An ARP Request from the example host could ask: "Who has 192.0.2.20?" The device using that address may reply with its MAC address. The addresses above are examples only; this is not a claim that these exact addresses appeared in my capture.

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
- Look for possible ARP spoofing or poisoning activity.

An unusual ARP packet alone does not prove an attack; analysts should validate the mapping and investigate surrounding network activity.

## Practical Experience
Practised filtering ARP traffic, inspecting sender and target fields, and correlating an ARP request and reply in a personal lab environment.

## Learning Status
Beginner-level practical experience. Further practice is required to identify suspicious ARP behavior confidently.

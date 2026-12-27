# Wireshark Network Traffic Analysis

## Overview
This project documents beginner-level hands-on practice using Wireshark to capture and analyze network traffic as part of my Junior SOC Analyst training.

## Objectives
- Understand basic network traffic and protocols.
- Analyze ARP requests and replies.
- Investigate DNS queries and responses.
- Understand TCP connection establishment and termination.
- Identify common TCP flags and port numbers.
- Practise basic SOC investigation and network traffic analysis.

## Practical Exercises

### 1. Wireshark Fundamentals
- Opened Wireshark and captured network traffic.
- Identified source IP, destination IP, protocols, and ports.
- Used display filters to narrow down traffic.

### 2. ARP Analysis
- Filtered ARP traffic.
- Inspected ARP requests and replies.
- Identified sender and target IP and MAC address fields.
- Practised correlating a request with its corresponding reply.

### 3. DNS Analysis
- Filtered DNS packets.
- Identified DNS queries and responses.
- Inspected DNS answers and A records.
- Reviewed A, AAAA, CNAME, MX, TXT, and HTTPS record types.
- Practised distinguishing queries from responses.

### 4. TCP Analysis
- Observed the TCP three-way handshake: SYN, SYN-ACK, ACK.
- Studied TCP flags: SYN, ACK, PSH, FIN, and RST.
- Investigated TCP retransmission indicators.
- Examined TCP conversations, addresses, ports, packet counts, and bytes.

## Wireshark Display Filter Cheat Sheet

| Purpose | Display Filter |
|---|---|
| All ARP packets | `arp` |
| ARP Requests | `arp.opcode == 1` |
| ARP Replies | `arp.opcode == 2` |
| Traffic involving an IPv4 address | `ip.addr == X` |
| TCP traffic | `tcp` |
| TCP traffic using a port | `tcp.port == X` |
| DNS packets | `dns` |
| DNS queries | `dns.flags.response == 0` |
| DNS responses | `dns.flags.response == 1` |
| Packets with SYN flag | `tcp.flags.syn == 1` |
| Initial SYN packets | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK packets | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| Packets with ACK flag | `tcp.flags.ack == 1` |
| TCP retransmissions | `tcp.analysis.retransmission` |

Note: `tcp.flags.ack == 1` matches many packets with the ACK flag; it does not isolate only the final ACK of a handshake.

## SOC Investigation Practice
Practised a hypothetical suspicious-connection scenario by:
- Reviewing the destination address and connection details.
- Considering traffic volume and surrounding activity.
- Checking threat-intelligence context.
- Considering how to identify the process responsible for a connection.
- Emphasizing evidence collection and escalation before deciding whether traffic is malicious.

## Privacy Note
IP addresses included in these documents are reserved documentation examples from TEST-NET ranges. They are not actual addresses from my computer or network. No real MAC addresses or packet captures are published.

## Learning Status
This project represents beginner-level hands-on training in a personal lab environment. Further practice is needed with advanced packet analysis and realistic investigation scenarios.

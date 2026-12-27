# Wireshark Network Traffic Analysis

## Overview
This project documents my hands-on practice using Wireshark to capture and analyze network traffic as part of my Junior SOC Analyst training.

## Objectives
- Understand basic network traffic and protocols.
- Analyze ARP requests and replies.
- Investigate DNS queries and responses.
- Understand TCP communication and connection establishment.
- Identify common TCP flags and port numbers.
- Practise basic SOC investigation and network traffic analysis.

## Practical Exercises

### 1. Wireshark Fundamentals
- Opened Wireshark and captured network traffic.
- Identified source IP, destination IP, protocols and ports.

### 2. ARP Analysis
- Filtered ARP traffic.
- Inspected ARP requests and replies.
- Identified sender and target IP and MAC addresses.
- Practised correlating ARP requests with replies.

### 3. DNS Analysis
- Filtered DNS packets.
- Identified DNS queries and responses.
- Inspected DNS A and AAAA record types.
- Practised distinguishing DNS queries from responses.

### 4. TCP Analysis
- Observed the TCP three-way handshake:
  - SYN
  - SYN-ACK
  - ACK
- Studied TCP flags: SYN, ACK, PSH, FIN and RST.
- Investigated TCP retransmission indicators.
- Examined TCP conversations, IP addresses, ports, packet counts and bytes.

## Wireshark Display Filter Cheat Sheet

| Purpose | Display Filter |
|---|---|
| All ARP packets | `arp` |
| ARP Requests | `arp.opcode == 1` |
| ARP Replies | `arp.opcode == 2` |
| Traffic involving an IP | `ip.addr == X` |
| TCP traffic | `tcp` |
| TCP traffic using a port | `tcp.port == X` |
| DNS packets | `dns` |
| DNS queries | `dns.flags.response == 0` |
| DNS responses | `dns.flags.response == 1` |
| SYN packets | `tcp.flags.syn == 1` |
| Initial SYN packets | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK packets | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| ACK packets | `tcp.flags.ack == 1` |
| TCP retransmissions | `tcp.analysis.retransmission` |

## SOC Investigation Practice
Practised investigating a hypothetical suspicious network connection by:
- Checking the destination IP.
- Reviewing connection details and traffic patterns.
- Considering threat intelligence information.
- Identifying the process responsible for a connection.
- Understanding the importance of collecting evidence and escalating suspicious activity.

## Skills Developed
- Wireshark fundamentals
- Network traffic analysis
- ARP investigation
- DNS investigation
- TCP analysis
- IP address and port identification
- Basic SOC investigation methodology

## Learning Status
This project represents beginner-level hands-on training in a personal lab environment. Further practice is needed with advanced packet analysis and real-world security investigations.

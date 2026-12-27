# TCP Traffic Analysis

## Objective
Understand TCP communication, connection establishment, termination, ports, and conversations using Wireshark.

## Tool Used
- Wireshark

## Practical Tasks Performed

1. Captured TCP traffic using Wireshark.
2. Applied the `tcp` display filter.
3. Identified the TCP three-way handshake:
   - SYN
   - SYN-ACK
   - ACK
4. Inspected TCP flags:
   - SYN: Starts a connection.
   - ACK: Acknowledges received data.
   - PSH: Requests prompt delivery of received data to the application.
   - FIN: Initiates graceful connection closure.
   - RST: Resets a connection.
5. Used TCP retransmission filters and inspected packets.
6. Opened Statistics → Conversations → TCP.
7. Examined source and destination IP addresses, ports, packet counts, bytes, and duration.

## TCP Display Filters

| Purpose | Filter |
|---|---|
| All TCP packets | `tcp` |
| SYN packets | `tcp.flags.syn == 1` |
| Initial SYN packets | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK packets | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| ACK packets | `tcp.flags.ack == 1` |
| TCP retransmissions | `tcp.analysis.retransmission` |
| Traffic using a specific port | `tcp.port == X` |

## Common TCP Ports

| Port | Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 445 | SMB |
| 3389 | RDP |

## TCP Port Ranges

- 0–1023: Well-known ports.
- 1024–49151: Registered ports.
- 49152–65535: Dynamic/private ports.

## SOC Relevance

TCP analysis helps SOC analysts:
- Understand connection establishment and termination.
- Investigate repeated connection attempts.
- Identify possible network communication problems.
- Examine unusual connections and traffic patterns.
- Investigate potential SYN flood indicators.
- Understand communication between local devices and public servers.

## Practical Investigation Exercise

Practised reviewing a hypothetical suspicious connection involving:
- A local computer and a public IP address.
- HTTPS traffic on port 443.
- Traffic volume and packet counts.
- Threat intelligence information.
- Identifying the process responsible for initiating a connection.

The exercise emphasized investigating context and collecting evidence before deciding whether traffic is malicious.

## Learning Status

Beginner-level hands-on experience with TCP traffic analysis. Further practice is required with retransmissions, connection troubleshooting, and real-world network security investigations.

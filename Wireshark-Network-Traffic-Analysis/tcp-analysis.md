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
4. Inspected common TCP flags:
   - SYN: Requests or participates in establishing a connection.
   - ACK: Acknowledges received data or control information.
   - PSH: Indicates that received data should be pushed toward the receiving application promptly.
   - FIN: Initiates an orderly close of the sender's direction of the TCP connection.
   - RST: Resets a connection.
5. Used a TCP retransmission filter and inspected matching packets.
6. Opened Statistics → Conversations → TCP.
7. Examined endpoint addresses, ports, packet counts, bytes, and duration.

## TCP Display Filters

| Purpose | Filter |
|---|---|
| All TCP packets | `tcp` |
| Packets with SYN flag | `tcp.flags.syn == 1` |
| Initial SYN packets | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK packets | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| Packets with ACK flag | `tcp.flags.ack == 1` |
| TCP retransmissions | `tcp.analysis.retransmission` |
| Traffic using a specific port | `tcp.port == X` |

Note: An ACK flag appears in many TCP packets. The filter `tcp.flags.ack == 1` does not show only the third packet of the three-way handshake.

## Common TCP Ports

| Port | Common Service |
|---|---|
| 22 | SSH |
| 53 | DNS (DNS can also use UDP) |
| 80 | HTTP |
| 443 | HTTPS |
| 445 | SMB |
| 3389 | RDP |

## TCP Port Ranges
- 0–1023: Well-known ports.
- 1024–49151: Registered ports.
- 49152–65535: Dynamic/private ports.

A port number alone does not prove which application is running; analysts should consider traffic and endpoint context.

## Illustrative Conversation (Not Captured Evidence)
The following TEST-NET addresses are reserved for documentation and examples. They are not actual addresses from my computer or network.

- Example client: `192.0.2.10`
- Example remote endpoint: `198.51.100.25`
- Example destination port: `443` (commonly used for HTTPS)

This is a fictional example to explain how a local endpoint may communicate with a remote service. It is not a claim that these exact addresses or this exact conversation appeared in my capture.

## SOC Relevance
TCP analysis can help SOC analysts:
- Understand connection establishment and termination.
- Investigate repeated connection attempts.
- Identify possible network communication problems.
- Examine unusual connections and traffic patterns.
- Investigate possible SYN-flood indicators.
- Understand communication between local devices and remote servers.

A pattern such as many SYN packets with few SYN-ACK responses may warrant investigation, but it is not sufficient by itself to confirm a SYN flood.

## Practical Investigation Exercise
Practised reviewing a hypothetical suspicious connection scenario, considering:
- The destination address and port.
- Packet counts, bytes, and connection duration.
- Threat-intelligence context.
- The need to identify the process responsible for initiating a connection.
- Collecting evidence and escalating before deciding whether traffic is malicious.

## Learning Status
Beginner-level hands-on experience with TCP traffic analysis. Further practice is required with retransmissions, connection troubleshooting, and realistic network security investigations.

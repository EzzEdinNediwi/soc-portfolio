# DNS Traffic Analysis

## Objective
Understand how DNS works and how to identify DNS queries and responses using Wireshark.

## Tool Used
- Wireshark

## Practical Tasks Performed
1. Captured network traffic using Wireshark.
2. Applied the display filter `dns`.
3. Generated DNS activity by visiting a website.
4. Identified DNS queries and responses in the capture.
5. Inspected DNS response details and the Answers section.
6. Identified an A record in a DNS response.
7. Applied separate filters for DNS queries and responses.

## Key Concepts Learned
- DNS stands for Domain Name System.
- DNS translates domain names into IP addresses and provides other DNS information.
- A DNS query requests information.
- A DNS response provides the requested information.
- DNS commonly uses UDP port 53; TCP is also used in certain circumstances.

## DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address |
| AAAA | Maps a domain name to an IPv6 address |
| CNAME | Points to another domain name |
| MX | Identifies mail servers |
| TXT | Stores text information |
| HTTPS | Provides HTTPS/SVCB connection information |

## Illustrative Example (Not Captured Evidence)
The domain `example.com` is used here as a documentation example. The following TEST-NET address is reserved for documentation and is not presented as an address observed in my capture:

- Example domain: `example.com`
- Illustrative IPv4 address: `192.0.2.30`

An A record can map a domain name to an IPv4 address. This example is included to explain the concept only; it does not claim that the DNS response in my lab contained this address.

## Wireshark Display Filters

| Purpose | Filter |
|---|---|
| All DNS packets | `dns` |
| DNS Queries | `dns.flags.response == 0` |
| DNS Responses | `dns.flags.response == 1` |

## SOC Relevance
DNS analysis can help SOC analysts:
- Investigate suspicious domain lookups.
- Identify unusual DNS request patterns.
- Investigate possible malware command-and-control communication.
- Identify lookups for potentially malicious domains.

A suspicious-looking domain or repeated query is an investigation lead, not proof of compromise by itself.

## Practical Experience
Practised capturing DNS traffic, inspecting queries and responses, identifying record types, and using Wireshark display filters.

## Learning Status
Beginner-level practical experience. More practice is needed to investigate suspicious DNS behavior and assess potentially malicious domains.

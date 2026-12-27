# DNS Traffic Analysis

## Objective
Understand how DNS works and how to identify DNS queries and responses using Wireshark.

## Tool Used
- Wireshark

## Practical Tasks Performed

1. Captured network traffic using Wireshark.
2. Applied the display filter `dns`.
3. Generated DNS traffic by visiting a website.
4. Identified DNS queries and responses.
5. Inspected DNS response details and the Answers section.
6. Identified an A record in a DNS response.
7. Applied separate filters for DNS queries and responses.

## Key Concepts Learned

- DNS stands for Domain Name System.
- DNS translates domain names into IP addresses and provides other DNS information.
- A DNS query requests information.
- A DNS response provides the requested information.
- Standard DNS commonly uses UDP port 53, but TCP can also be used.

## DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Points to another domain name |
| MX | Identifies mail servers |
| TXT | Stores text information |
| HTTPS | Provides HTTPS/SVCB connection information |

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
- Identify connections to potentially malicious domains.

## Practical Experience

Successfully captured DNS traffic, inspected queries and responses, identified DNS record types, and used Wireshark display filters.

## Learning Status
Beginner-level practical experience. More practice is needed to investigate suspicious DNS behavior and identify malicious domains.

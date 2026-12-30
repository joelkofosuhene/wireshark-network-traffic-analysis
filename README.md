# Network Traffic Analysis Using Wireshark

## Project Overview

This project involved analyzing network traffic using Wireshark to understand network communication, inspect protocols, and investigate potentially unusual network behavior.

A packet capture containing **286 packets** was examined to investigate DNS queries, IP addressing, TCP connections, TLS encryption, and network protocol distribution.

## Tools Used

- Wireshark
- macOS
- TCP/IP
- DNS
- TLS 1.3

## Project Objectives

- Analyze captured network packets.
- Identify DNS queries and responses.
- Examine source and destination IP addresses.
- Investigate TCP connection establishment.
- Inspect TLS handshake information and encryption.
- Identify TCP resets, retransmissions, and duplicate acknowledgments.
- Review network protocol distribution.

## Key Findings

| Investigation | Results |
|---|---|
| DNS | Successful query and response observed |
| IP Analysis | IPv6 connection over TCP port 443 identified |
| TCP | Three-way handshake observed |
| TLS | TLS 1.3 negotiated |
| Cipher Suite | TLS_AES_256_GCM_SHA384 |
| TCP Resets | 5 observed |
| Retransmissions | 1 spurious retransmission |
| Duplicate ACKs | 3 observed |
| Zero Window | No events identified |

## Skills Demonstrated

- Network traffic analysis
- Packet inspection
- DNS investigation
- TCP/IP analysis
- TLS encryption analysis
- Wireshark display filters
- Network troubleshooting
- Security event investigation

## Project Documentation

The full investigation, screenshots, and findings are available in the following reports:

- [PDF Report](report/Network%20Traffic%20Analysis%20Wireshark(1).pdf)
- [Word Report](report/Network%20Traffic%20Analysis%20Wireshark(1).docx)

## Conclusion

This project provided practical experience analyzing network traffic at the packet level and identifying network communication patterns and potentially unusual TCP behavior.

The findings did not establish malicious activity, demonstrating the importance of investigating network events in context before drawing security conclusions.

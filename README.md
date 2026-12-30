# Network Traffic Analysis Using Wireshark

## Project Overview

This project involved capturing and analyzing network traffic using Wireshark on macOS. The goal was to examine network communication, understand common protocols, and investigate TCP and TLS activity.

A total of **286 packets** were captured and analyzed to identify normal network behavior and investigate potentially unusual events.

## Project Objectives

- Capture and examine live network traffic.
- Identify DNS queries and responses.
- Analyze IP addresses and network communication.
- Examine TCP connections and the three-way handshake.
- Investigate TLS encryption and secure communication.
- Identify TCP resets, retransmissions, and duplicate acknowledgments.
- Review protocol distribution using Wireshark's Protocol Hierarchy.

## Tools and Technologies

- Wireshark
- macOS
- TCP/IP
- DNS
- TLS 1.3
- Network packet analysis

## Key Findings

| Investigation | Finding |
|---|---|
| Packet Capture | 286 packets analyzed |
| DNS | Successful DNS resolution observed |
| TCP | TCP three-way handshake identified |
| TLS | TLS 1.3 observed |
| Encryption | TLS_AES_256_GCM_SHA384 cipher suite identified |
| TCP Resets | 5 TCP reset packets observed |
| Retransmissions | 1 spurious retransmission classification observed |
| Duplicate ACKs | 3 duplicate acknowledgment packets observed |
| Zero Window | No zero-window events observed |

## Skills Demonstrated

- Network traffic analysis
- Packet inspection
- DNS troubleshooting
- TCP connection analysis
- TLS and encrypted traffic investigation
- Network protocol identification
- Technical documentation
- Security analysis and interpretation

## Project Documentation

The complete project report includes the investigation methodology, packet analysis, screenshots, and findings.

- **[View PDF Report](report/Network%20Traffic%20Analysis%20Wireshark.pdf)**
- **[View Word Report](report/Network%20Traffic%20Analysis%20Wireshark.docx)**

## Conclusion

This project provided practical experience analyzing network traffic and identifying how devices communicate across a network. The investigation demonstrated DNS resolution, TCP connection establishment, and encrypted TLS communication.

Although several TCP events were observed, they were not sufficient on their own to establish malicious activity. The findings were interpreted in context rather than automatically treating unusual network behavior as a security threat.

---

**Project Category:** Cybersecurity / Network Security  
**Primary Tool:** Wireshark

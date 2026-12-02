# Wireshark Network Traffic Analysis – Practical Report

## 1. Introduction

Wireshark is an open-source network protocol analyzer used to capture and inspect network traffic.

This project explores basic network communication through practical packet capture and protocol analysis.

## 2. Environment

- Operating System: Windows 11
- Tool: Wireshark
- Packet Capture Library: Npcap

## 3. Practical Work

### Experiment 1: DNS Analysis

Display Filter: `dns`

Purpose: To observe how domain names are resolved into IP addresses.

Observations:
- Captured DNS queries and responses.
- Identified A and AAAA records.
- Observed domain names such as www.google.com.
- Identified DNS port 53.

### Experiment 2: TCP Analysis

Display Filter: `tcp`

Purpose: To understand TCP communication.

Observations:
- Inspected TCP packets.
- Observed source and destination ports.
- Identified TCP flags such as SYN and ACK.
- Examined TCP sequence and acknowledgment numbers.

### Experiment 3: UDP Analysis

Display Filter: `udp`

Purpose: To understand UDP communication.

Observations:
- To be completed after practical packet capture.
- Record source and destination ports.
- Examine packet length and checksum.

## 4. Conclusion

This project provided practical exposure to network traffic analysis using Wireshark. It helped develop an understanding of DNS resolution, TCP communication, UDP communication and packet inspection.

## 5. Future Scope

- Explore HTTP and HTTPS traffic.
- Study network protocols in greater detail.
- Learn to identify unusual network traffic patterns.

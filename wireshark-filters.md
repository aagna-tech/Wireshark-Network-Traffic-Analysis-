# Wireshark Display Filters

| Filter | Purpose |
|---|---|
| dns | Display DNS traffic |
| tcp | Display TCP packets |
| udp | Display UDP packets |
| http | Display HTTP traffic |
| tls | Display TLS traffic |
| icmp | Display ICMP packets |
| ip | Display IPv4 packets |
| ipv6 | Display IPv6 packets |

## Frequently Used Filters

- `tcp.port == 443` – TCP traffic using port 443.
- `udp.port == 53` – UDP traffic using port 53.
- `ip.addr == 192.168.1.1` – Traffic involving a specified IPv4 address.

Note: These are Wireshark display filters, not capture filters.

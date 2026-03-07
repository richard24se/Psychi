# TCP IP Networking Fundamentals 🌐

> Fundamentos de networking: TCP/IP, DNS, HTTP.

---

## Modelo OSI vs TCP/IP

| OSI Layer | TCP/IP | Protocolo |
|-----------|--------|-----------|
| 7 Application | Application | HTTP, DNS, SMTP |
| 6 Presentation | | SSL/TLS |
| 5 Session | | |
| 4 Transport | Transport | TCP, UDP |
| 3 Network | Internet | IP, ICMP |
| 2 Data Link | Network Access | Ethernet, Wi-Fi |
| 1 Physical | | Cables, radio |

---

## TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | ✅ 3-way handshake | ❌ Connectionless |
| Reliability | ✅ Guaranteed delivery | ❌ Best effort |
| Ordering | ✅ In order | ❌ No ordering |
| Speed | Slower | Faster |
| Use case | HTTP, SSH, DB | DNS, video, gaming |

---

## DNS

```bash
# Lookup
nslookup example.com
dig example.com A
dig example.com MX

# Record types
# A    → IPv4
# AAAA → IPv6
# CNAME → Alias
# MX   → Mail
# TXT  → Verification
# NS   → Name server
```

---

## HTTP/2 vs HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---------|----------|--------|--------|
| Multiplexing | ❌ | ✅ | ✅ |
| Header compression | ❌ | HPACK | QPACK |
| Transport | TCP | TCP | QUIC (UDP) |
| Head-of-line blocking | ✅ | Stream level | ❌ |

---

## Conceptos Relacionados

- [[Network Security]] - Network security
- [[Load Balancing Patterns]] - Load balancing
- [[Nginx Configuration]] - Nginx

---

*"Everything is a packet."*

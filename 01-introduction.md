# Networking — Introduction

## What is a Computer Network?

A **computer network** is a system of interconnected devices that can share data and resources. From two computers connected by a cable to the billions of devices on the internet — all follow the same fundamental principles.

---

## Why Networking Matters for DevOps

As a DevOps engineer, you need networking to:
- Configure servers to talk to each other
- Debug connectivity issues between services
- Set up load balancers and reverse proxies
- Configure firewalls and security groups
- Understand cloud VPCs (Virtual Private Clouds)
- Troubleshoot latency and packet loss

---

## Key Concepts

| Term | Meaning |
|------|---------|
| **IP Address** | Unique numerical identifier for a device on a network |
| **MAC Address** | Hardware address burned into a network interface card |
| **Port** | Logical channel number (0-65535) for a specific service |
| **Protocol** | Rules that define how data is sent and received |
| **Packet** | Small unit of data transmitted over a network |
| **Bandwidth** | Maximum data transfer capacity (Mbps, Gbps) |
| **Latency** | Delay between sending and receiving data (ms) |
| **Throughput** | Actual data transfer rate achieved |
| **Firewall** | System that filters network traffic by rules |
| **Router** | Forwards packets between different networks |
| **Switch** | Connects devices within the same network (Layer 2) |
| **Gateway** | Router that connects your network to another (internet) |

---

## Network Types

| Type | Range | Example |
|------|-------|---------|
| **PAN** (Personal Area Network) | ~10m | Bluetooth devices |
| **LAN** (Local Area Network) | Building | Your home WiFi |
| **MAN** (Metropolitan Area Network) | City | City-wide ISP network |
| **WAN** (Wide Area Network) | Countries | The Internet |
| **VPN** (Virtual Private Network) | Logical | Secure tunnel over internet |

---

## IP Address Types

**Private IP addresses** (not routable on the internet):
```
10.0.0.0    – 10.255.255.255     (Class A — /8)
172.16.0.0  – 172.31.255.255    (Class B — /12)
192.168.0.0 – 192.168.255.255   (Class C — /16)
```

**Special addresses:**
```
127.0.0.1 (localhost)     — loopback, your own machine
0.0.0.0                   — all interfaces / no specific address
255.255.255.255           — broadcast on local network
```

**IPv4 vs IPv6:**
```
IPv4 example: 192.168.1.100       (32-bit, ~4 billion addresses)
IPv6 example: 2001:db8::1         (128-bit, virtually unlimited)
```

---

## TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Guaranteed delivery, in order | Best-effort, may drop |
| Speed | Slower | Faster |
| Error checking | Yes — retransmit if lost | Minimal |
| Use cases | Web, SSH, FTP, email | DNS, video streaming, gaming |

**TCP 3-way handshake:**
```
Client ──── SYN ────► Server
Client ◄─ SYN-ACK ─── Server
Client ──── ACK ────► Server
(Connection established)
```

---

## Common Ports

| Port | Protocol | Service |
|------|---------|---------|
| 20, 21 | TCP | FTP |
| 22 | TCP | SSH |
| 23 | TCP | Telnet (insecure) |
| 25 | TCP | SMTP (email sending) |
| 53 | TCP/UDP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 (email) |
| 143 | TCP | IMAP (email) |
| 443 | TCP | HTTPS |
| 465 | TCP | SMTP over SSL |
| 587 | TCP | SMTP (submission) |
| 993 | TCP | IMAPS |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP (Windows Remote Desktop) |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | HTTP alternate |
| 9200 | TCP | Elasticsearch |
| 27017 | TCP | MongoDB |

---

## Network Communication Flow

When you type `https://google.com`:

1. **DNS Lookup** — translate `google.com` → IP address
2. **TCP Handshake** — establish connection to IP on port 443
3. **TLS Handshake** — negotiate encryption
4. **HTTP Request** — send `GET / HTTP/1.1`
5. **HTTP Response** — receive HTML from server
6. **Render** — browser displays the page
7. **Connection close** (or keep-alive for more requests)

---

## Key Takeaways

> - A network is devices communicating via agreed protocols
> - IP addresses identify devices; ports identify services
> - Private IPs (10.x, 172.16-31.x, 192.168.x) are not internet-routable
> - TCP = reliable, ordered; UDP = fast, best-effort
> - Port 22 = SSH, 80 = HTTP, 443 = HTTPS — memorize these

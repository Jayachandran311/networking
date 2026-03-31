# Networking — OSI Model

## What is the OSI Model?

The **OSI (Open Systems Interconnection)** model is a conceptual framework that standardizes how different network systems communicate. It divides network communication into **7 layers**, each with a specific job.

> Created by ISO in 1984. Used to understand, design, and troubleshoot networks.

---

## The 7 Layers

```
┌─────────────────────────────────────────────────────┐
│  7 - Application Layer   │ HTTP, FTP, DNS, SMTP     │
├──────────────────────────┼──────────────────────────┤
│  6 - Presentation Layer  │ SSL/TLS, JPEG, ASCII     │
├──────────────────────────┼──────────────────────────┤
│  5 - Session Layer       │ Sockets, RPC, NetBIOS    │
├──────────────────────────┼──────────────────────────┤
│  4 - Transport Layer     │ TCP, UDP                 │
├──────────────────────────┼──────────────────────────┤
│  3 - Network Layer       │ IP, ICMP, Routing        │
├──────────────────────────┼──────────────────────────┤
│  2 - Data Link Layer     │ Ethernet, MAC, WiFi      │
├──────────────────────────┼──────────────────────────┤
│  1 - Physical Layer      │ Cables, Fiber, Radio     │
└─────────────────────────────────────────────────────┘
```

**Mnemonic (top to bottom):** "**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing"

---

## Layer 1 — Physical

**Job:** Transmit raw bits (0s and 1s) over physical medium.

- Electrical signals (copper cable)
- Light pulses (fiber optic)
- Radio waves (WiFi, cellular)

**Devices:** Cables, hubs, repeaters, network cards (NIC)

**Units:** Bits

**Examples:** Cat5e/Cat6 cable, fiber optic, WiFi 802.11

---

## Layer 2 — Data Link

**Job:** Transfer data between directly connected nodes. Handles MAC addressing and error detection within a local segment.

- Splits data into **frames**
- Uses **MAC addresses** (48-bit hardware address)
- Error detection (not correction)
- Flow control within a LAN

**Devices:** Switches, wireless access points, NICs

**Units:** Frames

**Sub-layers:**
- **MAC** (Media Access Control) — physical addressing
- **LLC** (Logical Link Control) — error detection, flow control

**Examples:** Ethernet (IEEE 802.3), WiFi (IEEE 802.11), ARP

```
MAC address example: 00:1A:2B:3C:4D:5E
(6 bytes: first 3 = manufacturer OUI, last 3 = device ID)
```

---

## Layer 3 — Network

**Job:** Route packets between different networks. Logical addressing.

- Uses **IP addresses** (logical, not physical)
- **Routing** — finding the best path across multiple networks
- **Fragmentation** — breaking large packets for different networks

**Devices:** Routers, Layer 3 switches, firewalls

**Units:** Packets

**Protocols:** IPv4, IPv6, ICMP (ping), OSPF, BGP, EIGRP

**Key concept:** A router connects multiple networks at Layer 3.

---

## Layer 4 — Transport

**Job:** End-to-end communication, multiplexing via ports, and reliability control.

- **Segmentation** — split data into segments
- **Port numbers** — identify source and destination applications
- **Flow control** — control data rate
- **Error recovery** (TCP only)

**Units:** Segments (TCP) / Datagrams (UDP)

**Protocols:** TCP (reliable), UDP (fast/unreliable)

| Feature | TCP | UDP |
|---------|-----|-----|
| Full form | Transmission Control Protocol | User Datagram Protocol |
| Connection | Yes (3-way handshake) | No |
| Reliability | Guaranteed, ordered | Best-effort |
| Examples | HTTP, SSH, FTP | DNS, VoIP, gaming |

---

## Layer 5 — Session

**Job:** Establish, manage, and terminate sessions (dialogues) between applications.

- Session creation, maintenance, termination
- Dialog control (who transmits when)
- Synchronization (checkpoints for large transfers)

**Protocols:** RPC (Remote Procedure Call), NetBIOS, PPTP

**In practice:** Often handled by the application itself; less distinct in modern systems.

---

## Layer 6 — Presentation

**Job:** Data translation, encryption, and compression.

- **Encoding/decoding** — ASCII, Unicode, EBCDIC
- **Encryption/decryption** — SSL/TLS
- **Compression** — gzip, JPEG, MPEG

**In practice:** Usually part of the application layer in TCP/IP.

**Examples:** SSL/TLS, JPEG, PNG, MPEG, ASCII, UTF-8

---

## Layer 7 — Application

**Job:** Interface between network and user applications. Provides network services to applications.

- Closest layer to the end user
- Applications use protocols here to communicate

**Protocols:** HTTP, HTTPS, FTP, SSH, DNS, SMTP, IMAP, POP3, DHCP, SNMP

---

## Data Encapsulation and Decapsulation

As data travels **down** the sender's layers, each layer adds a **header** (and sometimes trailer):

```
┌─────────────────────────────────────────────────┐
│ Application │         Data                      │  Layer 7
├─────────────┴───────────────────────────────────┤
│ Presentation│         Data                      │  Layer 6
├─────────────┴───────────────────────────────────┤
│ Session     │         Data                      │  Layer 5
├────────┬────┴───────────────────────────────────┤
│TCP hdr │             Data (Segment)             │  Layer 4
├──────┬─┴───────────────────────────────────────┤
│IP hdr│              Data (Packet)               │  Layer 3
├────┬─┴─────────────────────────────────────────┤
│MAC │               Data (Frame)           │FCS  │  Layer 2
├────┴───────────────────────────────────────────┤
│              Bits (1010110101...)               │  Layer 1
└─────────────────────────────────────────────────┘
```

The receiver **decapsulates** (removes headers) as data moves up the layers.

---

## Troubleshooting by Layer

When diagnosing network issues, work from Layer 1 up:

| Layer | Check | Tool |
|-------|-------|------|
| 1 Physical | Is the cable plugged in? LED lit? | Visual, `ethtool` |
| 2 Data Link | MAC address reachable? ARP working? | `arp -n`, `ip neigh` |
| 3 Network | Can you ping the IP? Route exists? | `ping`, `ip route` |
| 4 Transport | Is the port open? Firewall blocking? | `ss`, `nc`, `telnet` |
| 7 Application | Is the service running? Config correct? | `curl`, app logs |

```bash
# Layer 1-2: interface up?
ip link show eth0

# Layer 3: can reach gateway?
ping 192.168.1.1

# Layer 3: routing correct?
ip route

# Layer 4: port open?
ss -tuln | grep :80
nc -zv google.com 443    # test if port 443 is reachable

# Layer 7: HTTP response
curl -I https://google.com
```

---

## OSI vs TCP/IP Model

The **TCP/IP model** (the one actually used on the internet) has 4 layers that map to OSI:

| TCP/IP Layer | OSI Layers |
|-------------|-----------|
| Application | 5 + 6 + 7 (Session, Presentation, Application) |
| Transport | 4 (Transport) |
| Internet | 3 (Network) |
| Network Access | 1 + 2 (Physical + Data Link) |

---

## Key Takeaways

> - OSI = conceptual model; TCP/IP = what's actually used
> - Layer 1 = bits/cables, Layer 2 = MAC/frames, Layer 3 = IP/packets, Layer 4 = TCP/UDP/ports
> - Troubleshoot bottom-up: start with physical connectivity, then IP, then ports
> - "All People Seem To Need Data Processing" to remember layers 7→1
> - A switch operates at Layer 2 (MAC); a router at Layer 3 (IP)

# Networking — IP Addressing & Subnetting

## IPv4 Address Structure

An IPv4 address is **32 bits** (4 bytes), written as 4 decimal octets separated by dots:

```
192  .  168  .  1   .  100
 │       │      │       │
 8 bits  8 bits  8 bits  8 bits
 (0-255) (0-255) (0-255) (0-255)

Binary: 11000000.10101000.00000001.01100100
```

Total possible addresses: 2^32 = **4,294,967,296** (~4.3 billion)

---

## Classes (Legacy, but good to know)

| Class | Range | Default Subnet Mask | Use |
|-------|-------|--------------------|----|
| A | 1.0.0.0 – 126.255.255.255 | /8 (255.0.0.0) | Large networks |
| B | 128.0.0.0 – 191.255.255.255 | /16 (255.255.0.0) | Medium networks |
| C | 192.0.0.0 – 223.255.255.255 | /24 (255.255.255.0) | Small networks |
| D | 224.0.0.0 – 239.255.255.255 | — | Multicast |
| E | 240.0.0.0 – 255.255.255.255 | — | Research |

> Class-based addressing is largely replaced by **CIDR** in modern networks.

---

## Private IP Ranges (RFC 1918)

Not routable on the public internet — used in LANs, data centers, cloud VPCs:

| Range | CIDR | Addresses | Use |
|-------|------|-----------|-----|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | 16,777,216 | Large organizations |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | 1,048,576 | Medium networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65,536 | Home / small office |

---

## Subnet Mask

The subnet mask defines which portion of an IP address is the **network** and which is the **host**.

```
IP:       192.168.1.100     = 11000000.10101000.00000001.01100100
Mask:     255.255.255.0     = 11111111.11111111.11111111.00000000
                                └── 24 ones = network ──┘└─ host ─┘

Network:  192.168.1.0   (bits where mask = 1)
Host:     .100          (bits where mask = 0)
```

---

## CIDR Notation

**CIDR** (Classless Inter-Domain Routing) writes subnet mask as `/prefix-length`:

```
192.168.1.0/24  ← /24 means first 24 bits are network portion
10.0.0.0/8      ← /8  means first 8 bits are network
172.16.0.0/12
```

### CIDR Quick Reference

| CIDR | Subnet Mask | Hosts | Common Use |
|------|------------|-------|-----------|
| /8 | 255.0.0.0 | 16,777,214 | Class A |
| /16 | 255.255.0.0 | 65,534 | Class B |
| /24 | 255.255.255.0 | 254 | Class C (home/small office) |
| /25 | 255.255.255.128 | 126 | Split /24 in half |
| /26 | 255.255.255.192 | 62 | Quarter of /24 |
| /27 | 255.255.255.224 | 30 | |
| /28 | 255.255.255.240 | 14 | Cloud subnets |
| /29 | 255.255.255.248 | 6 | Point-to-point links |
| /30 | 255.255.255.252 | 2 | Router-to-router links |
| /31 | 255.255.255.254 | 0* | Point-to-point (RFC 3021) |
| /32 | 255.255.255.255 | 1 | Single host |

*2 hosts but no broadcast/network addresses

---

## Subnetting

**Subnetting** = dividing a network into smaller sub-networks.

### Formula:
- **Number of hosts** = 2^(32 - prefix) - 2  (subtract network and broadcast)
- **Network address** = IP AND subnet mask
- **Broadcast address** = network address with all host bits set to 1
- **First usable host** = network address + 1
- **Last usable host** = broadcast address - 1

### Example: `192.168.1.0/24`

```
Network address:  192.168.1.0
Subnet mask:      255.255.255.0   (/24)
First host:       192.168.1.1
Last host:        192.168.1.254
Broadcast:        192.168.1.255
Total hosts:      254  (2^8 - 2)
```

### Example: `10.0.0.0/27`

```
Network:          10.0.0.0
Subnet mask:      255.255.255.224   (/27 = 11111111.11111111.11111111.11100000)
Host bits:        5  → 2^5 = 32 addresses, 30 usable
First host:       10.0.0.1
Last host:        10.0.0.30
Broadcast:        10.0.0.31
```

---

## Subnetting a Network

**Divide** `192.168.1.0/24` into **4 equal subnets**:

Each subnet needs: 256 / 4 = 64 addresses → /26

| Subnet | Network | First Host | Last Host | Broadcast |
|--------|---------|-----------|----------|-----------|
| 1 | 192.168.1.0/26 | .1 | .62 | .63 |
| 2 | 192.168.1.64/26 | .65 | .126 | .127 |
| 3 | 192.168.1.128/26 | .129 | .190 | .191 |
| 4 | 192.168.1.192/26 | .193 | .254 | .255 |

---

## Useful Commands

```bash
# Show network interfaces and IPs
ip addr
ip addr show eth0

# Show routing table
ip route
ip route | grep default    # default gateway

# Check if IP is in your subnet
ipcalc 192.168.1.0/24      # (install ipcalc)
ipcalc 10.0.0.50/27

# Calculate subnets
ipcalc -n 192.168.1.100/24  # network address
ipcalc -b 192.168.1.100/24  # broadcast address
ipcalc 10.0.0.0 255.255.255.0  # full info

# ARP table (IP to MAC mapping)
arp -n
ip neigh

# DHCP lease info (if using DHCP)
cat /var/lib/dhcp/dhclient.leases
```

---

## Cloud Networking (AWS/GCP/Azure)

In cloud environments, subnetting is used to create VPCs:

```
Example AWS VPC: 10.0.0.0/16  (65,534 IPs)

├── Public subnet:   10.0.1.0/24   (254 IPs, has internet gateway)
├── Public subnet:   10.0.2.0/24   (254 IPs, different AZ)
├── Private subnet:  10.0.10.0/24  (254 IPs, no direct internet)
├── Private subnet:  10.0.11.0/24  (254 IPs, different AZ)
└── Database subnet: 10.0.20.0/24  (254 IPs, isolated)
```

---

## Key Takeaways

> - IPv4 = 32-bit address in 4 octets (0-255 each)
> - CIDR `/24` = 254 usable hosts; `/16` = 65,534 hosts; `/8` = 16+ million
> - Private ranges: 10.x.x.x, 172.16-31.x.x, 192.168.x.x
> - Network address = first IP in subnet; Broadcast = last IP
> - Usable hosts = 2^(host bits) - 2
> - `ipcalc 192.168.1.0/24` is your best friend for quick calculations

# Networking — DNS (Domain Name System)

## What is DNS?

**DNS** translates human-readable domain names into IP addresses (and vice versa).

```
You type:   google.com         Browser asks DNS       Gets back: 142.250.180.78
            ↓                  ─────────────────►     Browser connects to that IP
            Friendly name                             ↑
                                                      IP address
```

Without DNS, you'd have to memorize `142.250.180.78` instead of `google.com`.

---

## DNS Hierarchy

```
.                          ← Root (.)
├── com                    ← Top-Level Domain (TLD)
│   ├── google.com         ← Second-Level Domain
│   │   ├── www.google.com  ← Subdomain
│   │   └── mail.google.com ← Subdomain
│   └── amazon.com
├── org
│   └── wikipedia.org
└── in
    └── gov.in
```

**Levels:**
1. **Root** (`.`) — 13 root server clusters worldwide
2. **TLD** (`.com`, `.org`, `.net`, `.in`, `.io`) — managed by IANA
3. **Second-level domain** (`google`, `amazon`) — registered by organizations
4. **Subdomains** (`www`, `api`, `mail`) — configured by the domain owner

---

## DNS Resolution Process

When you type `www.google.com`:

```
1. Browser cache → /etc/hosts → LOCAL DNS Resolver
2. If not cached → Recurse to Root Server (.)
3. Root Server → "Ask .com TLD servers"
4. .com TLD Server → "Ask Google's nameservers (ns1.google.com)"
5. Google's NS → "www.google.com = 142.250.180.78"
6. DNS Resolver caches result (TTL)
7. Browser connects to 142.250.180.78
```

---

## DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | Domain → IPv4 address | `google.com → 142.250.180.78` |
| **AAAA** | Domain → IPv6 address | `google.com → 2404:6800:4009::200e` |
| **CNAME** | Alias for another domain | `www → google.com` |
| **MX** | Mail server for domain | `mail handled by smtp.google.com` |
| **NS** | Nameservers for domain | `ns1.google.com, ns2.google.com` |
| **TXT** | Text data (SPF, DMARC, verification) | `v=spf1 include:...` |
| **PTR** | Reverse DNS (IP → domain) | `8.8.8.8 → dns.google` |
| **SOA** | Start of Authority (zone info) | Serial number, refresh TTL |
| **SRV** | Service location | `_http._tcp.example.com → server:port` |
| **CAA** | Certificate Authority Authorization | Which CAs can issue SSL certs |

---

## DNS Commands

### `dig` — Detailed DNS Query

```bash
dig google.com                    # A record (default)
dig google.com A                  # explicitly A record
dig google.com AAAA               # IPv6 address
dig google.com MX                 # mail servers
dig google.com NS                 # nameservers
dig google.com TXT                # text records
dig google.com ANY                # all records

dig +short google.com             # just the answer (IP only)
dig +short google.com MX          # MX records concisely

# Query specific DNS server
dig @8.8.8.8 google.com          # use Google's DNS
dig @1.1.1.1 google.com          # use Cloudflare's DNS
dig @192.168.1.1 google.com      # use local router

# Reverse DNS lookup
dig -x 8.8.8.8                   # what domain is 8.8.8.8?
dig -x 142.250.180.78

# Trace full resolution path
dig +trace google.com

# Short form
dig +short google.com
```

### `nslookup`

```bash
nslookup google.com               # basic lookup
nslookup google.com 8.8.8.8      # use specific DNS server
nslookup -type=MX gmail.com      # MX records
nslookup -type=NS google.com     # nameservers
nslookup 8.8.8.8                 # reverse lookup
```

### `host`

```bash
host google.com                   # quick lookup
host -t MX gmail.com             # MX records
host -t NS google.com            # nameservers
host 8.8.8.8                     # reverse lookup
```

---

## DNS Configuration Files

### `/etc/resolv.conf` — DNS Servers

```bash
cat /etc/resolv.conf

# Example:
# nameserver 8.8.8.8         ← primary DNS server
# nameserver 8.8.4.4         ← secondary DNS server
# search example.com          ← append this domain when no FQDN
# domain example.com
```

### `/etc/hosts` — Local DNS Override

```bash
cat /etc/hosts

# Example:
127.0.0.1   localhost
192.168.1.10  webserver web01
192.168.1.20  database db01

# With /etc/hosts, these hostnames work locally without DNS
ping webserver   # resolves to 192.168.1.10
```

`/etc/hosts` is checked **before** DNS (depending on `/etc/nsswitch.conf`).

### `/etc/nsswitch.conf` — Resolution Order

```bash
cat /etc/nsswitch.conf | grep hosts
# hosts: files dns    ← files (/etc/hosts) checked first, then DNS
```

---

## Common DNS Servers

| DNS Server | IP | Provider |
|-----------|-----|---------|
| `8.8.8.8` | GoogleDNS primary | Google |
| `8.8.4.4` | GoogleDNS secondary | Google |
| `1.1.1.1` | Cloudflare primary | Cloudflare (fastest) |
| `1.0.0.1` | Cloudflare secondary | Cloudflare |
| `9.9.9.9` | Quad9 primary | Quad9 (security-focused) |
| `208.67.222.222` | OpenDNS | Cisco |

---

## TTL (Time To Live)

TTL is how long (in seconds) a DNS response can be cached:

```bash
dig +cd google.com | grep "IN A"
# google.com.  300  IN  A  142.250.180.78
#              ^^^
#              TTL = 300 seconds = 5 minutes

# Low TTL (60s) = changes propagate quickly, more DNS queries
# High TTL (86400 = 1 day) = less queries, changes are slow to propagate
```

**When changing DNS records:** lower TTL first (e.g., to 60s), wait for old TTL to expire, make the change, then raise TTL back to normal.

---

## Troubleshooting DNS

```bash
# Check if DNS works at all
dig @8.8.8.8 google.com    # bypass local DNS, use Google directly

# Check your configured DNS servers
cat /etc/resolv.conf
systemd-resolve --status | grep "DNS Servers"

# Flush DNS cache
systemd-resolve --flush-caches        # systemd
sudo systemctl restart nscd            # if using nscd
sudo rndc flush                        # if using BIND

# Test specific hostname resolution
getent hosts google.com               # uses /etc/hosts + DNS
host google.com

# Check /etc/hosts overrides
getent hosts myserver                  # check local resolution
```

---

## Key Takeaways

> - DNS = phone book for the internet: name → IP address
> - A record = IPv4; AAAA = IPv6; CNAME = alias; MX = mail; NS = nameservers
> - `dig +short domain.com` is the quickest lookup command
> - `/etc/hosts` is checked before DNS — useful for local development
> - TTL controls caching — lower before making DNS changes
> - `dig +trace domain.com` shows the full resolution chain step by step

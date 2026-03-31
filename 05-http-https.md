# Networking — HTTP & HTTPS

## What is HTTP?

**HTTP** (HyperText Transfer Protocol) is the foundation of data communication on the web. It defines how clients (browsers) request resources and how servers respond.

- **Stateless** — each request is independent; server retains no info about past requests
- **Text-based** — requests and responses are human-readable text
- **Request-Response** model
- Default port: **80**

**HTTPS** = HTTP + TLS encryption. Default port: **443**

---

## HTTP Request Structure

```
GET /api/users?role=admin HTTP/1.1
Host: api.example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer eyJhbGci...
Content-Type: application/json

{"key": "value"}
```

Components:
1. **Request line**: `METHOD /path HTTP/version`
2. **Headers**: key-value metadata
3. **Empty line**: separates headers from body
4. **Body** (optional): for POST/PUT requests

---

## HTTP Methods

| Method | Purpose | Has Body | Idempotent |
|--------|---------|----------|-----------|
| `GET` | Retrieve a resource | No | Yes |
| `POST` | Create a new resource | Yes | No |
| `PUT` | Replace entire resource | Yes | Yes |
| `PATCH` | Partially update resource | Yes | No |
| `DELETE` | Delete a resource | No | Yes |
| `HEAD` | Get headers only (no body) | No | Yes |
| `OPTIONS` | List allowed methods | No | Yes |

---

## HTTP Response Structure

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 47
Cache-Control: max-age=3600
Date: Mon, 31 Mar 2025 10:00:00 GMT

{"status": "ok", "message": "Hello, World!"}
```

---

## HTTP Status Codes

### 2xx — Success

| Code | Meaning |
|------|---------|
| `200 OK` | Request succeeded |
| `201 Created` | Resource was created (POST) |
| `204 No Content` | Success but no response body |
| `206 Partial Content` | Partial range response |

### 3xx — Redirection

| Code | Meaning |
|------|---------|
| `301 Moved Permanently` | URL changed permanently |
| `302 Found` | Temporary redirect |
| `304 Not Modified` | Cached version still valid |
| `307 Temporary Redirect` | Redirect, keep HTTP method |
| `308 Permanent Redirect` | Redirect, keep HTTP method, permanent |

### 4xx — Client Errors

| Code | Meaning |
|------|---------|
| `400 Bad Request` | Malformed request |
| `401 Unauthorized` | Authentication required |
| `403 Forbidden` | Authenticated but not authorized |
| `404 Not Found` | Resource doesn't exist |
| `405 Method Not Allowed` | HTTP method not supported |
| `408 Request Timeout` | Client too slow |
| `409 Conflict` | State conflict (e.g., duplicate) |
| `422 Unprocessable Entity` | Validation error (often in APIs) |
| `429 Too Many Requests` | Rate limited |

### 5xx — Server Errors

| Code | Meaning |
|------|---------|
| `500 Internal Server Error` | Generic server error |
| `501 Not Implemented` | Method not supported by server |
| `502 Bad Gateway` | Upstream server error (load balancer) |
| `503 Service Unavailable` | Server overloaded / maintenance |
| `504 Gateway Timeout` | Upstream server didn't respond in time |

---

## HTTP Headers

### Request Headers

| Header | Purpose | Example |
|--------|---------|---------|
| `Host` | Target hostname | `api.example.com` |
| `User-Agent` | Client info | `Mozilla/5.0` |
| `Accept` | Accepted response types | `application/json` |
| `Content-Type` | Body format | `application/json` |
| `Authorization` | Auth credentials | `Bearer <token>` |
| `Cookie` | Session cookies | `session=abc123` |
| `Cache-Control` | Caching instructions | `no-cache` |

### Response Headers

| Header | Purpose | Example |
|--------|---------|---------|
| `Content-Type` | Body format | `application/json` |
| `Content-Length` | Body size in bytes | `1234` |
| `Cache-Control` | Caching policy | `max-age=3600` |
| `Set-Cookie` | Set a cookie | `session=abc; HttpOnly` |
| `Location` | Redirect URL (3xx) | `https://new.example.com` |
| `X-RateLimit-Remaining` | Rate limit info | `45` |
| `CORS headers` | Cross-origin policy | `Access-Control-Allow-Origin: *` |

---

## HTTPS and TLS

**TLS** (Transport Layer Security) encrypts HTTP traffic:
- Prevents eavesdropping (confidentiality)
- Prevents tampering (integrity)
- Verifies server identity (authentication via certificates)

### TLS Handshake (simplified)

```
1. Client → Server:  "Hello, I support TLS 1.3, here are my cipher suites"
2. Server → Client:  "Hello, I'll use TLS 1.3 + AES-256, here's my certificate"
3. Client:           Verifies certificate against trusted CAs
4. Client → Server:  "Here's an encrypted session key" (using server's public key)
5. Both:             Derive session keys, start encrypted communication
```

### SSL Certificates

```bash
# View certificate info
openssl s_client -connect google.com:443 -servername google.com

# Check certificate expiry
echo | openssl s_client -connect google.com:443 2>/dev/null | \
    openssl x509 -noout -dates

# Check cert from PEM file
openssl x509 -in cert.pem -text -noout
openssl x509 -in cert.pem -noout -dates
openssl x509 -in cert.pem -noout -subject -issuer
```

---

## HTTP Versions

| Version | Year | Key Features |
|---------|------|-------------|
| HTTP/1.0 | 1996 | New connection per request |
| HTTP/1.1 | 1997 | Persistent connections, pipelining |
| HTTP/2 | 2015 | Multiplexing, binary, header compression, server push |
| HTTP/3 | 2022 | QUIC (UDP-based), faster connection, better mobile |

---

## Testing HTTP with `curl`

```bash
# Basic GET
curl https://api.github.com

# Show response headers
curl -I https://google.com           # HEAD request (headers only)
curl -i https://google.com           # headers + body

# POST with JSON
curl -X POST https://api.example.com/users \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer $TOKEN" \
    -d '{"name": "Alice", "email": "alice@example.com"}'

# PUT
curl -X PUT https://api.example.com/users/123 \
    -H "Content-Type: application/json" \
    -d '{"name": "Alice Updated"}'

# DELETE
curl -X DELETE https://api.example.com/users/123 \
    -H "Authorization: Bearer $TOKEN"

# Follow redirects
curl -L https://bit.ly/shortlink

# Show timing
curl -w "\n\nTime: %{time_total}s\nCode: %{http_code}\n" -s -o /dev/null https://google.com

# Test with cookies
curl -c cookies.txt https://example.com/login
curl -b cookies.txt https://example.com/profile

# Ignore SSL errors (not for production!)
curl -k https://self-signed.example.com
```

---

## Reverse Proxy

A **reverse proxy** sits in front of web servers and forwards client requests:

```
Client → [Nginx/HAProxy reverse proxy] → [Backend servers]

Benefits:
- SSL termination (handle HTTPS, forward HTTP)
- Load balancing
- Caching
- Rate limiting
- Single entry point (security)
```

Common reverse proxies: **Nginx**, **HAProxy**, **Traefik**, **Caddy**, **AWS ALB**

---

## Key Takeaways

> - HTTP = request/response protocol; stateless; port 80
> - HTTPS = HTTP + TLS encryption; port 443; always use in production
> - GET retrieves, POST creates, PUT replaces, PATCH updates, DELETE removes
> - 2xx = success, 3xx = redirect, 4xx = client error, 5xx = server error
> - `curl -I` to see headers; `curl -v` for verbose including TLS handshake
> - TLS certificates have expiry dates — monitor them

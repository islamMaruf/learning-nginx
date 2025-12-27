# HTTPS & HTTP/2: SSL/TLS, Certificates, and Protocol Optimization

## 1. Concept Overview

### Why HTTPS Matters

**HTTPS** (HTTP Secure) encrypts all communication between browser and server using **TLS** (Transport Layer Security), preventing eavesdropping, tampering, and impersonation.

**The Security Problem**:

```
HTTP (Unencrypted):

User → WiFi → ISP → Internet → Server
  ↓       ↓      ↓       ↓         ↓
Login credentials visible to anyone
Credit card numbers readable
Session cookies stealable
Content modifiable in transit

Example Attack:
  Coffee Shop WiFi:
    User logs in: username=alice&password=secret123
    Attacker sees: All credentials in plain text
    Result: Account compromised

HTTPS (Encrypted):

User → WiFi → ISP → Internet → Server
  ↓       ↓      ↓       ↓         ↓
Encrypted gibberish at every hop
Only sender and receiver can decrypt

Same Attack with HTTPS:
  Coffee Shop WiFi:
    User logs in: [encrypted blob]
    Attacker sees: Meaningless encrypted data
    Result: User protected
```

**Why Browsers Require HTTPS**:

```
Modern Browser Features (Require HTTPS):
  ✓ Geolocation API
  ✓ Camera/microphone access
  ✓ Service Workers (PWA)
  ✓ HTTP/2 protocol
  ✓ Payment APIs
  ✗ All blocked on HTTP

Search Engine Impact:
  HTTPS site: Ranking boost
  HTTP site: "Not Secure" warning
  Result: Users avoid HTTP sites

Google Chrome (since 2018):
  HTTP site: Large "Not Secure" warning
  User impact: Trust loss, abandonment
```

### HTTP/2 Benefits

**HTTP/2** is a major protocol upgrade offering multiplexing, header compression, and server push.

```
HTTP/1.1 Problems:

Request 1: GET /index.html
  Wait for response...
  ↓
Response 1: [HTML content]

Request 2: GET /style.css
  Wait for response...
  ↓
Response 2: [CSS content]

Request 3: GET /script.js
  Wait for response...
  ↓
Response 3: [JS content]

Total time: 300 ms (100 ms × 3 round trips)

HTTP/2 Solution (Multiplexing):

All requests sent simultaneously:
  Request 1: GET /index.html
  Request 2: GET /style.css
  Request 3: GET /script.js
    ↓
All responses received simultaneously:
  Response 1: [HTML content]
  Response 2: [CSS content]
  Response 3: [JS content]

Total time: 100 ms (1 round trip)
Improvement: 3x faster!
```

---

## 2. Core Theory

### TLS Handshake Process

**How HTTPS Connection Establishes**:

```
Step 1: Client Hello
  Browser → Server:
    "I support TLS 1.3, 1.2"
    "I support these cipher suites: [list]"
    Random data (for key generation)

Step 2: Server Hello
  Server → Browser:
    "Let's use TLS 1.3"
    "Let's use cipher: TLS_AES_256_GCM_SHA384"
    Server certificate (public key)
    Random data

Step 3: Certificate Verification
  Browser checks:
    ✓ Certificate signed by trusted CA
    ✓ Domain name matches
    ✓ Certificate not expired
    ✓ Certificate not revoked

Step 4: Key Exchange
  Browser generates: Pre-master secret
  Encrypts with: Server's public key
  Sends to server
  
  Both derive: Symmetric encryption key
    (using random data from steps 1-2)

Step 5: Encrypted Communication
  All further traffic: Encrypted with symmetric key
  Performance: Fast (symmetric encryption)
  Security: Strong (keys never transmitted)

Total time: ~100-200 ms (one extra round trip)
```

**TLS 1.3 Improvement**:

```
TLS 1.2: 2 round trips (200 ms)
  1. Client Hello → Server Hello
  2. Key Exchange → Finished

TLS 1.3: 1 round trip (100 ms)
  1. Client Hello (with key share) → 
     Server Hello (encrypted immediately)

Speed improvement: 2x faster handshake
Security improvement: Better algorithms
```

### Certificate Authority Chain

**Trust Chain**:

```
Root CA (Certificate Authority):
  Example: DigiCert Root CA
  Self-signed: Trusted by browsers
  Validity: 20-30 years
  Security: Offline, highly protected
  
  ↓ Signs

Intermediate CA:
  Example: DigiCert TLS RSA SHA256
  Signed by: Root CA
  Validity: 5-10 years
  Purpose: Daily certificate issuance
  
  ↓ Signs

Your Certificate:
  Domain: example.com
  Signed by: Intermediate CA
  Validity: 90 days (Let's Encrypt)
  Public key: [your public key]

Browser Verification:
  1. Check: example.com certificate
  2. Verify: Signed by Intermediate CA
  3. Check: Intermediate CA certificate
  4. Verify: Signed by Root CA
  5. Check: Root CA in browser's trust store
  6. Result: ✓ Certificate valid
```

### Cipher Suites

**What is a Cipher Suite?**

```
Cipher Suite Name:
  TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384

Breaking it down:
  TLS: Protocol
  ECDHE: Key exchange algorithm
    (Elliptic Curve Diffie-Hellman Ephemeral)
  RSA: Authentication algorithm
  AES_256_GCM: Encryption algorithm
    (Advanced Encryption Standard, 256-bit, Galois/Counter Mode)
  SHA384: Message authentication
    (Secure Hash Algorithm, 384-bit)

Modern (Secure):
  TLS_AES_256_GCM_SHA384 (TLS 1.3)
  TLS_CHACHA20_POLY1305_SHA256 (TLS 1.3)
  TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384 (TLS 1.2)

Weak (Avoid):
  TLS_RSA_WITH_3DES_EDE_CBC_SHA (old, slow)
  TLS_RSA_WITH_RC4_128_SHA (broken)
  Anything with MD5 (broken)
```

### Perfect Forward Secrecy

**Key Exchange Security**:

```
Without Forward Secrecy (RSA):

Today:
  Attacker records encrypted traffic
  Traffic encrypted with: Server's RSA key
  Attacker can't decrypt: No private key

5 Years Later:
  Server breached: Private key stolen
  Attacker uses key: Decrypts all recorded traffic
  Result: 5 years of traffic compromised

With Forward Secrecy (ECDHE):

Today:
  Attacker records encrypted traffic
  Each session: Unique temporary key
  Key destroyed: After session ends

5 Years Later:
  Server breached: Private key stolen
  Attacker tries: Can't decrypt recorded traffic
  Reason: Session keys were temporary, destroyed
  Result: Past traffic remains secure

Implementation:
  Use cipher suites with: ECDHE, DHE
  Avoid: RSA key exchange
```

### HTTP/2 Multiplexing

**Stream Concept**:

```
HTTP/1.1 (Head-of-Line Blocking):

Connection:
  Stream: [Request 1 --------- Response 1]
  Time: 0ms --------------- 100ms
  
  Problem: Only 1 request at a time
  Solution: Open 6 connections (browser limit)
  
6 Connections:
  Conn 1: [Req 1 -- Resp 1]
  Conn 2: [Req 2 -- Resp 2]
  Conn 3: [Req 3 -- Resp 3]
  Conn 4: [Req 4 -- Resp 4]
  Conn 5: [Req 5 -- Resp 5]
  Conn 6: [Req 6 -- Resp 6]
  
  Overhead: 6 TLS handshakes
  Memory: 6 × connection buffers

HTTP/2 (Multiplexing):

Single Connection:
  Stream 1: [Req 1 -- Resp 1]
  Stream 2: [Req 2 -- Resp 2]
  Stream 3: [Req 3 -- Resp 3]
  Stream 4: [Req 4 -- Resp 4]
  Stream 5: [Req 5 -- Resp 5]
  Stream 6: [Req 6 -- Resp 6]
  
All streams: Interleaved on one connection
Overhead: 1 TLS handshake
Memory: 1 connection buffer

Benefits:
  ✓ No head-of-line blocking
  ✓ Better congestion control
  ✓ Less overhead
  ✓ Faster overall
```

### HPACK Header Compression

**HTTP/1.1 Headers (Every Request)**:

```
Request 1:
  GET /page1.html HTTP/1.1
  Host: example.com
  User-Agent: Mozilla/5.0...
  Accept: text/html,application/xml...
  Accept-Language: en-US,en;q=0.9
  Accept-Encoding: gzip, deflate, br
  Cookie: session=abc123...
  [~800 bytes of headers]

Request 2:
  GET /style.css HTTP/1.1
  Host: example.com
  User-Agent: Mozilla/5.0...
  Accept: text/css,*/*;q=0.1
  Accept-Language: en-US,en;q=0.9
  Accept-Encoding: gzip, deflate, br
  Cookie: session=abc123...
  [~800 bytes of headers - mostly duplicate]

Total: 1600 bytes of headers (mostly redundant)
```

**HTTP/2 HPACK (Compressed)**:

```
Request 1:
  :method: GET
  :path: /page1.html
  :scheme: https
  :authority: example.com
  user-agent: Mozilla/5.0...
  [Full headers, ~800 bytes]
  
  HPACK index table:
    Index 1: :authority: example.com
    Index 2: user-agent: Mozilla/5.0...
    Index 3: cookie: session=abc123...
    ...

Request 2:
  :method: GET
  :path: /style.css
  :scheme: https
  Reference index 1 (authority)
  Reference index 2 (user-agent)
  accept: text/css,*/*;q=0.1
  Reference index 3 (cookie)
  
  [~100 bytes - 87% reduction!]

Total: 900 bytes (vs 1600 bytes)
Savings: 44% header compression
```

---

## 3. Practical Examples

### Example 1: Basic HTTPS Setup with Let's Encrypt

**Install Certbot**:

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install certbot python3-certbot-nginx

# CentOS/RHEL
sudo yum install certbot python3-certbot-nginx
```

**Obtain Certificate**:

```bash
# Automatic NGINX configuration
sudo certbot --nginx -d example.com -d www.example.com

# Manual certificate only
sudo certbot certonly --webroot -w /var/www/html -d example.com

# Result:
# Certificate: /etc/letsencrypt/live/example.com/fullchain.pem
# Private Key: /etc/letsencrypt/live/example.com/privkey.pem
```

**NGINX Configuration**:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    
    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com www.example.com;
    
    # SSL certificate
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # SSL session cache
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    root /var/www/html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Auto-Renewal**:

```bash
# Test renewal
sudo certbot renew --dry-run

# Certbot installs cron job automatically:
# /etc/cron.d/certbot
# Runs twice daily, renews if <30 days remaining

# Manual reload NGINX after renewal
sudo certbot renew --deploy-hook "systemctl reload nginx"
```

### Example 2: Production-Grade SSL Configuration

**Mozilla Modern Configuration**:

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    
    # Certificates
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Protocols (TLS 1.2 and 1.3 only)
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # Ciphers (strong only)
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';
    ssl_prefer_server_ciphers off;
    
    # OCSP Stapling (faster certificate validation)
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    
    # SSL Session Cache (reduce handshake overhead)
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;
    
    # HSTS (force HTTPS for 1 year)
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    location / {
        proxy_pass http://backend;
    }
}
```

**Testing Configuration**:

```bash
# Test SSL configuration
nginx -t

# Check certificate expiry
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates

# SSL Labs test
# Visit: https://www.ssllabs.com/ssltest/analyze.html?d=example.com
```

### Example 3: HTTP/2 Optimization

**Full HTTP/2 Setup**:

```nginx
http {
    # HTTP/2 push support
    http2_push_preload on;
    
    # Compression (critical for HTTP/2)
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript;
}

server {
    listen 443 ssl http2;
    server_name example.com;
    
    # SSL configuration
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    
    root /var/www/html;
    
    location / {
        # Server Push (push critical resources)
        http2_push /style.css;
        http2_push /script.js;
        
        try_files $uri $uri/ /index.html;
    }
    
    # Static assets with long cache
    location ~* \.(css|js|jpg|png|svg|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

**Link Preload Alternative**:

```nginx
location = /index.html {
    add_header Link "</style.css>; rel=preload; as=style" always;
    add_header Link "</script.js>; rel=preload; as=script" always;
    
    # HTTP/2 push happens automatically with http2_push_preload on
}
```

### Example 4: Multi-Domain Certificates (SAN)

**Single Certificate for Multiple Domains**:

```bash
# Request certificate for multiple domains
sudo certbot certonly --nginx \
    -d example.com \
    -d www.example.com \
    -d api.example.com \
    -d cdn.example.com

# Result: One certificate for all domains
```

**NGINX Configuration**:

```nginx
# Main site
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    root /var/www/html;
}

# API subdomain (same certificate)
server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    location / {
        proxy_pass http://api_backend;
    }
}

# CDN subdomain (same certificate)
server {
    listen 443 ssl http2;
    server_name cdn.example.com;
    
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    root /var/www/cdn;
    expires 1y;
}
```

### Example 5: Wildcard Certificates

**DNS Challenge (Required for Wildcards)**:

```bash
# Install DNS plugin (example: Cloudflare)
sudo apt install python3-certbot-dns-cloudflare

# Create API credentials file
cat > ~/.secrets/cloudflare.ini <<EOF
dns_cloudflare_api_token = your_api_token_here
EOF

chmod 600 ~/.secrets/cloudflare.ini

# Obtain wildcard certificate
sudo certbot certonly \
    --dns-cloudflare \
    --dns-cloudflare-credentials ~/.secrets/cloudflare.ini \
    -d example.com \
    -d '*.example.com'

# Result: Covers all subdomains
#   www.example.com ✓
#   api.example.com ✓
#   cdn.example.com ✓
#   anything.example.com ✓
```

**NGINX Configuration**:

```nginx
# Catch-all for any subdomain
server {
    listen 443 ssl http2;
    server_name *.example.com;
    
    # Wildcard certificate
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Route based on subdomain
    location / {
        # Extract subdomain
        if ($host ~* ^([^.]+)\.example\.com$) {
            set $subdomain $1;
        }
        
        proxy_pass http://backend_$subdomain;
    }
}
```

### Example 6: Client Certificate Authentication (mTLS)

**Generate CA and Client Certificates**:

```bash
# Create Certificate Authority
openssl req -x509 -newkey rsa:4096 -keyout ca-key.pem -out ca-cert.pem -days 3650 -nodes

# Generate client certificate
openssl req -newkey rsa:4096 -keyout client-key.pem -out client-req.pem -nodes
openssl x509 -req -in client-req.pem -CA ca-cert.pem -CAkey ca-key.pem -CAcreateserial -out client-cert.pem -days 365

# Package for client (PKCS12)
openssl pkcs12 -export -out client.p12 -inkey client-key.pem -in client-cert.pem -certfile ca-cert.pem
```

**NGINX Configuration**:

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    # Server certificate
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Client certificate verification
    ssl_client_certificate /etc/nginx/ssl/ca-cert.pem;
    ssl_verify_client on;
    ssl_verify_depth 2;
    
    location / {
        # Client certificate info available
        proxy_set_header X-Client-Cert-DN $ssl_client_s_dn;
        proxy_set_header X-Client-Cert-Serial $ssl_client_serial;
        
        proxy_pass http://backend;
    }
    
    # Optional: Make client cert optional for some paths
    location /public {
        ssl_verify_client optional;
        proxy_pass http://backend;
    }
}
```

---

## 4. Trade-offs & Pitfalls

### Performance Overhead

**TLS Handshake Cost**:

```
HTTP (No Encryption):
  Connection: 1 round trip (50 ms)
  Request: 1 round trip (50 ms)
  Total: 100 ms

HTTPS with TLS 1.2:
  TCP connection: 1 round trip (50 ms)
  TLS handshake: 2 round trips (100 ms)
  Request: 1 round trip (50 ms)
  Total: 200 ms (2x slower)

HTTPS with TLS 1.3:
  TCP connection: 1 round trip (50 ms)
  TLS handshake: 1 round trip (50 ms)
  Request: 1 round trip (50 ms)
  Total: 150 ms (1.5x slower)

Mitigation:
  ✓ Use TLS 1.3 (faster handshake)
  ✓ Enable session resumption
  ✓ Use connection keep-alive
  ✓ OCSP stapling (no CRL lookup)
  
Result: First request slower, subsequent requests fast
```

### Certificate Management

**Certificate Expiration**:

```
Let's Encrypt:
  Validity: 90 days
  Renewal: Every 60 days (automated)
  
  Risk: Automation failure
    Email alerts: Enabled
    Monitoring: Critical
    Backup plan: Manual renewal process

Commercial Certificate:
  Validity: 1 year (max)
  Renewal: Manual or automated
  Cost: $50-$500/year
  
  Risk: Forgetting renewal
    Calendar reminders: Set for 30 days before
    Monitoring: Multiple alerts

Expired Certificate Impact:
  User sees: "Your connection is not private"
  Result: 70%+ users leave site
  SEO: Google penalizes
  Revenue: Immediate loss

Prevention:
  ☑ Automated renewal (certbot cron)
  ☑ Monitoring (check expiry daily)
  ☑ Alerts (email + SMS)
  ☑ Testing (dry-run renewals)
```

### HTTP/2 Gotchas

**Server Push Overuse**:

```
Bad Practice:
  location / {
      http2_push /style.css;
      http2_push /script.js;
      http2_push /image1.jpg;
      http2_push /image2.jpg;
      http2_push /image3.jpg;
      # ... 20 more files
  }

Problem:
  Browser already cached: image1.jpg, image2.jpg
  Server pushes anyway: Wasted bandwidth
  Total data sent: 2x more than needed
  
Good Practice:
  # Only push critical, uncached resources
  location / {
      http2_push /style.css;    # Critical CSS
      http2_push /app.js;       # Critical JS
      # Images: Let browser request (can check cache)
  }
```

---

## 5. Mental Models

### The Secure Letter Analogy

**HTTP = Postcard**

```
Sending a Postcard (HTTP):
  Writer: Writes message on postcard
  Message: Visible to everyone
  
  Mail carrier: Can read it
  Sorting facility: Can read it
  Anyone handling: Can read it
  Recipient: Receives original message
  
  Tampering: Anyone can modify message
  Privacy: Zero
  
  Website equivalent:
    User: Sends password
    WiFi provider: Can see password
    ISP: Can see password
    Anyone listening: Can steal password
```

**HTTPS = Sealed Envelope with Wax Seal**

```
Sealed Envelope (HTTPS):
  Writer: Writes message
  Sealing: Encrypts with recipient's public key
  Wax seal: Signature proves authenticity
  
  Mail carrier: Sees sealed envelope only
  Sorting facility: Can't read contents
  Anyone handling: Can't open without breaking seal
  Recipient: Opens with private key, reads message
  
  Tampering detection: Broken seal is obvious
  Privacy: Complete
  
  Website equivalent:
    User: Sends password (encrypted)
    WiFi provider: Sees encrypted data
    ISP: Sees encrypted data
    Anyone listening: Can't decrypt
    Server: Decrypts and reads password
```

**Certificate = Government ID**

```
Meeting Someone (Certificate Verification):
  
  Claim: "I'm John Smith from Example Corp"
  Proof: Government-issued ID
  
  Verification:
    1. Check ID photo matches face ✓
    2. Check ID not expired ✓
    3. Check ID issued by trusted authority ✓
    4. Result: Identity confirmed
  
  Website equivalent:
    Claim: "I'm example.com"
    Proof: SSL certificate
    
    Browser checks:
      1. Certificate for example.com ✓
      2. Certificate not expired ✓
      3. Signed by trusted CA ✓
      4. Result: Website authentic
```

### The Highway Analogy

**HTTP/1.1 = Single-Lane Highway**

```
Single Lane:
  Car 1: Enters, drives, exits
  Car 2: Waits at entrance
  Car 3: Waits behind Car 2
  Car 4: Waits behind Car 3
  
  Problem: Head-of-line blocking
  Slow car: Everyone stuck behind
  
  Browser workaround: Build 6 highways (6 connections)
  Cost: Expensive infrastructure (memory, CPU)

Website equivalent:
  Request 1: HTML file (waits for response)
  Request 2: CSS file (blocked, waiting)
  Request 3: JS file (blocked, waiting)
  
  Time: Sequential, slow
```

**HTTP/2 = Multi-Lane Highway**

```
Six Lanes (Single Connection):
  Lane 1: Car 1 (HTML)
  Lane 2: Car 2 (CSS)
  Lane 3: Car 3 (JS)
  Lane 4: Car 4 (Image 1)
  Lane 5: Car 5 (Image 2)
  Lane 6: Car 6 (Font)
  
  All cars: Drive simultaneously
  Slow car in Lane 1: Doesn't block others
  Infrastructure: One highway, multiple lanes
  
  Benefits:
    ✓ No blocking
    ✓ Efficient use of connection
    ✓ Lower overhead

Website equivalent:
  All requests: Sent simultaneously
  All responses: Received as ready
  No waiting: Multiplexed on single connection
  Time: Fast, parallel
```

---

## 6. Key Takeaways

### Essential HTTPS Configuration

```nginx
# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS with HTTP/2
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;
    
    # Certificate
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    
    # Modern protocols
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # Strong ciphers
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers off;
    
    # Session cache
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 valid=300s;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000" always;
    
    location / {
        proxy_pass http://backend;
    }
}
```

### Certificate Management

```bash
# Let's Encrypt installation
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d example.com -d www.example.com

# Auto-renewal (automatic via cron)
sudo certbot renew --dry-run

# Check expiry
sudo certbot certificates

# Manual renewal
sudo certbot renew
sudo systemctl reload nginx
```

### Security Best Practices

```
Protocol Versions:
  ✓ TLS 1.3 (best)
  ✓ TLS 1.2 (good)
  ✗ TLS 1.1 (deprecated)
  ✗ TLS 1.0 (deprecated)
  ✗ SSL 3.0 (broken)
  ✗ SSL 2.0 (broken)

Cipher Suites:
  ✓ ECDHE (forward secrecy)
  ✓ AES-GCM (authenticated encryption)
  ✓ ChaCha20-Poly1305 (mobile performance)
  ✗ RC4 (broken)
  ✗ 3DES (weak)
  ✗ MD5 (broken)

Headers:
  ✓ Strict-Transport-Security (HSTS)
  ✓ X-Frame-Options (clickjacking protection)
  ✓ X-Content-Type-Options (MIME sniffing protection)
  ✓ X-XSS-Protection (XSS protection)
```

### HTTP/2 Optimization

```nginx
# Enable HTTP/2
listen 443 ssl http2;

# Server push (use sparingly)
http2_push_preload on;
location = /index.html {
    add_header Link "</critical.css>; rel=preload; as=style";
    add_header Link "</critical.js>; rel=preload; as=script";
}

# Compression (critical for HTTP/2)
gzip on;
gzip_types text/plain text/css application/json application/javascript;

# Long caching
location ~* \.(css|js|jpg|png|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

### Monitoring Checklist

```bash
# Certificate expiry
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -dates

# SSL configuration test
curl -I https://example.com

# Check protocols
nmap --script ssl-enum-ciphers -p 443 example.com

# HTTP/2 support
curl -I --http2 https://example.com | grep "HTTP/2"

# Online testing
# SSL Labs: https://www.ssllabs.com/ssltest/
# Security Headers: https://securityheaders.com/
```

### Common Mistakes

```
❌ Using self-signed certificates in production
❌ Not renewing certificates (monitor!)
❌ Weak cipher suites (RC4, 3DES)
❌ Not redirecting HTTP to HTTPS
❌ Missing HSTS header
❌ Not enabling HTTP/2
❌ Overusing server push
❌ Ignoring mixed content warnings
❌ Not monitoring certificate expiry
❌ Using TLS 1.0/1.1 in 2025
```

**HTTPS is mandatory for modern websites. Use Let's Encrypt for free certificates, enable TLS 1.2/1.3, implement HTTP/2 for performance, and monitor certificate expiry. The performance overhead is minimal with proper configuration, and the security benefits are essential.**

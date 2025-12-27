# Access Control: IP Restrictions, Authentication, and Authorization

## 1. Concept Overview

### What is Access Control?

**Access control** in NGINX determines who can access specific resources based on IP addresses, credentials, or other criteria. It's the gatekeeper that protects sensitive areas of your application from unauthorized access.

**The Security Problem**:

```
Unprotected Resources:

Admin Panel: /admin
  Without protection:
    - Anyone on internet can access
    - Bots scanning for vulnerabilities
    - Brute force attacks
    - Data theft potential
    
API Endpoints: /api/internal
  Without protection:
    - Unlimited access
    - Resource exhaustion
    - Data scraping
    - Abuse potential

Internal Tools: /monitoring
  Without protection:
    - Sensitive metrics exposed
    - System information leaked
    - Attack surface expanded
    - Compliance violations
```

**NGINX Access Control Mechanisms**:

```
1. IP-Based Access Control:
   Allow/deny specific IP addresses or ranges
   Geographic restrictions
   Network-level security

2. HTTP Basic Authentication:
   Username/password protection
   Simple to implement
   Browser-integrated

3. Auth Request Module:
   External authentication service
   Flexible authentication logic
   SSO integration

4. Client Certificate Authentication:
   Mutual TLS (mTLS)
   Certificate-based identity
   Strong cryptographic authentication

5. Rate Limiting:
   Limit request frequency
   Prevent abuse
   DoS protection
```

---

## 2. Core Theory

### IP-Based Access Control

**allow and deny Directives**:

```nginx
location /admin {
    allow 192.168.1.0/24;    # Allow office network
    allow 10.0.0.0/8;         # Allow internal network
    deny all;                 # Deny everyone else
}
```

**Processing Order**:

```
Rule Evaluation (First Match Wins):

Configuration:
  allow 192.168.1.100;
  deny 192.168.1.0/24;
  allow 10.0.0.0/8;
  deny all;

Request from 192.168.1.100:
  Check rule 1: allow 192.168.1.100 → MATCH → Allow

Request from 192.168.1.50:
  Check rule 1: allow 192.168.1.100 → No match
  Check rule 2: deny 192.168.1.0/24 → MATCH → Deny

Request from 10.0.0.5:
  Check rule 1: allow 192.168.1.100 → No match
  Check rule 2: deny 192.168.1.0/24 → No match
  Check rule 3: allow 10.0.0.0/8 → MATCH → Allow

Request from 1.2.3.4:
  Check rule 1: No match
  Check rule 2: No match
  Check rule 3: No match
  Check rule 4: deny all → MATCH → Deny

Key Point: Order matters! First matching rule wins.
```

**Real vs Proxy IPs**:

```nginx
# Without proxy awareness (WRONG)
location /api {
    allow 192.168.1.100;
    deny all;
}

# All requests come from proxy IP:
# Client 192.168.1.100 → Proxy 10.0.0.1 → NGINX
# NGINX sees: 10.0.0.1 (not 192.168.1.100)
# Result: Denied (proxy IP not in allow list)

# With proxy awareness (CORRECT)
set_real_ip_from 10.0.0.0/8;  # Trust proxy network
real_ip_header X-Forwarded-For;
real_ip_recursive on;

location /api {
    allow 192.168.1.100;
    deny all;
}

# Now NGINX sees: 192.168.1.100 (real client IP)
# Result: Allowed
```

### HTTP Basic Authentication

**Configuration**:

```nginx
location /admin {
    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

**How It Works**:

```
First Request (No Credentials):
  Client → GET /admin
  NGINX → Check auth_basic
  NGINX → No Authorization header
  NGINX → 401 Unauthorized
          WWW-Authenticate: Basic realm="Admin Area"
  
  Browser → Shows login popup
  User → Enters username/password

Second Request (With Credentials):
  Client → GET /admin
          Authorization: Basic dXNlcjpwYXNz
          (base64 encoded "user:pass")
  
  NGINX → Decode credentials
  NGINX → Check /etc/nginx/.htpasswd
  NGINX → Match found, password correct
  NGINX → 200 OK (serve content)

Subsequent Requests:
  Browser → Automatically includes Authorization header
  No repeated login prompts (until browser closed)
```

**Password File Format** (`.htpasswd`):

```
admin:$apr1$xxx$yyy
user1:$apr1$aaa$bbb
user2:$apr1$ccc$ddd

Format: username:encrypted_password

Encryption formats:
  - Apache MD5 ($apr1$) ✓ Supported
  - bcrypt ($2y$) ✓ Supported
  - SHA-1 ({SHA}) ✓ Supported
  - Crypt (Unix) ✓ Supported
```

**Creating Password Files**:

```bash
# Install htpasswd utility (Apache utils)
sudo apt-get install apache2-utils

# Create password file (first user)
sudo htpasswd -c /etc/nginx/.htpasswd admin

# Add additional users (no -c flag)
sudo htpasswd /etc/nginx/.htpasswd user1

# Use bcrypt (more secure)
sudo htpasswd -B /etc/nginx/.htpasswd admin

# Set permissions
sudo chmod 640 /etc/nginx/.htpasswd
sudo chown root:nginx /etc/nginx/.htpasswd
```

### Auth Request Module

**External Authentication**:

```nginx
location /api {
    auth_request /auth;
    
    # If auth succeeds, proxy to backend
    proxy_pass http://backend;
}

location = /auth {
    internal;
    proxy_pass http://auth-service/validate;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
}
```

**Authentication Flow**:

```
Main Request: GET /api/data

Step 1: NGINX receives request
  URI: /api/data
  Headers: Cookie: session=abc123

Step 2: Auth request (subrequest)
  NGINX → Auth Service: GET /validate
         Headers: X-Original-URI: /api/data
                  Cookie: session=abc123
  
Step 3: Auth service validates
  Check session: abc123
  Result: Valid user
  Response: 200 OK

Step 4: Continue main request
  Auth successful → Proxy to backend
  Backend receives: GET /api/data

Alternative: Auth Failure
  Step 3 alternative:
    Check session: abc123
    Result: Invalid/expired
    Response: 401 Unauthorized
  
  Step 4 alternative:
    Auth failed → Return 401 to client
    Backend never contacted
```

**Passing Auth Information**:

```nginx
location /api {
    auth_request /auth;
    
    # Capture response headers from auth service
    auth_request_set $user $upstream_http_x_user;
    auth_request_set $role $upstream_http_x_role;
    
    # Pass to backend
    proxy_pass http://backend;
    proxy_set_header X-User $user;
    proxy_set_header X-Role $role;
}

location = /auth {
    internal;
    proxy_pass http://auth-service;
    # Auth service returns:
    # X-User: john@example.com
    # X-Role: admin
}
```

### Client Certificate Authentication (mTLS)

**SSL/TLS Client Certificates**:

```nginx
server {
    listen 443 ssl;
    server_name secure.example.com;
    
    # Server certificate
    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;
    
    # Require client certificate
    ssl_client_certificate /etc/nginx/ssl/ca.crt;
    ssl_verify_client on;
    
    location / {
        # Access granted only with valid client cert
        proxy_pass http://backend;
        
        # Pass cert info to backend
        proxy_set_header X-SSL-Client-Cert $ssl_client_cert;
        proxy_set_header X-SSL-Client-DN $ssl_client_s_dn;
    }
}
```

**Certificate Verification**:

```
Client Connection Attempt:

Step 1: TLS Handshake
  Client → ClientHello
  Server → ServerHello, Certificate, CertificateRequest
  
Step 2: Client Certificate
  Server requests: Client certificate
  Client → Certificate, CertificateVerify
  
Step 3: Verification
  NGINX checks:
    ✓ Certificate signed by trusted CA (ca.crt)
    ✓ Certificate not expired
    ✓ Certificate not revoked
    ✓ Certificate chain valid
  
  If valid:
    TLS handshake completes
    HTTP request proceeds
  
  If invalid:
    TLS handshake fails
    Connection closed
    No HTTP traffic
```

---

## 3. Practical Examples

### Example 1: Admin Panel Protection

**Multi-Layer Security**:

```nginx
# IP restriction + Basic auth
location /admin {
    # Layer 1: IP whitelist
    allow 192.168.1.0/24;      # Office network
    allow 203.0.113.0/24;      # VPN network
    deny all;
    
    # Layer 2: Basic authentication
    auth_basic "Admin Panel - Restricted Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    # Layer 3: Rate limiting
    limit_req zone=admin burst=5;
    
    proxy_pass http://admin_backend;
}
```

**Setup**:

```bash
# Create password file
sudo htpasswd -c -B /etc/nginx/.htpasswd admin
sudo htpasswd -B /etc/nginx/.htpasswd superuser

# Configure rate limit zone
http {
    limit_req_zone $binary_remote_addr zone=admin:10m rate=10r/m;
}
```

### Example 2: API Key Authentication

**Custom Header Validation**:

```nginx
# Define valid API keys
map $http_x_api_key $api_valid {
    default 0;
    "key-abc123-prod" 1;
    "key-def456-prod" 1;
    "key-ghi789-test" 1;
}

server {
    location /api/ {
        # Reject if invalid API key
        if ($api_valid = 0) {
            return 401 '{"error": "Invalid API key"}\n';
        }
        
        proxy_pass http://api_backend;
    }
}
```

**Testing**:

```bash
# Valid API key
curl -H "X-API-Key: key-abc123-prod" http://api.example.com/api/data
# Response: 200 OK

# Invalid API key
curl -H "X-API-Key: invalid" http://api.example.com/api/data
# Response: 401 Unauthorized

# No API key
curl http://api.example.com/api/data
# Response: 401 Unauthorized
```

### Example 3: SSO with Auth Request

**Keycloak/OAuth2 Integration**:

```nginx
upstream auth_server {
    server auth.example.com:8080;
}

upstream app_server {
    server app.example.com:3000;
}

server {
    listen 80;
    server_name app.example.com;
    
    # Public endpoints (no auth)
    location = /login {
        proxy_pass http://auth_server;
    }
    
    location = /callback {
        proxy_pass http://auth_server;
    }
    
    # Protected endpoints
    location / {
        auth_request /auth-check;
        
        # Store user info from auth response
        auth_request_set $user_email $upstream_http_x_user_email;
        auth_request_set $user_name $upstream_http_x_user_name;
        
        # Pass to application
        proxy_pass http://app_server;
        proxy_set_header X-User-Email $user_email;
        proxy_set_header X-User-Name $user_name;
    }
    
    # Internal auth check
    location = /auth-check {
        internal;
        proxy_pass http://auth_server/validate-session;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header Cookie $http_cookie;
    }
    
    # Handle auth failures
    error_page 401 = @error401;
    
    location @error401 {
        return 302 /login?redirect=$request_uri;
    }
}
```

**Authentication Flow**:

```
Unauthenticated User:
  1. GET / → auth_request /auth-check
  2. Auth check → 401 Unauthorized
  3. NGINX → 302 redirect to /login
  4. User logs in
  5. Auth server → Sets session cookie
  6. Redirect back to /
  7. GET / → auth_request /auth-check
  8. Auth check → 200 OK (with user headers)
  9. Serve protected content

Authenticated User:
  1. GET / (with session cookie)
  2. auth_request /auth-check
  3. Auth server validates session
  4. Returns 200 OK + user headers
  5. Serve content with user context
```

### Example 4: Geographic Restrictions

**GeoIP-Based Access Control**:

```nginx
# Requires ngx_http_geoip_module

http {
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    
    # Map country codes to access decision
    map $geoip_country_code $allowed_country {
        default 0;
        US 1;
        CA 1;
        GB 1;
        DE 1;
        FR 1;
    }
}

server {
    location / {
        if ($allowed_country = 0) {
            return 403 "Access denied from your country";
        }
        
        proxy_pass http://backend;
    }
}
```

### Example 5: Development vs Production Access

**Environment-Specific Controls**:

```nginx
# Development environment
server {
    listen 80;
    server_name dev.example.com;
    
    # Wide access for developers
    location / {
        allow 192.168.0.0/16;     # Office network
        allow 10.0.0.0/8;          # VPN
        deny all;
        
        # Simple auth
        auth_basic "Dev Environment";
        auth_basic_user_file /etc/nginx/.htpasswd-dev;
        
        proxy_pass http://dev_backend;
    }
}

# Staging environment
server {
    listen 80;
    server_name staging.example.com;
    
    # Restricted to QA and management
    location / {
        allow 192.168.1.0/24;     # QA team subnet
        allow 203.0.113.50;       # CTO
        deny all;
        
        auth_basic "Staging - QA Access";
        auth_basic_user_file /etc/nginx/.htpasswd-staging;
        
        proxy_pass http://staging_backend;
    }
}

# Production environment
server {
    listen 443 ssl;
    server_name example.com;
    
    # Public access (but protected admin)
    location / {
        # No IP restrictions for public
        proxy_pass http://prod_backend;
    }
    
    location /admin {
        # Strict production access
        allow 203.0.113.0/24;     # Management VPN only
        deny all;
        
        # Strong auth
        auth_basic "Production Admin";
        auth_basic_user_file /etc/nginx/.htpasswd-prod;
        
        # Client certificates required
        ssl_client_certificate /etc/nginx/ssl/prod-ca.crt;
        ssl_verify_client on;
        
        proxy_pass http://prod_backend;
    }
}
```

### Example 6: Time-Based Access Control

**Business Hours Restriction**:

```nginx
# Map hour to access decision
map $time_iso8601 $outside_hours {
    default 0;
    # Extract hour from ISO 8601 timestamp
    # Format: 2024-01-15T14:30:45+00:00
    ~T0[0-7] 1;  # Before 8 AM
    ~T(1[8-9]|2[0-3]) 1;  # After 6 PM
}

server {
    location /internal-tools {
        # Block access outside business hours (8 AM - 6 PM)
        if ($outside_hours = 1) {
            return 403 "Access only allowed during business hours (8 AM - 6 PM)";
        }
        
        allow 192.168.1.0/24;
        deny all;
        
        proxy_pass http://tools_backend;
    }
}
```

---

## 4. Trade-offs & Pitfalls

### Basic Auth Security Limitations

**Weaknesses**:

```
HTTP Basic Authentication Issues:

1. Base64 Encoding (NOT Encryption):
   Header: Authorization: Basic dXNlcjpwYXNzd29yZA==
   Decoded: user:password
   
   Anyone intercepting: Can easily decode
   Mitigation: MUST use HTTPS

2. Credentials Sent Every Request:
   Every request: Includes username/password
   Attack surface: Every request can be intercepted
   Mitigation: HTTPS required

3. No Logout Mechanism:
   Browser caches: Credentials until closed
   User can't logout: Without closing browser
   Workaround: Clear browser cache

4. Weak Against Brute Force:
   No rate limiting: Built into basic auth
   Unlimited attempts: Possible
   Mitigation: Combine with rate limiting

5. Username Visible:
   Even with HTTPS: Username in logs
   Privacy issue: Usernames exposed
   Consideration: Don't use email addresses
```

**When to Use**:

```
✓ Quick protection for internal tools
✓ Combined with other security (IP + auth)
✓ Always with HTTPS
✓ Low-security requirements
✓ Development environments

✗ High-security applications
✗ Compliance-sensitive data (PCI, HIPAA)
✗ Public-facing auth
✗ Without HTTPS
✗ Production user authentication
```

### IP Whitelisting Challenges

**Dynamic IP Problems**:

```
Issue: Remote Workers with Dynamic IPs

Configuration:
  allow 203.0.113.50;  # Bob's home IP
  deny all;

Day 1: Bob's IP: 203.0.113.50 → Works
Day 2: ISP reassigns: 203.0.113.51 → Blocked!

Bob: "I can't access the admin panel!"

Solutions:

1. VPN:
   All remote workers → VPN (static IP)
   Whitelist VPN IPs
   
2. Dynamic DNS + IP ranges:
   Whitelist broader range: 203.0.113.0/24
   Risk: Allows more IPs than needed
   
3. OAuth/SSO:
   No IP restrictions
   Token-based authentication
   More flexible
```

**Proxy/CDN Complications**:

```
Behind Cloudflare/AWS CloudFront:

Without proper config:
  All requests appear from: Cloudflare IP ranges
  IP whitelisting: Doesn't work (all show as Cloudflare)

Solution:
  set_real_ip_from 173.245.48.0/20;  # Cloudflare ranges
  set_real_ip_from 103.21.244.0/22;
  # ... all Cloudflare IP ranges
  
  real_ip_header CF-Connecting-IP;
  real_ip_recursive on;

Now sees: Actual client IPs
Risk: Must keep Cloudflare IP ranges updated
```

### Auth Request Performance

**Latency Overhead**:

```
Every Protected Request:

1. Main request received
2. Subrequest to auth service (network + processing)
3. Auth service validates (database query)
4. Response returned
5. Continue main request

Added latency: 10-100ms per request

Mitigation Strategies:

1. Cache auth results:
   proxy_cache for /auth-check
   Cache valid tokens for short period (30s)
   Reduces auth service load 97%+

2. Fast auth service:
   In-memory session store (Redis)
   Minimize database queries
   Optimize validation logic

3. Async validation:
   Accept request immediately
   Validate in background
   Flag issues for next request
   (Only for low-security scenarios)
```

---

## 5. Mental Models

### The Nightclub Bouncer Analogy

**Access Control = Multi-Stage Entry**

```
Nightclub Entry (Protected Resource):
  Door = Location block
  Bouncer = NGINX access control
  Guest list = Whitelist
  ID check = Authentication

Stage 1: Guest List (IP Whitelist):
  Bouncer: "Are you on the guest list?"
  Guest: Shows invite (IP address)
  Check: allow 192.168.1.0/24
  
  Result: On list → Proceed
          Not on list → Denied (deny all)

Stage 2: ID Check (Authentication):
  Bouncer: "Show me your ID"
  Guest: Presents ID (username/password)
  Check: auth_basic + password file
  
  Result: Valid ID → Enter
          Invalid → Denied

Stage 3: Age Verification (Additional Checks):
  Bouncer: "Are you 21+"
  Guest: DOB on ID
  Check: Custom validation (map $variable)
  
  Result: Pass → Welcome in
          Fail → Denied

VIP Area (Extra Security):
  Guest list: Shorter (more restrictive IPs)
  ID + membership card: (Basic auth + client cert)
  Time restrictions: After 10 PM only
  
Multiple layers = Defense in depth
```

### The Airport Security Analogy

**Authentication Flow = TSA Checkpoint**

```
Traveler Journey (HTTP Request):
  Traveler = Request
  Ticket = Session token
  Security checkpoint = auth_request

Stage 1: Ticket Check:
  Agent: "Show your boarding pass"
  Traveler: Presents ticket
  System: Validates ticket
  
  NGINX equivalent:
    auth_request /auth-check
    Cookie contains session token
    Auth service validates

Stage 2: ID Verification:
  Agent: "ID please"
  Traveler: Shows driver's license
  Agent: Compares name to ticket
  
  NGINX equivalent:
    auth_request_set $user $upstream_http_x_user
    Backend verifies user identity

Stage 3: Security Screening:
  Traveler: Through metal detector
  Bag: Through X-ray
  
  NGINX equivalent:
    Rate limiting
    Request validation
    Malicious pattern detection

Denied Boarding (Auth Failure):
  Invalid ticket → Can't fly (401 Unauthorized)
  No ticket → Go to ticket counter (redirect to /login)
  
  NGINX equivalent:
    error_page 401 = @error401
    return 302 /login

Frequent Flyer (Cached Auth):
  Known traveler: Expedited security
  Saved in system: Quick validation
  
  NGINX equivalent:
    proxy_cache on /auth-check
    Cached valid sessions
    Fast re-authentication
```

---

## 6. Key Takeaways

### Access Control Methods

```
1. IP-Based:
   Pros: Simple, no user interaction
   Cons: Inflexible, dynamic IP issues
   Use: Internal tools, admin panels

2. Basic Auth:
   Pros: Simple, browser-integrated
   Cons: Insecure without HTTPS
   Use: Quick protection, low-security needs

3. Auth Request:
   Pros: Flexible, SSO integration
   Cons: Added latency, complexity
   Use: Modern applications, microservices

4. Client Certificates:
   Pros: Strong security, no passwords
   Cons: Complex setup, certificate management
   Use: B2B APIs, high-security requirements
```

### Best Practices

```nginx
# Layered Security
location /admin {
    # Layer 1: IP restriction
    allow 192.168.1.0/24;
    deny all;
    
    # Layer 2: Authentication
    auth_basic "Admin Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    # Layer 3: Rate limiting
    limit_req zone=admin burst=5;
    
    # Layer 4: HTTPS required
    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }
    
    proxy_pass http://admin_backend;
}
```

### Common Patterns

```nginx
# Pattern 1: Simple admin protection
location /admin {
    allow 192.168.1.0/24;
    deny all;
    auth_basic "Admin";
    auth_basic_user_file /etc/nginx/.htpasswd;
}

# Pattern 2: API key authentication
map $http_x_api_key $api_valid {
    default 0;
    "secret-key-123" 1;
}

location /api/ {
    if ($api_valid = 0) {
        return 401;
    }
    proxy_pass http://backend;
}

# Pattern 3: SSO integration
location / {
    auth_request /auth;
    auth_request_set $user $upstream_http_x_user;
    proxy_set_header X-User $user;
    proxy_pass http://backend;
}

# Pattern 4: Public + protected sections
location / {
    # Public access
    proxy_pass http://backend;
}

location /private {
    auth_basic "Private";
    auth_basic_user_file /etc/nginx/.htpasswd;
    proxy_pass http://backend;
}
```

### Security Checklist

```
☑ Always use HTTPS with authentication
☑ Combine IP + auth for sensitive areas
☑ Implement rate limiting
☑ Use strong password hashing (bcrypt)
☑ Restrict password file permissions
☑ Configure real IP extraction if behind proxy
☑ Log authentication attempts
☑ Monitor for brute force attacks
☑ Implement account lockout
☑ Regular password rotation
☑ Use client certificates for high security
☑ Test access control rules thoroughly
☑ Document access requirements
☑ Regular security audits
```

### Common Mistakes

```
❌ Basic auth without HTTPS
❌ Overly broad IP ranges
❌ Weak passwords in .htpasswd
❌ World-readable password files
❌ No rate limiting on auth endpoints
❌ Ignoring X-Forwarded-For when behind proxy
❌ Single-layer security
❌ No monitoring of failed auth attempts
❌ Hardcoded API keys in configs
❌ No backup authentication method
```

**Access control is essential for protecting sensitive resources. Implement layered security combining IP restrictions, authentication, and rate limiting. Always use HTTPS with authentication, and choose the appropriate method based on your security requirements and infrastructure.**

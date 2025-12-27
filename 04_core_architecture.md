# Core Architecture: NGINX Request Processing Internals

## 1. Concept Overview

### Understanding NGINX Request Processing

**NGINX Core Architecture** refers to the internal mechanisms and phases that every HTTP request passes through from arrival to response. Understanding this architecture is essential for writing effective configurations, debugging issues, and optimizing performance.

**The Request Journey**:

```
Client Request Arrives
    ↓
[Read Request Phase] - Parse HTTP request
    ↓
[Server Rewrite Phase] - Process server-level rewrites
    ↓
[Find Config Phase] - Determine which location block handles request
    ↓
[Rewrite Phase] - Process location-level rewrites
    ↓
[Post-Rewrite Phase] - Check if rewrite changed URI (loop detection)
    ↓
[Preaccess Phase] - Early access control (limit_req, limit_conn)
    ↓
[Access Phase] - Access control (allow/deny, auth)
    ↓
[Post-Access Phase] - Verify access control results
    ↓
[Try Files Phase] - Check if file exists (try_files)
    ↓
[Content Phase] - Generate or fetch content
    ↓
[Log Phase] - Write access logs
    ↓
Response Sent to Client
```

**Why Understanding Architecture Matters**:

```
Without Understanding:
  Configuration by trial-and-error
  "It works but I don't know why"
  Difficult to debug complex issues
  Can't predict behavior
  Copy-paste solutions without comprehension

With Understanding:
  Write correct configurations first time
  Predict directive execution order
  Debug efficiently
  Optimize performance
  Understand directive interactions
```

### The Module System

**NGINX Module Types**:

```
Core Modules (Built into NGINX):
  - HTTP core module (http {})
  - Events module (events {})
  - Mail module (mail {})
  - Stream module (stream {})

Handler Modules (Generate content):
  - Static file serving (http_static_module)
  - Index generation (http_index_module)
  - Autoindex (http_autoindex_module)
  - Proxy module (http_proxy_module)
  - FastCGI module (http_fastcgi_module)

Filter Modules (Modify content):
  - Gzip compression (http_gzip_filter_module)
  - SSI (Server Side Includes)
  - Headers modification
  - Charset conversion

Access Modules (Control access):
  - Access control (http_access_module)
  - Authentication (http_auth_basic_module)
  - Limit requests (http_limit_req_module)
  - Limit connections (http_limit_conn_module)
```

**Module Interaction**:

```
Request for /index.html

Phase 1: Rewrite Module
  Check rewrite rules
  Possibly modify URI
  
Phase 2: Access Module
  Check IP allow/deny
  Check basic auth
  Rate limiting

Phase 3: Content Handler
  Static file module activated
  Read file from disk
  
Phase 4: Filter Chain
  Gzip filter: Compress response
  Headers filter: Add headers
  Charset filter: Convert encoding
  
Phase 5: Output
  Send compressed, filtered response to client
```

---

## 2. Core Theory

### Request Processing Phases in Detail

**Phase 1: Server Rewrite Phase**

```nginx
# Executed BEFORE location matching

server {
    server_name example.com;
    
    # This executes FIRST (server rewrite phase)
    rewrite ^/old-path/(.*)$ /new-path/$1 last;
    
    location /new-path/ {
        # Location found AFTER server rewrite
        proxy_pass http://backend;
    }
}
```

**What Happens**:

```
Request: GET /old-path/page.html

Step 1: Server Rewrite Phase
  Input: /old-path/page.html
  Directive: rewrite ^/old-path/(.*)$ /new-path/$1 last;
  Action: Rewrite URI to /new-path/page.html
  Flag: 'last' - Start location matching again

Step 2: Find Config Phase
  Input: /new-path/page.html
  Match: location /new-path/
  Selected location: /new-path/

Step 3: Content Phase
  Execute: proxy_pass http://backend;
  Forward: GET /new-path/page.html to backend
```

**Phase 2: Find Config Phase (Location Matching)**

```nginx
server {
    # Exact match (highest priority)
    location = /exact {
        return 200 "Exact match";
    }
    
    # Prefix match with ^~ (priority over regex)
    location ^~ /priority {
        return 200 "Priority prefix";
    }
    
    # Case-sensitive regex
    location ~ \.(jpg|png)$ {
        return 200 "Image file";
    }
    
    # Case-insensitive regex
    location ~* \.(JPG|PNG)$ {
        return 200 "Image file (case-insensitive)";
    }
    
    # Prefix match (lowest priority)
    location /prefix {
        return 200 "Prefix match";
    }
}
```

**Location Match Order**:

```
Priority Order (highest to lowest):

1. Exact Match (=):
   location = /exact
   Match: /exact only
   URI: /exact ✓
   URI: /exact/ ✗
   URI: /exact/path ✗

2. Priority Prefix (^~):
   location ^~ /priority
   Match: Prefix but skip regex
   URI: /priority ✓
   URI: /priority/page ✓
   URI: /other ✗
   Stops: Doesn't check regex locations

3. Regex (~ and ~*):
   location ~ \.jpg$
   Match: Regular expression
   URI: /image.jpg ✓
   URI: /IMAGE.JPG ✗ (case-sensitive ~)
   URI: /IMAGE.JPG ✓ (case-insensitive ~*)
   
   Multiple regex: First match wins

4. Prefix (no modifier):
   location /prefix
   Match: Longest prefix
   URI: /prefix ✓
   URI: /prefix/page ✓
   URI: /prefixation ✓
   
   Longest prefix wins if multiple match
```

**Practical Example**:

```nginx
server {
    location = /robots.txt {
        # Matches: /robots.txt exactly
        root /var/www/static;
    }
    
    location ^~ /static/ {
        # Matches: /static/* without checking regex
        root /var/www;
        expires 30d;
    }
    
    location ~ \.(js|css)$ {
        # Matches: *.js, *.css anywhere
        root /var/www/html;
        expires 1y;
    }
    
    location / {
        # Matches: Everything else
        proxy_pass http://backend;
    }
}

# Test URIs:
/robots.txt           → Exact match (location =)
/static/image.jpg     → Priority prefix (location ^~)
/app/script.js        → Regex (location ~)
/api/users            → Prefix (location /)
/static/app.css       → Priority prefix (^~ wins over regex)
```

**Phase 3: Rewrite Phase (Location-Level)**

```nginx
location /user/ {
    # Rewrite inside location block
    rewrite ^/user/(.*)$ /api/user/$1 break;
    proxy_pass http://backend;
}
```

**Rewrite Flags**:

```
last:
  Stop processing current rewrite rules
  Start location matching again with new URI
  Like: goto start of location matching

break:
  Stop processing rewrite rules
  Continue with current location
  Like: goto content phase in same location

redirect:
  Return 302 temporary redirect
  Client sees new URL
  
permanent:
  Return 301 permanent redirect
  Client caches new URL

No flag:
  Continue to next rewrite rule
  Process all rewrites in order
```

**Rewrite Flow**:

```nginx
server {
    rewrite ^/old(.*)$ /new$1 last;
    
    location /new {
        rewrite ^/new/(.*)$ /api/$1 break;
        proxy_pass http://backend;
    }
}

# Request: /old/page

Step 1: Server rewrite
  /old/page → /new/page (last flag)
  
Step 2: Find location
  Match: location /new
  
Step 3: Location rewrite
  /new/page → /api/page (break flag)
  Stay in same location
  
Step 4: Content phase
  proxy_pass http://backend;
  Backend receives: GET /api/page
```

**Phase 4: Preaccess Phase**

```nginx
http {
    # Define rate limit zone
    limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;
}

server {
    location /api/ {
        # Applied in preaccess phase
        limit_req zone=one burst=20 nodelay;
        proxy_pass http://backend;
    }
}
```

**Rate Limiting Behavior**:

```
Configuration:
  rate=10r/s (10 requests per second)
  burst=20 (allow bursts up to 20 requests)
  nodelay (process burst immediately)

Timeline:
  T=0.0s: Request 1 → Allowed (1/20 burst)
  T=0.1s: Request 2 → Allowed (2/20 burst)
  T=0.2s: Request 3 → Allowed (3/20 burst)
  ...
  T=1.9s: Request 20 → Allowed (20/20 burst)
  T=2.0s: Request 21 → Rejected (503)
  
  T=2.1s: Request 22 → Allowed (burst refilled by 1)

Executes BEFORE access control
Can reject request early
No backend impact
```

**Phase 5: Access Phase**

```nginx
location /admin/ {
    # IP-based access control
    allow 192.168.1.0/24;
    deny all;
    
    # Basic authentication
    auth_basic "Admin Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
    
    proxy_pass http://backend;
}
```

**Access Phase Order**:

```
Multiple Access Checks:

1. Allow/Deny (http_access_module):
   Check IP address
   First match wins
   
2. Auth Basic (http_auth_basic_module):
   Check username/password
   Requires valid credentials

3. Auth Request (http_auth_request_module):
   External authentication check
   Sends subrequest to auth server

Behavior:
  ALL checks must pass
  Any failure → 403 Forbidden (or 401 Unauthorized)
```

**Phase 6: Try Files Phase**

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

**try_files Behavior**:

```
Request: GET /about

Step 1: Try $uri
  Check: /var/www/html/about (file)
  Result: Not found
  
Step 2: Try $uri/
  Check: /var/www/html/about/ (directory)
  Check: /var/www/html/about/index.html
  Result: Not found
  
Step 3: Try /index.html
  Check: /var/www/html/index.html
  Result: Found!
  Serve: /var/www/html/index.html

Important:
  Last parameter can be named location or status code
  try_files $uri =404;  → Return 404 if not found
  try_files $uri @fallback;  → Use named location
```

**Phase 7: Content Phase**

```nginx
location / {
    # Only ONE content handler executes
    
    # Option 1: Static file
    root /var/www/html;
    
    # Option 2: Proxy
    # proxy_pass http://backend;
    
    # Option 3: FastCGI
    # fastcgi_pass unix:/var/run/php-fpm.sock;
}
```

**Content Handler Selection**:

```
Priority:
  1. Explicit handler (proxy_pass, fastcgi_pass, etc.)
  2. Static file module (if file exists)
  3. Index module (if directory with index file)
  4. Autoindex module (if directory listing enabled)

Only one handler executes!
First applicable handler wins
```

**Phase 8: Filter Chain**

```nginx
location / {
    root /var/www/html;
    
    # Multiple filters execute in order
    gzip on;
    gzip_types text/plain text/css;
    
    add_header X-Custom-Header "value";
    
    sub_filter 'old-text' 'new-text';
}
```

**Filter Execution Order**:

```
Response Generated by Content Handler:
  Content: "Hello world old-text"
  Size: 22 bytes

Filter 1: sub_filter
  Input: "Hello world old-text"
  Output: "Hello world new-text"
  Size: 22 bytes (unchanged)

Filter 2: gzip (if enabled)
  Input: "Hello world new-text"
  Output: [compressed binary data]
  Size: ~15 bytes (compressed)

Filter 3: headers
  Add: X-Custom-Header: value
  Add: Content-Encoding: gzip
  Modify: Content-Length: 15

Final Response:
  Status: 200 OK
  Headers:
    Content-Encoding: gzip
    Content-Length: 15
    X-Custom-Header: value
  Body: [compressed data]
```

---

## 3. Practical Examples

### Example 1: Understanding Rewrite vs Return

**Using return (Efficient)**:

```nginx
server {
    server_name old-domain.com;
    
    # Simple redirect - uses return
    return 301 https://new-domain.com$request_uri;
}

# Why this is better:
# - No regex processing
# - Minimal CPU usage
# - Clear intent
# - Faster execution
```

**Using rewrite (More Complex)**:

```nginx
server {
    server_name example.com;
    
    # Conditional rewrite
    if ($request_uri ~ ^/old-category/(.*)$) {
        rewrite ^/old-category/(.*)$ /new-category/$1 permanent;
    }
}

# When to use:
# - Need pattern matching
# - Conditional rewrites
# - Complex URI manipulation
```

**Performance Comparison**:

```
return Directive:
  Processing: O(1) - constant time
  Regex: None
  Memory: Minimal
  Speed: Fastest
  Use: Simple redirects

rewrite Directive:
  Processing: O(n) - depends on pattern
  Regex: Full PCRE engine
  Memory: Regex compilation
  Speed: Slower
  Use: Complex transformations
```

### Example 2: Location Matching Precedence

```nginx
server {
    listen 80;
    server_name test.local;
    
    # Test different location types
    location = /exact {
        return 200 "1. Exact match\n";
    }
    
    location ^~ /priority {
        return 200 "2. Priority prefix\n";
    }
    
    location ~ ^/regex[0-9]+ {
        return 200 "3. Regex match\n";
    }
    
    location /prefix {
        return 200 "4. Prefix match\n";
    }
    
    location / {
        return 200 "5. Default match\n";
    }
}
```

**Test Results**:

```bash
# Exact match wins
curl http://test.local/exact
# Output: 1. Exact match

# Priority prefix wins (even though regex could match)
curl http://test.local/priority
# Output: 2. Priority prefix

curl http://test.local/priority123
# Output: 2. Priority prefix (^~ stops regex check)

# Regex match
curl http://test.local/regex123
# Output: 3. Regex match

# Prefix match
curl http://test.local/prefix
# Output: 4. Prefix match

# Default match
curl http://test.local/anything
# Output: 5. Default match
```

### Example 3: Rewrite Flag Behavior

**last vs break**:

```nginx
server {
    # last flag - restart location matching
    location /test-last {
        rewrite ^/test-last$ /result last;
        return 200 "Never executed\n";
    }
    
    location /result {
        return 200 "Result location\n";
    }
    
    # break flag - stay in current location
    location /test-break {
        rewrite ^/test-break$ /different break;
        return 200 "This executes\n";
    }
}
```

**Testing**:

```bash
# last flag test
curl http://localhost/test-last
# Output: Result location
# Explanation: 
#   1. Rewrite /test-last → /result
#   2. 'last' flag: Start location matching again
#   3. Match: location /result
#   4. Return: "Result location"

# break flag test
curl http://localhost/test-break
# Output: This executes
# Explanation:
#   1. Rewrite /test-break → /different
#   2. 'break' flag: Stop rewrites, stay in location
#   3. Continue: Execute return directive
#   4. Return: "This executes"
```

**Infinite Loop Prevention**:

```nginx
server {
    # BAD: Can cause infinite loop
    location /loop {
        rewrite ^/(.*)$ /$1 last;  # Rewrites to same URI!
        # NGINX detects this and returns 500 after 10 iterations
    }
}
```

**Test**:

```bash
curl http://localhost/loop
# Output: 500 Internal Server Error
# Error log: "rewrite or internal redirection cycle"
```

### Example 4: try_files Patterns

**Static Site with Fallback**:

```nginx
location / {
    root /var/www/html;
    try_files $uri $uri/ /index.html;
}

# Behavior:
# /about → Try file /about → Try directory /about/ → Serve /index.html
# /assets/style.css → File exists → Serve directly
# /nonexistent → No file → No directory → Serve /index.html (SPA)
```

**API with Caching**:

```nginx
location /api/ {
    # Try cached response first, then proxy
    try_files /cache$uri @backend;
}

location @backend {
    proxy_pass http://api_backend;
    proxy_cache api_cache;
    proxy_cache_valid 200 1h;
}

# Behavior:
# /api/users → Check /cache/api/users file → If exists, serve
# → If not, proxy to @backend
```

**Multiple Fallbacks**:

```nginx
location / {
    try_files $uri $uri/index.html $uri.html @proxy;
}

location @proxy {
    proxy_pass http://app_backend;
}

# Behavior for /page:
# 1. Try: /page (file)
# 2. Try: /page/index.html
# 3. Try: /page.html
# 4. Named location: @proxy
```

### Example 5: Request Phase Debugging

**Logging Every Phase**:

```nginx
server {
    listen 80;
    server_name debug.local;
    
    # Server rewrite phase
    rewrite_log on;
    error_log /var/log/nginx/rewrite.log notice;
    
    rewrite ^/phase1/(.*)$ /phase2/$1 last;
    
    location /phase2/ {
        # Access phase
        access_log /var/log/nginx/access_phase.log combined;
        
        # Content phase
        return 200 "Request completed\n";
        
        # Log phase (implicit)
    }
}
```

**Send Request and Check Logs**:

```bash
curl http://debug.local/phase1/test

# Check rewrite log
tail /var/log/nginx/rewrite.log
# Example output:
# 2024/01/15 10:30:00 [notice] 12345#0: *1 "^/phase1/(.*)$" matches "/phase1/test"
# 2024/01/15 10:30:00 [notice] 12345#0: *1 rewritten data: "/phase2/test"

# Check access log
tail /var/log/nginx/access_phase.log
# Example output:
# 192.168.1.1 - - [15/Jan/2024:10:30:00 +0000] "GET /phase1/test HTTP/1.1" 200 18
```

### Example 6: Module Execution Order

**Multiple Modules in Action**:

```nginx
http {
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
}

server {
    location /api/ {
        # Preaccess phase: Rate limiting
        limit_req zone=api burst=20;
        
        # Access phase: IP restriction
        allow 192.168.1.0/24;
        deny all;
        
        # Access phase: Authentication
        auth_basic "API Access";
        auth_basic_user_file /etc/nginx/.htpasswd;
        
        # Content phase: Proxy
        proxy_pass http://api_backend;
        
        # Filter phase: Headers
        add_header X-API-Version "1.0";
    }
}
```

**Execution Order**:

```
Request: GET /api/users from 192.168.1.100

Phase 1: Preaccess
  Module: limit_req
  Check: Request rate for 192.168.1.100
  Result: Allowed (within rate limit)

Phase 2: Access
  Module: http_access
  Check: IP 192.168.1.100 against allow/deny
  Result: Allowed (matches 192.168.1.0/24)
  
  Module: auth_basic
  Check: Authorization header
  Result: Allowed (valid credentials)

Phase 3: Content
  Module: proxy
  Action: Proxy request to api_backend
  Response: 200 OK with JSON data

Phase 4: Filter
  Module: headers
  Action: Add X-API-Version header
  Final response includes custom header

If any phase fails:
  - Rate limit exceeded → 503 (preaccess)
  - IP denied → 403 (access)
  - Auth failed → 401 (access)
  - No further phases execute
```

---

## 4. Trade-offs & Pitfalls

### Rewrite Complexity vs Performance

**Simple return (Best Performance)**:

```nginx
server {
    server_name old.com;
    return 301 https://new.com$request_uri;
}

Performance:
  CPU: Minimal
  Memory: Minimal
  Latency: <1ms
  Complexity: Low
```

**Complex rewrite (Lower Performance)**:

```nginx
server {
    server_name example.com;
    
    if ($request_uri ~ ^/category/([0-9]+)/(.*)$) {
        rewrite ^/category/([0-9]+)/(.*)$ /c/$1/$2 permanent;
    }
}

Performance:
  CPU: Higher (regex compilation and execution)
  Memory: Higher (regex state)
  Latency: ~5-10ms (depends on pattern complexity)
  Complexity: High (hard to debug)
```

**Trade-off**:

```
Use return When:
  ✓ Simple URL changes
  ✓ Domain redirects
  ✓ HTTPS enforcement
  ✓ Performance critical

Use rewrite When:
  ✓ Pattern-based transformations
  ✓ Conditional logic needed
  ✓ Complex URL structures
  ✗ Simple redirects (overkill)
```

### if Directive Dangers

**The "if is evil" Problem**:

```nginx
# DANGEROUS: Unexpected behavior
location / {
    root /var/www/html;
    
    if ($request_uri = /special) {
        proxy_pass http://backend;
    }
}

# What you expect:
# /special → Proxy to backend
# /other → Serve from root

# What actually happens:
# /special → Proxy to backend ✓
# /other → 500 Error! ✗

# Reason: if directive can cause phase issues
```

**Safe Alternatives**:

```nginx
# GOOD: Use location blocks
location = /special {
    proxy_pass http://backend;
}

location / {
    root /var/www/html;
}

# Or: Use map directive
map $request_uri $backend_flag {
    default 0;
    /special 1;
}

location / {
    root /var/www/html;
    
    if ($backend_flag = 1) {
        proxy_pass http://backend;
    }
}
```

**Safe if Conditions**:

```nginx
# Generally safe if checks:
if ($request_method = POST) {
    return 405;
}

if ($http_user_agent ~* "bot|crawler") {
    return 403;
}

if ($scheme = http) {
    return 301 https://$host$request_uri;
}

# UNSAFE if checks (avoid):
if ($request_uri ~* pattern) {
    proxy_pass http://backend;  # ← Dangerous
}

if ($request_uri = /path) {
    root /different/path;  # ← Dangerous
}
```

### Location Matching Performance

**Regex vs Prefix Performance**:

```nginx
# FAST: Prefix match (hash table lookup)
location /api/ {
    proxy_pass http://backend;
}

Processing: O(1) - hash table lookup
Speed: ~1 microsecond

# SLOW: Regex match (pattern matching)
location ~ /api/v[0-9]+/ {
    proxy_pass http://backend;
}

Processing: O(n) - regex execution
Speed: ~10-100 microseconds (depends on pattern)
```

**Optimization Strategy**:

```nginx
# BEFORE (Slow):
location ~ ^/api/users/[0-9]+$ {
    proxy_pass http://users_backend;
}

location ~ ^/api/posts/[0-9]+$ {
    proxy_pass http://posts_backend;
}

location ~ ^/api/comments/[0-9]+$ {
    proxy_pass http://comments_backend;
}

# Each request tests all regex patterns
# 3 regex compilations and executions

# AFTER (Fast):
location ^~ /api/ {
    # Single prefix match
    
    if ($request_uri ~ ^/api/users/) {
        proxy_pass http://users_backend;
        break;
    }
    
    if ($request_uri ~ ^/api/posts/) {
        proxy_pass http://posts_backend;
        break;
    }
    
    if ($request_uri ~ ^/api/comments/) {
        proxy_pass http://comments_backend;
        break;
    }
}

# Or even better: Use map
map $request_uri $backend {
    ~^/api/users/ users_backend;
    ~^/api/posts/ posts_backend;
    ~^/api/comments/ comments_backend;
}

location ^~ /api/ {
    proxy_pass http://$backend;
}
```

### Internal Redirects and Recursion

**Infinite Redirect Detection**:

```nginx
# NGINX limits internal redirects to 10

location /loop {
    rewrite ^ /loop last;
}

# Request /loop:
# Redirect 1: /loop → /loop
# Redirect 2: /loop → /loop
# ...
# Redirect 10: /loop → /loop
# Error: 500 "rewrite or internal redirection cycle"
```

**Unintentional Loops**:

```nginx
# HIDDEN LOOP:
location / {
    try_files $uri @fallback;
}

location @fallback {
    rewrite ^ / last;  # ← Redirects back to location /
}

# Result: Infinite loop
# Fix: Remove 'last' flag or use different fallback
```

---

## 5. Mental Models

### The Airport Security Analogy

**NGINX Request Processing = Airport Security Checkpoints**

```
Passenger (HTTP Request) Journey Through Airport (NGINX):

Checkpoint 1: Check-in Counter (Server Rewrite Phase)
  Task: Verify ticket, update booking if needed
  NGINX: Rewrite URI if server-level rules match
  Example: Upgrade ticket from economy to business
  NGINX Example: Rewrite /old-api to /new-api

Checkpoint 2: Security Scanner (Find Config Phase)
  Task: Determine which security line (location)
  NGINX: Match request URI to location blocks
  Example: Business class → Fast track, Economy → Regular
  NGINX Example: /api/* → API location, /static/* → Static location

Checkpoint 3: Document Check (Access Phase)
  Task: Verify passport, visa, boarding pass
  NGINX: Check IP allow/deny, authentication
  Example: Invalid passport → Denied entry
  NGINX Example: IP not in whitelist → 403 Forbidden

Checkpoint 4: Additional Screening (Preaccess Phase)
  Task: Random selection, suspicious behavior check
  NGINX: Rate limiting, connection limiting
  Example: Too many passengers at once → Wait in line
  NGINX Example: Too many requests → 503 Service Unavailable

Checkpoint 5: Gate (Try Files Phase)
  Task: Check if flight exists, gate open
  NGINX: Check if file exists, alternative locations
  Example: Flight cancelled → Alternative flight
  NGINX Example: File not found → Try index.html

Checkpoint 6: Boarding (Content Phase)
  Task: Board the airplane
  NGINX: Generate response (static file, proxy, etc.)
  Example: Walk through jet bridge to seat
  NGINX Example: Serve file or proxy to backend

Checkpoint 7: In-flight Service (Filter Phase)
  Task: Meals, entertainment, comfort
  NGINX: Compress, add headers, modify content
  Example: Meal service → Entertainment → Landing prep
  NGINX Example: Gzip → Add headers → Send response

Each checkpoint is mandatory
Order is strict (can't board before security)
Failure at any checkpoint → Journey ends (error response)
```

### The Assembly Line Analogy

**Request Processing = Manufacturing Assembly Line**

```
Raw Material (HTTP Request) → Finished Product (HTTP Response)

Station 1: Quality Control (Server Rewrite)
  Task: Inspect raw material, possibly modify
  Worker: Checks if material meets specs
  NGINX: Checks server-level rewrites
  Example: Wrong material → Replace with correct one
  
Station 2: Routing (Find Config)
  Task: Send to appropriate assembly line
  Worker: Reads order, routes to correct station
  NGINX: Location matching determines handler
  Example: Bicycle parts → Bicycle line, Car parts → Car line

Station 3: Modification (Location Rewrite)
  Task: Adjust specifications for this line
  Worker: Fine-tune dimensions
  NGINX: Location-level rewrites
  Example: Adjust size based on final product

Station 4: Access Control (Preaccess/Access)
  Task: Verify authorization to proceed
  Worker: Check worker credentials, production limits
  NGINX: Rate limiting, authentication
  Example: Unauthorized worker → Stop production

Station 5: Assembly (Try Files/Content)
  Task: Build the product
  Worker: Assemble components
  NGINX: Generate content (file, proxy, etc.)
  Example: Bolt parts together

Station 6: Finishing (Filter Chain)
  Task: Paint, polish, package
  Workers: Multiple finishing steps
  NGINX: Compression, headers, modifications
  Example: Paint → Polish → Wrap → Box

Station 7: Shipping (Output)
  Task: Send to customer
  Worker: Load onto truck
  NGINX: Send response to client

Each station depends on previous
Order cannot change
Stopping at any station → Defective product (error)
Multiple workers at finishing (multiple filters)
```

---

## 6. Key Takeaways

### Request Processing Phases

```
1. Server Rewrite: Modify URI before location matching
2. Find Config: Match URI to location block
3. Location Rewrite: Modify URI within location
4. Post-Rewrite: Check for loops
5. Preaccess: Rate limiting, connection limits
6. Access: IP control, authentication
7. Post-Access: Verify access results
8. Try Files: Check file existence
9. Content: Generate response
10. Filter: Modify response
11. Log: Write access logs
```

### Location Matching Priority

```
1. Exact (=): Highest priority
2. Priority Prefix (^~): Skips regex
3. Regex (~, ~*): First match wins
4. Prefix: Longest match wins
```

### Rewrite Flags

```
last: Restart location matching (new search)
break: Stay in current location (stop rewrites)
redirect: 302 temporary redirect
permanent: 301 permanent redirect
```

### Module Types

```
Handler: Generate content (only one executes)
Filter: Modify content (multiple execute in chain)
Access: Control access (multiple can execute)
```

### Performance Best Practices

```
✓ Use return instead of rewrite for simple redirects
✓ Prefix matches faster than regex
✓ Limit regex location blocks
✓ Use ^~ to prevent regex checking
✓ Avoid complex if conditions
✓ Use map for complex conditional logic
```

### Common Pitfalls

```
❌ Using if with proxy_pass or root
❌ Complex regex in locations
❌ Rewrite loops (use break/last correctly)
❌ Multiple content handlers in one location
❌ Assuming directives execute sequentially
❌ Not understanding phase order
```

### Debugging Tips

```
☑ Enable rewrite_log for rewrite debugging
☑ Use return 200 "test" to test location matching
☑ Check error_log for phase issues
☑ Test one directive at a time
☑ Understand which phase each directive belongs to
☑ Use named locations for cleaner logic
☑ Prefer simple configurations over complex ones
```

**Understanding NGINX's core architecture and request processing phases is fundamental to writing correct, efficient configurations. Master the phase order, location matching precedence, and module interactions to harness NGINX's full power.**

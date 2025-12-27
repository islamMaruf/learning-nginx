# Virtual Hosts & Static Content: Serving Multiple Sites and Files

## 1. Concept Overview

### What are Virtual Hosts?

**Virtual hosts** (called **server blocks** in NGINX) allow a single NGINX instance to serve multiple websites or applications from one server. Each virtual host is identified by domain name, IP address, or port, enabling efficient resource utilization and simplified hosting architecture.

**The Traditional vs Virtual Host Approach**:

```
Traditional (One Server Per Site):
  
  Website A (example.com):
    - Dedicated Server 1
    - IP: 192.168.1.10
    - Cost: $50/month
  
  Website B (blog.com):
    - Dedicated Server 2
    - IP: 192.168.1.11
    - Cost: $50/month
  
  Website C (shop.com):
    - Dedicated Server 3
    - IP: 192.168.1.12
    - Cost: $50/month
  
  Total Cost: $150/month
  Resource Waste: Each server underutilized

Virtual Hosts (Multiple Sites Per Server):
  
  Single Server:
    - IP: 192.168.1.10
    - NGINX serves all three sites
    - Cost: $50/month
    
  Server Block 1: example.com
  Server Block 2: blog.com
  Server Block 3: shop.com
  
  Total Cost: $50/month
  Savings: 67%
  Efficiency: High (shared resources)
```

**How Virtual Hosts Work**:

```
Client Request Flow:

Step 1: DNS Resolution
  Client: "What's the IP for example.com?"
  DNS: "192.168.1.10"
  
Step 2: HTTP Request
  Client → 192.168.1.10:80
  HTTP Headers:
    GET / HTTP/1.1
    Host: example.com  ← Key header!
  
Step 3: NGINX Processing
  Receive connection on port 80
  Read Host header: "example.com"
  Match against server_name directives:
    server_name example.com;  ← Match!
  
Step 4: Serve Content
  Use configuration for example.com server block
  Return appropriate content
```

### Static Content Serving

**Static vs Dynamic Content**:

```
Static Content:
  Definition: Files that don't change per request
  Examples:
    - HTML files
    - CSS stylesheets
    - JavaScript files
    - Images (JPG, PNG, GIF)
    - Videos
    - PDFs
    - Fonts
  
  Characteristics:
    ✓ Same for all users
    ✓ Can be cached aggressively
    ✓ Fast to serve (read from disk)
    ✓ No processing required
  
  NGINX Serving:
    Request: GET /images/logo.png
    NGINX: Read file from disk
    Response: Send file content
    Speed: Microseconds

Dynamic Content:
  Definition: Generated per request
  Examples:
    - User profiles (different per user)
    - Shopping carts
    - Search results
    - Real-time data
  
  Characteristics:
    ✗ Unique per request/user
    ✗ Limited caching
    ✗ Requires processing
    ✗ Database queries
  
  NGINX Role:
    Request: GET /api/user/profile
    NGINX: Proxy to application server
    App: Query database, process
    Response: Generated HTML/JSON
    Speed: Milliseconds to seconds
```

**Why NGINX Excels at Static Content**:

```
NGINX Advantages:

1. Zero-Copy sendfile():
   Traditional: Read file → Buffer → Network
   NGINX: Direct kernel → Network (faster)

2. Efficient File Caching:
   Frequently accessed files cached in memory
   Subsequent requests: No disk I/O

3. Asynchronous I/O:
   Non-blocking reads
   Single worker handles 10,000+ requests

4. Compression on-the-fly:
   Gzip/Brotli compression
   Reduce bandwidth usage

5. Range Requests:
   Resume downloads
   Video streaming support

Performance:
  Apache: ~1,000 req/s for static files
  NGINX: ~10,000+ req/s for static files
  10x improvement for static workloads!
```

---

## 2. Core Theory

### Server Block Matching Logic

**Server Selection Algorithm**:

```nginx
# Multiple server blocks listening on same port

server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example;
}

server {
    listen 80;
    server_name blog.example.com;
    root /var/www/blog;
}

server {
    listen 80 default_server;
    server_name _;
    return 444;  # Close connection
}
```

**Matching Process**:

```
Request: GET / HTTP/1.1
         Host: example.com

Step 1: Find listening sockets
  Check: listen 80;
  Found: 3 server blocks listening on port 80

Step 2: Exact match
  Compare Host header: "example.com"
  Against server_name: example.com www.example.com
  Result: EXACT MATCH on "example.com"
  Selected: First server block

Step 3: Serve content
  Use root: /var/www/example
  Serve: /var/www/example/index.html
```

**Server Name Priority**:

```
Priority Order (Highest to Lowest):

1. Exact match:
   server_name example.com;
   Host: example.com → MATCH

2. Wildcard at start:
   server_name *.example.com;
   Host: blog.example.com → MATCH
   Host: www.blog.example.com → MATCH

3. Wildcard at end:
   server_name example.*;
   Host: example.com → MATCH
   Host: example.org → MATCH

4. Regex match (must start with ~):
   server_name ~^www\d+\.example\.com$;
   Host: www1.example.com → MATCH
   Host: www2.example.com → MATCH

5. Default server:
   listen 80 default_server;
   No match → Use this server block
```

**Multiple Matches**:

```nginx
# If multiple server blocks could match

server {
    listen 80;
    server_name example.com;  # Exact
    return 200 "Exact match\n";
}

server {
    listen 80;
    server_name *.example.com;  # Wildcard
    return 200 "Wildcard match\n";
}

# Request: Host: example.com
# Result: "Exact match" (exact has priority)

# Request: Host: www.example.com
# Matches: *.example.com wildcard
# Result: "Wildcard match"
```

### Static File Serving Mechanics

**File Location Resolution**:

```nginx
server {
    server_name example.com;
    root /var/www/html;
    
    location /images/ {
        root /var/www;
    }
    
    location /downloads/ {
        alias /data/files/;
    }
}
```

**root vs alias**:

```
Using root:
  Directive: root /var/www/html;
  Request: GET /images/logo.png
  File path: /var/www/html + /images/logo.png
            = /var/www/html/images/logo.png

  Request: GET /css/style.css
  File path: /var/www/html + /css/style.css
            = /var/www/html/css/style.css

Using alias:
  Directive: alias /data/files/;
  Location: /downloads/
  Request: GET /downloads/document.pdf
  File path: /data/files/ + document.pdf  (drops /downloads/)
            = /data/files/document.pdf
  
  Note: alias replaces location path
        root appends location path

Critical Difference:
  root: Appends full request URI
  alias: Replaces location part of URI
```

**Index Files**:

```nginx
location / {
    root /var/www/html;
    index index.html index.htm default.html;
}
```

**Index Processing**:

```
Request: GET /
Root: /var/www/html

Step 1: Check for directory
  Path: /var/www/html/
  Result: Is directory

Step 2: Try index files (in order)
  Try: /var/www/html/index.html
    Result: Exists! → Serve this file
  
  (If not found, continue:)
  Try: /var/www/html/index.htm
  Try: /var/www/html/default.html
  
  (If none found:)
  Result: 403 Forbidden or autoindex (if enabled)

Request: GET /docs/
  Try: /var/www/html/docs/index.html
  Try: /var/www/html/docs/index.htm
  ...
```

### MIME Types

**MIME Type Mapping**:

```nginx
http {
    include mime.types;  # Load default MIME types
    default_type application/octet-stream;
}
```

**Default mime.types Content** (`/etc/nginx/mime.types`):

```
types {
    text/html                             html htm shtml;
    text/css                              css;
    text/javascript                       js;
    
    image/jpeg                            jpeg jpg;
    image/png                             png;
    image/gif                             gif;
    image/webp                            webp;
    
    application/pdf                       pdf;
    application/json                      json;
    
    video/mp4                             mp4;
    audio/mpeg                            mp3;
    
    application/octet-stream              bin exe dll;
}
```

**How MIME Types Work**:

```
Request: GET /style.css

Step 1: File Lookup
  Path: /var/www/html/style.css
  Result: File found

Step 2: Determine MIME Type
  Extension: .css
  MIME Map: text/css

Step 3: Response Headers
  HTTP/1.1 200 OK
  Content-Type: text/css
  Content-Length: 1234
  
  [CSS content]

Browser Behavior:
  Sees: Content-Type: text/css
  Action: Apply as stylesheet

Without Correct MIME Type:
  Content-Type: text/plain
  Browser: Display as text (not apply styles)
```

**Custom MIME Types**:

```nginx
http {
    include mime.types;
    
    types {
        application/vnd.company.format    .custom;
        application/x-proprietary         .prop;
    }
}
```

### File Serving Optimizations

**sendfile Optimization**:

```nginx
http {
    sendfile on;
    tcp_nopush on;
}
```

**How sendfile Works**:

```
Without sendfile (Traditional):
  1. Read file from disk → Kernel buffer
  2. Copy kernel buffer → Application buffer (NGINX)
  3. Copy application buffer → Kernel socket buffer
  4. Send kernel socket buffer → Network

  Copies: 3
  Context switches: 4
  User space involvement: Yes

With sendfile (Zero-Copy):
  1. Read file from disk → Kernel buffer
  2. Send kernel buffer → Network directly

  Copies: 0 (in application space)
  Context switches: 2
  User space involvement: Minimal

Performance:
  Without: ~1,000 req/s
  With: ~10,000 req/s
  10x improvement!
```

**tcp_nopush**:

```
Without tcp_nopush:
  Send response headers: Packet 1 (small)
  Send file chunk 1: Packet 2
  Send file chunk 2: Packet 3
  ...
  Total packets: Many small packets

With tcp_nopush:
  Buffer: Headers + file chunks
  Send: One large packet (or fewer packets)
  Total packets: Fewer, larger packets

Benefit:
  - Reduced network overhead
  - More efficient transmission
  - Lower latency
  - Better throughput
```

**File Caching** (`open_file_cache`):

```nginx
http {
    open_file_cache max=10000 inactive=60s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
}
```

**Cache Behavior**:

```
Configuration:
  max=10000: Cache up to 10,000 file descriptors
  inactive=60s: Remove if not accessed for 60 seconds
  valid=30s: Revalidate metadata every 30 seconds
  min_uses=2: Only cache if accessed 2+ times
  errors=on: Cache file not found errors

Example Flow:
  T=0: Request /logo.png (first time)
    Action: Open file, read metadata, serve
    Cache: Not cached yet (min_uses=2)
  
  T=5: Request /logo.png (second time)
    Action: Open file, read metadata, serve
    Cache: Add to cache (min_uses met)
  
  T=10: Request /logo.png (third time)
    Action: Use cached file descriptor (FAST!)
    No disk I/O for metadata
  
  T=70: (60s inactive expired)
    Action: Remove from cache
  
  Benefits:
    - No stat() system calls
    - No open() system calls
    - Direct file access
    - Microseconds instead of milliseconds
```

---

## 3. Practical Examples

### Example 1: Basic Virtual Host Setup

**Hosting Three Websites**:

```nginx
# Website 1: example.com
server {
    listen 80;
    server_name example.com www.example.com;
    
    root /var/www/example;
    index index.html;
    
    access_log /var/log/nginx/example.access.log;
    error_log /var/log/nginx/example.error.log;
}

# Website 2: blog.example.com
server {
    listen 80;
    server_name blog.example.com;
    
    root /var/www/blog;
    index index.html;
    
    access_log /var/log/nginx/blog.access.log;
    error_log /var/log/nginx/blog.error.log;
}

# Website 3: shop.example.com
server {
    listen 80;
    server_name shop.example.com;
    
    root /var/www/shop;
    index index.html index.htm;
    
    access_log /var/log/nginx/shop.access.log;
    error_log /var/log/nginx/shop.error.log;
}

# Default (catch-all) for unmatched domains
server {
    listen 80 default_server;
    server_name _;
    return 444;  # Close connection without response
}
```

**Directory Structure**:

```bash
/var/www/
├── example/
│   ├── index.html
│   ├── about.html
│   └── css/
│       └── style.css
├── blog/
│   ├── index.html
│   └── posts/
│       ├── post1.html
│       └── post2.html
└── shop/
    ├── index.html
    └── products/
        └── product1.html
```

**Testing**:

```bash
# Test example.com
curl -H "Host: example.com" http://localhost/
# Returns: /var/www/example/index.html

# Test blog.example.com
curl -H "Host: blog.example.com" http://localhost/
# Returns: /var/www/blog/index.html

# Test unknown domain
curl -H "Host: unknown.com" http://localhost/
# Returns: Connection closed (444)
```

### Example 2: Static File Server with Optimization

**High-Performance Static Server**:

```nginx
server {
    listen 80;
    server_name static.example.com;
    
    root /var/www/static;
    
    # Enable optimizations
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # File cache
    open_file_cache max=10000 inactive=60s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    # Serve images
    location ~* \.(jpg|jpeg|png|gif|webp|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }
    
    # Serve CSS/JS
    location ~* \.(css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }
    
    # Serve fonts
    location ~* \.(woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
        
        # CORS for fonts
        add_header Access-Control-Allow-Origin *;
    }
    
    # Serve videos with range support
    location ~* \.(mp4|webm|ogg)$ {
        expires 30d;
        add_header Cache-Control "public";
        mp4;  # Enable mp4 streaming
        access_log off;
    }
}
```

**Performance Characteristics**:

```
Optimizations Enabled:
  ✓ sendfile: Zero-copy file transfer
  ✓ tcp_nopush: Fewer packets
  ✓ tcp_nodelay: Low latency
  ✓ open_file_cache: No repeated file opens
  ✓ expires: Browser caching (1 year)
  ✓ access_log off: No logging overhead

Expected Performance:
  Concurrent Requests: 10,000+
  Throughput: 1-10 Gbps (network-limited)
  Latency: <1ms
  CPU Usage: <10%
```

### Example 3: Root vs Alias

**Understanding the Difference**:

```nginx
server {
    listen 80;
    server_name files.example.com;
    
    # Using root
    location /images/ {
        root /var/www;
        # Request: /images/logo.png
        # File: /var/www/images/logo.png
    }
    
    # Using alias
    location /downloads/ {
        alias /data/public/;
        # Request: /downloads/file.pdf
        # File: /data/public/file.pdf
    }
    
    # Common mistake with alias
    location /wrong {
        alias /data/files/;
        # Request: /wrong/doc.pdf
        # File: /data/files/doc.pdf
        # Problem: Works but confusing
    }
    
    # Correct alias usage (trailing slashes)
    location /correct/ {
        alias /data/files/;
        # Request: /correct/doc.pdf
        # File: /data/files/doc.pdf
        # Both location and alias have trailing /
    }
}
```

**Testing**:

```bash
# Setup directories
sudo mkdir -p /var/www/images
sudo mkdir -p /data/public
sudo mkdir -p /data/files

# Create test files
echo "Image content" | sudo tee /var/www/images/test.png
echo "Download content" | sudo tee /data/public/test.pdf
echo "File content" | sudo tee /data/files/doc.txt

# Test root
curl http://files.example.com/images/test.png
# Serves: /var/www/images/test.png

# Test alias
curl http://files.example.com/downloads/test.pdf
# Serves: /data/public/test.pdf

# Test alias without trailing slash (common error)
location /downloads {
    alias /data/public/;  # ← Trailing slash on alias
    # Problem: Inconsistent
    # Request: /downloads/file.pdf
    # NGINX tries: /data/public//file.pdf (double slash)
}

# Correct: Both have or both don't have trailing slash
location /downloads/ {
    alias /data/public/;  # Both have /
}
```

### Example 4: Wildcard Server Names

**Multiple Subdomain Handling**:

```nginx
# Catch all subdomains
server {
    listen 80;
    server_name *.example.com;
    
    root /var/www/subdomains;
    
    # Log which subdomain was accessed
    access_log /var/log/nginx/subdomains.log combined;
    
    location / {
        # Return subdomain name
        return 200 "You accessed: $host\n";
    }
}

# Specific subdomain (higher priority)
server {
    listen 80;
    server_name www.example.com;
    
    root /var/www/main;
    index index.html;
}

# Testing:
# www.example.com → Uses specific server block
# blog.example.com → Uses wildcard block
# api.example.com → Uses wildcard block
```

**Dynamic Subdomain Routing**:

```nginx
server {
    listen 80;
    server_name ~^(?<subdomain>.+)\.example\.com$;
    
    root /var/www/sites/$subdomain;
    index index.html;
    
    # Fallback if subdomain directory doesn't exist
    if (!-d /var/www/sites/$subdomain) {
        return 404 "Subdomain not found\n";
    }
}

# Directory structure:
# /var/www/sites/
# ├── blog/
# │   └── index.html
# ├── shop/
# │   └── index.html
# └── docs/
#     └── index.html

# Requests:
# blog.example.com → /var/www/sites/blog/index.html
# shop.example.com → /var/www/sites/shop/index.html
# nonexistent.example.com → 404
```

### Example 5: SPA (Single Page Application) Hosting

**React/Vue/Angular Setup**:

```nginx
server {
    listen 80;
    server_name app.example.com;
    
    root /var/www/spa/dist;
    index index.html;
    
    # Enable gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript;
    
    # Try files, fallback to index.html
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # Cache static assets aggressively
    location ~* \.(js|css|png|jpg|jpeg|gif|svg|ico|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # API proxying
    location /api/ {
        proxy_pass http://backend:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
    }
}
```

**Why try_files is Needed**:

```
SPA Routing Behavior:

Without try_files:
  User visits: http://app.example.com/
  NGINX serves: /var/www/spa/dist/index.html ✓
  
  User clicks link: /dashboard (client-side route)
  Browser URL: http://app.example.com/dashboard
  User refreshes page
  NGINX looks for: /var/www/spa/dist/dashboard
  Result: 404 Not Found ✗

With try_files $uri $uri/ /index.html:
  User visits: http://app.example.com/
  NGINX serves: /var/www/spa/dist/index.html ✓
  
  User clicks link: /dashboard
  Browser URL: http://app.example.com/dashboard
  User refreshes page
  NGINX tries:
    1. /var/www/spa/dist/dashboard (file) - not found
    2. /var/www/spa/dist/dashboard/ (directory) - not found
    3. /var/www/spa/dist/index.html - found! ✓
  React Router takes over, renders /dashboard ✓
```

### Example 6: Multi-Tenant Application

**Tenant Identification by Subdomain**:

```nginx
# Map subdomain to tenant ID
map $host $tenant_id {
    default "unknown";
    ~^tenant1\.app\.com$ "tenant1";
    ~^tenant2\.app\.com$ "tenant2";
    ~^tenant3\.app\.com$ "tenant3";
}

server {
    listen 80;
    server_name *.app.com;
    
    # Add tenant ID to request
    location / {
        proxy_pass http://backend;
        proxy_set_header X-Tenant-ID $tenant_id;
        proxy_set_header Host $host;
    }
}

# Backend receives:
# X-Tenant-ID: tenant1 (for tenant1.app.com)
# X-Tenant-ID: tenant2 (for tenant2.app.com)
```

---

## 4. Trade-offs & Pitfalls

### Root vs Alias Confusion

**Common Mistake**:

```nginx
# WRONG: Inconsistent trailing slashes
location /downloads {
    alias /data/files/;
}

# Request: /downloads/file.pdf
# Attempted file: /data/files//file.pdf
# Result: Might work, but inconsistent
```

**Correct Patterns**:

```nginx
# Pattern 1: Both have trailing slashes
location /downloads/ {
    alias /data/files/;
}

# Pattern 2: Neither has trailing slash
location /downloads {
    alias /data/files;
}

# Using root (simpler)
location /images/ {
    root /var/www;  # Serves /var/www/images/
}
```

**When to Use Each**:

```
Use root When:
  - Directory structure matches URL structure
  - /images/ URL → /var/www/images/ directory
  - Simpler configuration
  - Less error-prone

Use alias When:
  - Directory structure different from URL
  - /downloads/ URL → /data/public/ directory
  - Need to "remap" paths
  - Legacy directory structures
```

### Server Name Wildcards

**Wildcard Limitations**:

```nginx
# VALID wildcards
server_name *.example.com;      # ✓ Matches blog.example.com
server_name example.*;           # ✓ Matches example.com, example.org

# INVALID wildcards
server_name *.example.*;         # ✗ Error: Two wildcards
server_name sub.*.example.com;   # ✗ Error: Wildcard in middle
server_name *example.com;        # ✗ Error: No dot after wildcard

# Use regex for complex patterns
server_name ~^sub\d+\.example\.com$;  # ✓ Matches sub1.example.com, sub2.example.com
```

### Default Server Pitfalls

**Unintended Default Server**:

```nginx
# Configuration file 1: /etc/nginx/conf.d/site1.conf
server {
    listen 80;
    server_name site1.com;
    root /var/www/site1;
}

# Configuration file 2: /etc/nginx/conf.d/site2.conf
server {
    listen 80;
    server_name site2.com;
    root /var/www/site2;
}

# Problem: Which is default?
# Answer: First one alphabetically (site1.conf)
# Random domain → Serves site1.com

# Solution: Explicit default server
server {
    listen 80 default_server;
    server_name _;
    return 444;  # or return 403; or custom page
}
```

### Index File Performance

**Multiple Index Files**:

```nginx
# SLOW: Checks many files
location / {
    root /var/www/html;
    index index.html index.htm index.php default.html home.html index.shtml;
}

# For request /:
# Check: /var/www/html/index.html
# Check: /var/www/html/index.htm
# Check: /var/www/html/index.php
# ... (all 6 checks)

# FAST: Minimal index list
location / {
    root /var/www/html;
    index index.html;  # Only check one file
}
```

**Impact**:

```
6 index files:
  - 6 stat() system calls per directory request
  - Slower response time (0.5-1ms overhead)
  - More disk I/O

1 index file:
  - 1 stat() system call
  - Faster response (0.1ms overhead)
  - Less disk I/O

Recommendation:
  Use only index files that actually exist
  Standardize on one index filename
```

### File Serving Security

**Directory Traversal Prevention**:

```nginx
# VULNERABLE
location /files/ {
    alias /data/public/;
}

# Attack: /files../../../etc/passwd
# Without protection, could access: /data/public/../../../etc/passwd = /etc/passwd

# PROTECTED
location /files/ {
    alias /data/public/;
    
    # Reject suspicious paths
    if ($request_uri ~* "\.\./") {
        return 403;
    }
}

# Or better: Use root (automatically safe)
location /files/ {
    root /data/public;  # Serves /data/public/files/
}
```

**Denying Hidden Files**:

```nginx
location ~ /\. {
    deny all;
    access_log off;
}

# Prevents access to:
# /.git/
# /.env
# /.htaccess
# /.config
```

---

## 5. Mental Models

### The Apartment Building Analogy

**Virtual Hosts = Apartment Building**

```
Single Server = Apartment Building
  - One physical location (one IP address)
  - Multiple apartments (multiple websites)
  - One mailbox system (one NGINX instance)
  - Shared utilities (shared server resources)

Each Apartment (Server Block):
  - Unique apartment number (domain name)
  - Own interior (content directory)
  - Own rules (configuration directives)
  - Shared building entrance (port 80/443)

Mail Delivery (HTTP Requests):
  Postman arrives at building (request to server IP)
  Checks address on letter (Host header)
  Finds correct mailbox (server_name matching)
  Delivers to apartment (serves from correct root)

Building Manager (NGINX):
  Receives all visitors
  Checks visitor's destination
  Directs to correct apartment
  Maintains building efficiently

Visitor Flow:
  1. Visitor arrives: "I'm looking for Apartment 3B" (example.com)
  2. Manager checks register: server_name matching
  3. Manager directs: "Third floor, turn left" (root /var/www/example)
  4. Visitor enters apartment: content served

Default Apartment (Default Server):
  For visitors without clear destination
  Lobby or reject entry
  return 444 or custom "not found" page
```

### The Post Office Analogy

**Static Content = Post Office Box System**

```
File System = Post Office:
  - Organized boxes (directory structure)
  - Clear addresses (file paths)
  - Quick retrieval (fast file access)
  - No processing (direct delivery)

NGINX Worker = Postal Clerk:
  - Receives request (customer arrives)
  - Looks up address (file path)
  - Retrieves item (reads file)
  - Hands over (sends response)

File Caching = Frequently Accessed Boxes:
  Post Office:
    Popular boxes near counter
    Quick access
    No walking to back room
  
  NGINX:
    Frequently accessed files in memory
    No disk I/O
    Microsecond access

Index Files = Default Box Contents:
  Customer: "I want box 123" (directory request)
  Clerk: "Box 123 has multiple items, which one?"
  Default: "Give first item" (index.html)
  
  NGINX:
    Request: /
    Check: index.html, index.htm
    Serve: First found

MIME Types = Package Labels:
  Post Office:
    Fragile label → Handle carefully
    Express label → Priority delivery
  
  NGINX:
    .css → Content-Type: text/css
    .jpg → Content-Type: image/jpeg
    Browser knows how to handle

Sendfile = Direct Delivery:
  Without sendfile:
    1. Clerk walks to box (disk read)
    2. Brings package to counter (copy to buffer)
    3. Wraps for delivery (copy to socket)
    4. Customer receives (send to network)
  
  With sendfile:
    1. Clerk notes box location
    2. Direct delivery system activates
    3. Package goes directly to customer
    
  Faster, less handling
```

---

## 6. Key Takeaways

### Virtual Host Essentials

```
1. Server Block = Virtual Host
   One NGINX instance serves multiple sites

2. Server Name Matching Priority:
   Exact > Wildcard start > Wildcard end > Regex > Default

3. Always Define Default Server:
   Catch unmatched domains explicitly

4. Use Separate Logs:
   Per-site access and error logs

5. Host Header is Key:
   HTTP Host header determines routing
```

### Static Content Best Practices

```nginx
# Optimal Static File Server

server {
    listen 80;
    server_name static.example.com;
    root /var/www/static;
    
    # Performance optimizations
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # File caching
    open_file_cache max=10000 inactive=60s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    
    # Browser caching
    location ~* \.(jpg|jpeg|png|gif|css|js|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }
    
    # Security
    location ~ /\. {
        deny all;
    }
}
```

### Root vs Alias

```
root: Appends full request URI to path
  location /images/
  root /var/www;
  Request: /images/logo.png
  File: /var/www/images/logo.png

alias: Replaces location path
  location /images/
  alias /data/pics/;
  Request: /images/logo.png
  File: /data/pics/logo.png

Use root for: Standard directory structures
Use alias for: Path remapping
```

### Common Configurations

```nginx
# 1. Simple Static Site
server {
    listen 80;
    server_name example.com;
    root /var/www/html;
    index index.html;
}

# 2. SPA with API Proxy
server {
    listen 80;
    server_name app.example.com;
    root /var/www/spa;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    location /api/ {
        proxy_pass http://backend;
    }
}

# 3. Multiple Sites
server {
    listen 80;
    server_name site1.com;
    root /var/www/site1;
}

server {
    listen 80;
    server_name site2.com;
    root /var/www/site2;
}

server {
    listen 80 default_server;
    return 444;
}

# 4. Wildcard Subdomains
server {
    listen 80;
    server_name *.example.com;
    root /var/www/subdomains;
}
```

### Performance Checklist

```
☑ Enable sendfile
☑ Enable tcp_nopush
☑ Configure open_file_cache
☑ Set appropriate expires headers
☑ Disable access_log for static files
☑ Use gzip compression
☑ Minimize index file list
☑ Use CDN for truly static content
☑ Enable HTTP/2
☑ Optimize image sizes
```

### Security Checklist

```
☑ Deny access to hidden files (/.*)
☑ Validate file paths (prevent ../ traversal)
☑ Set appropriate file permissions
☑ Use default_server to catch unknown domains
☑ Limit allowed file types if needed
☑ Enable HTTPS (covered in later chapter)
☑ Set restrictive CORS headers
☑ Regular security updates
```

**Virtual hosts enable efficient multi-site hosting from a single NGINX instance. Optimized static file serving with sendfile, file caching, and proper MIME types delivers exceptional performance for static content workloads.**

# Caching: Storing and Serving Responses Efficiently

## 1. Concept Overview

### What is Caching?

**Caching** is the practice of storing copies of responses so that subsequent requests for the same content can be served faster without requiring backend processing. NGINX acts as a cache layer between clients and backend servers.

**The Fundamental Problem**:

```
Without Caching:

Request 1: GET /api/products
  Client → NGINX → Backend
  Backend: Query database (50ms)
  Backend: Process data (30ms)
  Backend: Format response (20ms)
  Total time: 100ms
  
Request 2: GET /api/products (same content)
  Client → NGINX → Backend
  Backend: Query database (50ms)
  Backend: Process data (30ms)
  Backend: Format response (20ms)
  Total time: 100ms
  
Request 3-1000: Same process repeated
  Total backend time: 100,000ms (100 seconds)
  Database queries: 1000
  Backend CPU: 100 seconds
  
Problems:
  - Redundant work (same data processed 1000 times)
  - High backend load
  - Slow responses
  - Database bottleneck
  - Wasted resources
```

**With Caching**:

```
Request 1: GET /api/products
  Client → NGINX → Check cache → MISS
  NGINX → Backend
  Backend: Query + process + format (100ms)
  NGINX: Store response in cache
  NGINX → Client: Response (100ms total)

Request 2: GET /api/products
  Client → NGINX → Check cache → HIT
  NGINX → Client: Serve from cache (1ms)
  Backend: Not contacted
  
Request 3-1000: All cache hits
  Total time: 999ms (vs 100,000ms)
  Backend contacted: Once
  Database queries: 1
  Performance improvement: 100× faster
```

### Why Caching Matters

**Performance Benefits**:

```
Latency Reduction:
  Cache hit: 1-5ms (memory/disk read)
  Backend request: 50-500ms (network + processing)
  
  Improvement: 10-500× faster response

Throughput Increase:
  Without cache: 1000 req/sec (backend limit)
  With cache (95% hit rate):
    - Cached: 950 req/sec served instantly
    - Backend: 50 req/sec
    - Total: 1000 req/sec with 95% backend capacity free
  
  Can handle 20× more traffic with same backend
```

**Cost Savings**:

```
Infrastructure Costs:

Scenario: 10,000 requests/second
  Without caching:
    Backend servers needed: 100 (at 100 req/sec each)
    Cost: $5,000/month
  
  With caching (90% hit rate):
    Backend load: 1,000 req/sec
    Backend servers needed: 10
    Cost: $500/month
    
  Savings: $4,500/month (90% reduction)
```

**Backend Protection**:

```
Traffic Spike Protection:

Normal traffic: 1,000 req/sec
Black Friday: 50,000 req/sec (50× spike)

Without cache:
  All 50,000 → Backend
  Backend overwhelmed
  Service degradation/crash

With cache (80% hit rate):
  40,000 req/sec: Cache hits (handled)
  10,000 req/sec: Backend (10× normal but manageable)
  Service remains stable
```

### Types of Content to Cache

**Highly Cacheable**:

```
Static Content:
  - Images (jpg, png, gif, svg)
  - CSS files
  - JavaScript files
  - Fonts
  - Documents (PDF, etc.)
  
  Characteristics:
    - Rarely changes
    - Same for all users
    - Large files
    - Frequent access
    
  Cache duration: Hours to days
  Example: logo.png cached for 30 days

API Responses (Read-Only):
  - Product lists
  - Category data
  - Public profile information
  - Search results
  - Geographic data
  
  Characteristics:
    - Changes infrequently
    - Same for all users
    - Expensive to generate
    
  Cache duration: Minutes to hours
  Example: Product list cached for 5 minutes

Generated HTML:
  - Blog posts
  - Documentation pages
  - Marketing pages
  - News articles
  
  Characteristics:
    - Content rarely changes
    - Same for all users
    - Template rendering expensive
    
  Cache duration: Minutes to hours
```

**Moderately Cacheable**:

```
Personalized Content:
  - User dashboards
  - Shopping carts
  - Recommendation feeds
  
  Characteristics:
    - Different per user
    - Changes occasionally
    - Can tolerate slight staleness
    
  Cache duration: Seconds to minutes
  Cache key: Include user ID
  Example: Dashboard cached for 30 seconds per user

Time-Sensitive Data:
  - Stock prices
  - Weather data
  - Sports scores
  
  Characteristics:
    - Changes frequently
    - Short staleness acceptable
    - High request volume
    
  Cache duration: Seconds
  Example: Stock price cached for 10 seconds
```

**Not Cacheable**:

```
Dynamic/Personal Content:
  - Authentication tokens
  - CSRF tokens
  - Session-specific data
  - Real-time updates
  
Private/Sensitive Data:
  - Personal information
  - Payment details
  - Private messages
  - Medical records
  
Mutable Operations:
  - POST requests (creating data)
  - PUT requests (updating data)
  - DELETE requests
  - Any operation that changes state
```

### Cache Effectiveness Metrics

**Hit Rate**:

```
Formula:
  Hit Rate = Cache Hits / Total Requests × 100%

Example:
  Total requests: 10,000
  Cache hits: 8,500
  Cache misses: 1,500
  Hit rate: 85%

Interpretation:
  90-95%: Excellent (most requests cached)
  75-90%: Good (significant caching benefit)
  50-75%: Moderate (some benefit, can improve)
  <50%: Poor (caching not effective)

Factors Affecting Hit Rate:
  - Cache size (larger = more content cached)
  - Cache duration (longer = more hits)
  - Content variability (less variation = more hits)
  - Traffic patterns (repeat visitors = more hits)
```

**Byte Hit Rate**:

```
Formula:
  Byte Hit Rate = Bytes Served from Cache / Total Bytes × 100%

Why It Matters:
  Request hit rate doesn't account for response size
  
Example:
  Scenario 1: 90% request hit rate
    - 90 requests: Small JSON (1 KB each) - Cached
    - 10 requests: Video files (100 MB each) - Not cached
    - Byte hit rate: 0.9% (most bytes from backend!)
  
  Scenario 2: 90% byte hit rate
    - 10 requests: Small JSON - Not cached
    - 90 requests: Large files - Cached
    - Actual bandwidth savings significant

Both metrics needed for complete picture
```

---

## 2. Core Theory

### Cache Architecture

**NGINX Cache Structure**:

```
Components:

1. Cache Zone (Shared Memory):
   - Stores cache metadata
   - Cache keys and locations
   - Size: 1MB per ~8,000 keys
   
2. Cache Storage (Disk):
   - Stores actual cached content
   - Organized in directory hierarchy
   - Size: GBs typically

3. Cache Manager Process:
   - Runs periodically
   - Enforces cache size limits
   - Removes expired content
   - Runs once per minute

4. Cache Loader Process:
   - Runs at startup
   - Loads cache metadata into memory
   - Validates cached files
```

**Cache Directory Structure**:

```
Configuration:
  proxy_cache_path /var/cache/nginx
                   levels=1:2
                   keys_zone=my_cache:10m
                   max_size=10g;

Directory Layout:
  /var/cache/nginx/
    ├── 3/
    │   └── a7/
    │       └── e8f9a7d3c... (cached file)
    ├── 5/
    │   ├── 2b/
    │   │   └── 4e3f2b5c... (cached file)
    │   └── f1/
    │       └── c7a1f1e9... (cached file)
    └── ...

levels=1:2 means:
  - 1st level: 1 character (16 directories: 0-9, a-f)
  - 2nd level: 2 characters (256 directories: 00-ff)
  - Total: 16 × 256 = 4,096 subdirectories
  
Purpose:
  Avoid too many files in single directory
  Filesystem performance degrades with many files
  Distributed structure maintains performance
```

### Cache Key

**What is a Cache Key?**

The cache key uniquely identifies a cached item. Same key = same cached content.

**Default Cache Key**:
```
$scheme$proxy_host$request_uri

Example URLs and Keys:
  URL: http://backend/api/users?page=1
  Key: httpbackend/api/users?page=1
  
  URL: http://backend/api/users?page=2
  Key: httpbackend/api/users?page=2
  (Different key = separate cache entry)
  
  URL: https://backend/api/users?page=1
  Key: httpsbackend/api/users?page=1
  (Different scheme = different key)
```

**Custom Cache Keys**:

```nginx
# Include query parameters
proxy_cache_key "$scheme$request_method$host$request_uri";

# Ignore query parameter order
proxy_cache_key "$scheme$request_method$host$uri$is_args$args";

# Include specific headers (language, currency)
proxy_cache_key "$scheme$host$request_uri$http_accept_language$cookie_currency";

# User-specific caching
proxy_cache_key "$scheme$host$request_uri$cookie_user_id";

# Ignore certain query parameters
set $cache_uri $request_uri;
if ($request_uri ~ "^([^?]*)\?.*$") {
    set $cache_uri $1;  # Remove query string
}
proxy_cache_key "$scheme$host$cache_uri";
```

**Cache Key Impact**:

```
Example: Product List API

Cache Key: $request_uri (includes all params)
  Request 1: /products?sort=price&page=1
    Cache key: /products?sort=price&page=1
  Request 2: /products?page=1&sort=price
    Cache key: /products?page=1&sort=price
    Different key! → Cache MISS (same data, different cache entry)
  
  Problem: Duplicate cache entries

Cache Key: $uri (ignores params)
  Request 1: /products?sort=price&page=1
    Cache key: /products
  Request 2: /products?page=1&sort=price
    Cache key: /products
    Same key → Cache HIT
  Request 3: /products?page=2
    Cache key: /products
    Same key → Cache HIT
    Problem: Wrong page returned!

Cache Key: "$uri?sort=$arg_sort&page=$arg_page" (normalized)
  Request 1: /products?sort=price&page=1
    Cache key: /products?sort=price&page=1
  Request 2: /products?page=1&sort=price
    Cache key: /products?sort=price&page=1
    Same key → Cache HIT (correct!)

Lesson: Cache key design critical for correctness
```

### Cache Validity and Expiration

**How Long to Cache?**

```
Cache Validity determined by:
  1. Cache-Control headers from backend
  2. Expires headers from backend
  3. NGINX proxy_cache_valid directive

Priority:
  Backend headers > NGINX configuration
  (Unless proxy_ignore_headers configured)
```

**Backend Cache Headers**:

```
Response Headers from Backend:

Cache-Control: max-age=3600
  → Cache for 3600 seconds (1 hour)

Cache-Control: max-age=3600, must-revalidate
  → Cache for 1 hour, then revalidate with backend

Cache-Control: no-cache
  → Always revalidate with backend (conditional requests)

Cache-Control: no-store
  → Do not cache at all

Cache-Control: private
  → Do not cache in shared cache (NGINX)

Expires: Wed, 21 Oct 2024 07:28:00 GMT
  → Cache until this timestamp
```

**NGINX Cache Configuration**:

```nginx
proxy_cache_valid 200 301 302 60m;  # 60 minutes for successful responses
proxy_cache_valid 404 10m;          # 10 minutes for not found
proxy_cache_valid any 5m;           # 5 minutes for all other responses

Applies when:
  - Backend doesn't send Cache-Control or Expires
  - Or when proxy_ignore_headers is set

Example:
  Backend returns: 200 OK (no cache headers)
  NGINX caches: 60 minutes (from proxy_cache_valid)
```

**Cache Revalidation**:

```
Conditional Requests (ETag):

Initial Request:
  Client → NGINX → Backend
  Backend response:
    HTTP/1.1 200 OK
    ETag: "abc123"
    Last-Modified: Mon, 01 Jan 2024 00:00:00 GMT
    Content: [data]
  
  NGINX: Caches response with ETag

Revalidation (after expiry):
  Client → NGINX → Cache expired → Backend
  NGINX → Backend:
    GET /resource HTTP/1.1
    If-None-Match: "abc123"
  
  Backend checks: ETag still "abc123" (unchanged)
  Backend response:
    HTTP/1.1 304 Not Modified
  
  NGINX: Updates cache expiry, serves cached content
  Benefit: No content transfer (bandwidth saved)

Changed Content:
  If content changed:
    Backend: New ETag "def456"
    Backend response:
      HTTP/1.1 200 OK
      ETag: "def456"
      Content: [new data]
    
    NGINX: Updates cache with new content
```

### Cache Locking

**The Thundering Herd Problem**:

```
Scenario: Popular API endpoint, cache expires

Without Cache Locking:
  T=0: Cache expires
  T=1: Request 1 arrives → Cache MISS → Backend request 1
  T=2: Request 2 arrives → Cache MISS → Backend request 2
  T=3: Request 3 arrives → Cache MISS → Backend request 3
  ...
  T=100: Request 100 arrives → Cache MISS → Backend request 100
  
  Result: 100 simultaneous backend requests
  Backend overload!

With Cache Locking:
  T=0: Cache expires
  T=1: Request 1 arrives → Cache MISS → Acquires lock → Backend request 1
  T=2: Request 2 arrives → Cache MISS → Waits for lock
  T=3: Request 3 arrives → Cache MISS → Waits for lock
  ...
  T=105: Request 1 completes → Updates cache → Releases lock
  T=106: Requests 2-100 → Cache HIT (from request 1)
  
  Result: Only 1 backend request
  Backend protected!
```

**Configuration**:

```nginx
proxy_cache_lock on;
proxy_cache_lock_timeout 5s;
proxy_cache_lock_age 5s;

Behavior:
  proxy_cache_lock on:
    - First request: Gets lock, contacts backend
    - Subsequent requests: Wait for lock (cache to be populated)
  
  proxy_cache_lock_timeout 5s:
    - Wait maximum 5 seconds for lock
    - If timeout: Make own backend request
    
  proxy_cache_lock_age 5s:
    - If lock held > 5 seconds
    - Allow another request to make backend call
    - Prevents single slow request blocking all others
```

### Cache Bypass and Purging

**Cache Bypass**:

```nginx
# Bypass cache for specific conditions

# Admin users don't get cached responses
set $skip_cache 0;
if ($http_cookie ~* "role=admin") {
    set $skip_cache 1;
}

location / {
    proxy_cache_bypass $skip_cache;  # Skip serving from cache
    proxy_no_cache $skip_cache;      # Skip storing in cache
    proxy_pass http://backend;
}

# Bypass cache with query parameter
if ($arg_nocache = "1") {
    set $skip_cache 1;
}

# Bypass for POST requests (don't cache mutations)
if ($request_method = POST) {
    set $skip_cache 1;
}
```

**Cache Purging**:

```
Methods to Purge Cache:

1. Time-Based (Automatic):
   Cache expires based on proxy_cache_valid
   No manual intervention
   
2. Wildcard Purge (Commercial NGINX Plus):
   curl -X PURGE http://example.com/api/*
   Removes all /api/* entries
   
3. Specific Key Purge (NGINX Plus):
   curl -X PURGE http://example.com/api/products/123
   Removes specific cached item
   
4. Module-Based (Open Source):
   Install ngx_cache_purge module
   
   location ~ /purge(/.*) {
       proxy_cache_purge my_cache $scheme$host$1;
   }
   
   Usage:
     curl http://example.com/purge/api/products/123
   
5. Manual (File System):
   rm -rf /var/cache/nginx/*
   Clears entire cache
   Nuclear option
```

---

## 3. Practical Examples

### Example 1: Basic Proxy Caching

**Simple API Caching**:

```nginx
http {
    # Define cache path and zone
    proxy_cache_path /var/cache/nginx/api_cache
                     levels=1:2
                     keys_zone=api_cache:10m
                     max_size=1g
                     inactive=60m;
    
    upstream api_backend {
        server 127.0.0.1:3000;
    }
    
    server {
        listen 80;
        server_name api.example.com;
        
        location /api/ {
            proxy_pass http://api_backend;
            
            # Enable caching
            proxy_cache api_cache;
            
            # Cache key
            proxy_cache_key "$scheme$request_method$host$request_uri";
            
            # Cache validity
            proxy_cache_valid 200 10m;
            proxy_cache_valid 404 1m;
            
            # Add header showing cache status
            add_header X-Cache-Status $upstream_cache_status;
            
            # Proxy headers
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

**Testing**:

```bash
# First request - Cache MISS
curl -I http://api.example.com/api/users
# X-Cache-Status: MISS

# Second request - Cache HIT
curl -I http://api.example.com/api/users
# X-Cache-Status: HIT

# After 10 minutes - Cache EXPIRED, becomes MISS again
```

### Example 2: Selective Caching

**Cache Only GET Requests**:

```nginx
location /api/ {
    proxy_pass http://api_backend;
    proxy_cache api_cache;
    
    # Only cache GET and HEAD requests
    proxy_cache_methods GET HEAD;
    
    # Don't cache based on conditions
    set $skip_cache 0;
    
    # Don't cache POST/PUT/DELETE
    if ($request_method !~ ^(GET|HEAD)$) {
        set $skip_cache 1;
    }
    
    # Don't cache if authorization header present
    if ($http_authorization != "") {
        set $skip_cache 1;
    }
    
    # Don't cache if nocache cookie set
    if ($http_cookie ~* "nocache") {
        set $skip_cache 1;
    }
    
    proxy_cache_bypass $skip_cache;
    proxy_no_cache $skip_cache;
    
    # Cache configuration
    proxy_cache_valid 200 5m;
    add_header X-Cache-Status $upstream_cache_status;
}
```

**Behavior**:

```
GET /api/products
  → Cached (5 minutes)

POST /api/products
  → Not cached (mutation operation)

GET /api/products (with Authorization header)
  → Not cached (authenticated request)

GET /api/products (with nocache cookie)
  → Not cached (explicit bypass)
```

### Example 3: User-Specific Caching

**Per-User Cache**:

```nginx
location /api/dashboard {
    proxy_pass http://api_backend;
    proxy_cache api_cache;
    
    # Include user ID in cache key
    proxy_cache_key "$scheme$host$request_uri$cookie_user_id";
    
    # Cache validity
    proxy_cache_valid 200 30s;
    
    # Must have user_id cookie
    set $cacheable 1;
    if ($cookie_user_id = "") {
        set $cacheable 0;
    }
    
    proxy_cache_bypass $cacheable = "0";
    proxy_no_cache $cacheable = "0";
    
    add_header X-Cache-Status $upstream_cache_status;
}
```

**Behavior**:

```
User A (user_id=123):
  GET /api/dashboard
  Cache key: http://example.com/api/dashboard123
  Cached separately for user A
  
User B (user_id=456):
  GET /api/dashboard
  Cache key: http://example.com/api/dashboard456
  Cached separately for user B
  
Each user has their own cached version
Updates for user A don't affect user B's cache
```

### Example 4: Static Asset Caching

**Aggressive Static File Caching**:

```nginx
http {
    # Separate cache for static assets
    proxy_cache_path /var/cache/nginx/static_cache
                     levels=1:2
                     keys_zone=static_cache:100m
                     max_size=10g
                     inactive=30d;
    
    server {
        listen 80;
        server_name cdn.example.com;
        
        # Images
        location ~* \.(jpg|jpeg|png|gif|ico|svg)$ {
            proxy_pass http://origin_server;
            proxy_cache static_cache;
            proxy_cache_valid 200 30d;
            
            # Ignore backend cache headers
            proxy_ignore_headers Cache-Control Expires;
            
            # Add cache headers for client
            expires 30d;
            add_header Cache-Control "public, immutable";
            add_header X-Cache-Status $upstream_cache_status;
        }
        
        # CSS and JavaScript
        location ~* \.(css|js)$ {
            proxy_pass http://origin_server;
            proxy_cache static_cache;
            proxy_cache_valid 200 7d;
            
            expires 7d;
            add_header Cache-Control "public";
            add_header X-Cache-Status $upstream_cache_status;
        }
        
        # Fonts
        location ~* \.(woff|woff2|ttf|eot)$ {
            proxy_pass http://origin_server;
            proxy_cache static_cache;
            proxy_cache_valid 200 90d;
            
            expires 90d;
            add_header Cache-Control "public, immutable";
            add_header X-Cache-Status $upstream_cache_status;
        }
    }
}
```

**Benefits**:

```
First Request (MISS):
  Client → NGINX → Origin Server
  Download: 500ms
  Store in cache
  
Subsequent 1,000,000 Requests (HIT):
  Client → NGINX → Serve from cache
  Response time: 1ms each
  Origin not contacted
  
Bandwidth Savings:
  Without cache: 1,000,000 × 500ms = 138 hours origin CPU
  With cache: 1 × 500ms = 0.5 seconds origin CPU
  Savings: 99.9999%
```

### Example 5: Cache with Stale Content

**Serve Stale on Error**:

```nginx
location /api/ {
    proxy_pass http://api_backend;
    proxy_cache api_cache;
    proxy_cache_valid 200 5m;
    
    # Serve stale content if backend errors
    proxy_cache_use_stale error timeout http_500 http_502 http_503 http_504;
    
    # Allow serving stale for up to 1 hour
    proxy_cache_background_update on;
    proxy_cache_revalidate on;
    
    # Stale content limits
    # proxy_cache_stale_while_revalidate 60s;
    # proxy_cache_stale_if_error 1h;
    
    add_header X-Cache-Status $upstream_cache_status;
}
```

**Behavior**:

```
Normal Operation:
  T=0: Request arrives, cache empty
  Backend: Returns data
  NGINX: Caches (5 minutes), serves to client
  
  T=1min: Request arrives, cache valid
  NGINX: Serves from cache (HIT)
  
  T=6min: Request arrives, cache expired
  Backend: Returns fresh data
  NGINX: Updates cache, serves to client

Backend Down:
  T=10min: Request arrives, cache expired
  Backend: Connection refused (down)
  NGINX: Serves stale cached content
  Client: Gets slightly old data instead of error
  
  Header added: X-Cache-Status: STALE

Benefit: Service remains available during backend outage
```

### Example 6: Cache Lock Configuration

**Prevent Thundering Herd**:

```nginx
location /api/expensive {
    proxy_pass http://api_backend;
    proxy_cache api_cache;
    proxy_cache_valid 200 60m;
    
    # Cache locking
    proxy_cache_lock on;
    proxy_cache_lock_timeout 10s;
    proxy_cache_lock_age 5s;
    
    # Additional optimization
    proxy_cache_use_stale updating;
    
    add_header X-Cache-Status $upstream_cache_status;
    add_header X-Cache-Lock $upstream_cache_lock;
}
```

**Scenario**:

```
Cache Expires, 100 Concurrent Requests Arrive:

Without Lock:
  All 100 → Backend simultaneously
  Backend: Overloaded
  Responses: Slow for all
  
With Lock:
  Request 1: Acquires lock, contacts backend
  Requests 2-100: Wait for lock
  
  Request 1 completes (5 seconds later):
    Updates cache
    Releases lock
  
  Requests 2-100: Immediately served from cache
  
  Total backend requests: 1 (vs 100)
  Average response time: Much faster

Lock Timeout Scenario:
  Request 1: Acquires lock, backend slow (15 seconds)
  Requests 2-10: Wait for lock
  
  After 10 seconds (lock_timeout):
    Request 2: Timeout, makes own backend request
  
  After 5 seconds of lock age (lock_age):
    Request 3: Allowed to make backend request
  
  Prevents single slow request blocking everyone
```

---

## 4. Trade-offs & Pitfalls

### Stale Content Risk

**Problem: Serving Outdated Data**:

```
Scenario: Product Price Update

T=0: Product price: $100
  Cache: Price $100 (cached for 1 hour)
  
T=10min: Admin updates price to $80
  Database: Price $80
  Cache: Still $100 (won't expire for 50 minutes)
  
T=10min-60min: Users see wrong price
  User A: Sees $100 (cached)
  User B: Sees $100 (cached)
  User C: Sees $100 (cached)
  All users see stale price for 50 minutes!
  
T=60min: Cache expires
  New requests: See $80 (correct price)

Impact:
  - Users misled
  - Lost sales (price too high)
  - Or lost revenue (price too low)
  - Customer complaints
  - Legal issues (advertising wrong price)
```

**Mitigation Strategies**:

```
1. Short Cache Duration for Volatile Data:
   proxy_cache_valid 200 30s;  # Only 30 seconds
   
   Trade-off: More backend requests, but fresher data

2. Cache Purging on Update:
   When price updated:
     curl -X PURGE http://api.example.com/api/products/123
   
   Requires: Cache purge module or NGINX Plus

3. Cache Warming:
   After update:
     curl http://api.example.com/api/products/123  # Fetch fresh
   
   Repopulates cache immediately

4. Versioned URLs:
   /api/products/123?v=2
   Version changes when data changes
   New version = new cache key = cache miss = fresh data

5. ETag/Last-Modified:
   Backend sends ETag
   NGINX revalidates on expiry
   If unchanged: 304 (serve from cache)
   If changed: 200 (update cache)
```

### Cache Size Management

**Problem: Cache Growing Too Large**:

```
Configuration:
  max_size=10g

Scenario: Cache grows to 12 GB

NGINX Behavior:
  Cache manager process activates
  Deletes least recently used entries
  Until size drops below max_size
  
Issue:
  Frequently accessed content might be removed
  Cache hit rate drops
  Performance degrades

Example:
  Popular item cached 2 days ago
  Never accessed since (LRU = oldest)
  Hundreds of less popular newer items exist
  Cache manager removes popular item!
  Next request: Cache MISS (slow)
```

**Right-Sizing Cache**:

```
Calculate Required Size:

Step 1: Estimate average response size
  HTML: 50 KB
  JSON: 10 KB
  Images: 200 KB (but separate cache for static)

Step 2: Estimate unique URLs
  API endpoints: 1,000 unique
  Average size: 10 KB
  Total: 10 MB

Step 3: Add safety margin (3×)
  10 MB × 3 = 30 MB

Configuration:
  max_size=100m;  # More than enough

Benefits:
  - Popular content stays cached
  - High hit rate maintained
  - Good performance
```

### Cache Key Pitfalls

**Problem: Cache Key Too Broad**:

```
Configuration:
  proxy_cache_key "$host$uri";  # Missing query string!

Impact:
  Request 1: /products?page=1
    Cache key: example.com/products
    Cached: Page 1 data
  
  Request 2: /products?page=2
    Cache key: example.com/products (SAME!)
    Served: Page 1 data (WRONG!)
  
  User sees: Always page 1, never page 2

Solution:
  proxy_cache_key "$host$request_uri";  # Include query string
```

**Problem: Cache Key Too Narrow**:

```
Configuration:
  proxy_cache_key "$host$request_uri$http_user_agent$http_accept_language";

Impact:
  Request 1: Chrome user, English
    Cache key: example.com/productsMozilla/5.0...en-US
  
  Request 2: Firefox user, English
    Cache key: example.com/productsMozilla/5.0...Firefox...en-US
    Different key! → Cache MISS
    Same content, different cache entry
  
  Request 3: Chrome user, English (different version)
    Cache key: example.com/productsMozilla/5.0...Chrome/99...en-US
    Different key! → Cache MISS
    Same content, third cache entry

Result:
  - Duplicate cached content
  - Wasted disk space
  - Lower hit rate
  - Inefficient caching

Solution:
  Only include variables that affect response:
    proxy_cache_key "$host$request_uri$http_accept_language";
    (Remove user agent)
```

### Negative Caching Pitfall

**Problem: Caching Errors**:

```
Configuration:
  proxy_cache_valid any 10m;  # Cache ALL responses for 10 minutes

Scenario: Temporary Backend Error
  T=0: Backend temporarily down
  Request: /api/products
  Response: 502 Bad Gateway
  NGINX: Caches 502 for 10 minutes!
  
  T=1min: Backend back up
  Request: /api/products
  NGINX: Serves cached 502 (cache HIT)
  User: Sees error even though backend fixed!
  
  T=2-10min: All users see cached error
  
Impact: Service appears down for 10 minutes after recovery

Solution:
  proxy_cache_valid 200 302 10m;  # Only cache success
  proxy_cache_valid 404 1m;       # Short cache for 404
  # Don't cache 5xx errors
```

### Thundering Herd Without Lock

**Problem: Cache Stampede**:

```
Scenario: Popular Endpoint, Cache Expires

Configuration:
  proxy_cache_lock off;  # Default

Behavior:
  T=0: Cache expires
  T=1ms: 100 requests arrive simultaneously
  All 100: Cache MISS
  All 100: Contact backend
  
  Backend:
    Receives 100 simultaneous requests
    Database: 100 simultaneous queries
    CPU: 100× normal load
    
    If expensive query (1 second each):
      Database: Overloaded
      Queries queued
      Response time: 10+ seconds
      
    May crash under load

Solution:
  proxy_cache_lock on;
  proxy_cache_lock_timeout 5s;
  
  Result: Only first request contacts backend
```

### Memory Pressure

**Problem: Cache Zone Too Large**:

```
Configuration:
  keys_zone=huge_cache:1000m  # 1 GB memory for keys

Impact:
  1 GB shared memory allocated
  Stored: Cache metadata only
  System: 1 GB less available for other operations
  
  If system has 2 GB RAM total:
    OS: 500 MB
    NGINX: 1000 MB (cache keys)
    Available: 500 MB
    
  Risk: System swapping, performance degradation

Appropriate Sizing:
  1 MB ≈ 8,000 cache keys
  
  Expected cached items: 50,000
  Required: 50,000 / 8,000 = ~7 MB
  Configured: keys_zone=cache:10m (safety margin)
```

---

## 5. Mental Models

### The Library Analogy

**Caching = Library System**

```
Library Setup:
  Stacks (Backend): Complete book collection (slow access)
  Reading Room (Cache): Popular books kept readily available
  Librarian (NGINX): Manages reading room and retrieves from stacks

Borrowing Process:

Scenario 1: Popular Book (Cache HIT)
  Student: "I need 'Introduction to Algorithms'"
  Librarian: Checks reading room → Book available!
  Librarian: Hands book immediately (1 minute)
  
  (Fast: No trip to stacks needed)

Scenario 2: Rare Book (Cache MISS)
  Student: "I need 'Obscure Topic Volume 7'"
  Librarian: Checks reading room → Not available
  Librarian: Walks to stacks (10 minutes)
  Librarian: Finds book, brings to reading room
  Librarian: Hands to student
  Librarian: Keeps copy in reading room for next request
  
  (Slow initially, fast for subsequent requests)

Scenario 3: Multiple Students (Cache Lock)
  Students 1-10: All ask for same popular book simultaneously
  
  Without coordination:
    Librarian makes 10 trips to stacks
    Wasteful, takes 100 minutes total
  
  With coordination (cache lock):
    Librarian: "One moment, I'll get it"
    Gets book once (10 minutes)
    Places in reading room
    All 10 students: Access from reading room
    Total time: 10 minutes + instant access for 9 students

Reading Room Management (Cache Expiration):
  - Books kept 1-2 weeks (cache duration)
  - After 2 weeks: Return to stacks (cache expiration)
  - If requested again: Retrieve from stacks (cache miss)
  - Reading room limited space (max_size)
  - Remove least popular books when full (LRU eviction)
```

### The Restaurant Kitchen Analogy

**Caching = Prep Station**

```
Restaurant Setup:
  Main Kitchen (Backend): Prepares all dishes from scratch
  Prep Station (Cache): Pre-prepared components
  Expediter (NGINX): Coordinates and serves

Meal Service:

Scenario 1: Pre-Made Dish (Cache HIT)
  Order: Caesar Salad
  Expediter: Checks prep station
  Prep Station: Salad pre-made this hour
  Expediter: Serves immediately
  Service Time: 30 seconds
  
  (No kitchen involvement needed)

Scenario 2: Made to Order (Cache MISS)
  Order: Custom pasta dish
  Expediter: Not in prep station
  Expediter: Sends to main kitchen
  Kitchen: Prepares from scratch (15 minutes)
  Expediter: Serves to customer
  Expediter: Makes note of popular order
  
  (Kitchen involved, slow)

Scenario 3: Batch Prep (Cache Population)
  Lunch rush approaching
  Kitchen: Pre-makes 20 Caesar salads
  Stores: In prep station
  
  During rush:
    20 orders: Served instantly from prep
    Kitchen: Handles other orders
    
  (Anticipatory caching)

Freshness Management (Cache Validity):
  - Salads: Keep 1 hour (short freshness)
  - Sauces: Keep 4 hours
  - Desserts: Keep all day
  
  After time limit:
    Discard old items
    Make fresh batch
    
  (Like cache expiration)

Prep Station Size (Cache Size):
  Limited counter space
  When full: Remove least popular items
  Keep most-ordered items ready
  
  (LRU cache eviction)
```

### The Highway Toll Booth Analogy

**Caching = Fast Pass Lane**

```
Toll Plaza Setup:
  Regular Lanes (Backend Requests): Process payment each time
  Fast Pass Lane (Cache): Pre-validated, drive through quickly
  Toll Booth Operator (NGINX): Manages lanes

Vehicle Processing:

Regular Lane (Cache MISS):
  Car arrives
  Stop at booth
  Find payment method (2 minutes)
  Process payment (1 minute)
  Receive receipt (1 minute)
  Total: 4 minutes
  
Fast Pass Lane (Cache HIT):
  Car arrives with transponder
  Scan transponder (2 seconds)
  No stop needed
  Drive through
  Total: 2 seconds
  
  120× faster!

Rush Hour (High Traffic):
  Without fast pass:
    1000 cars × 4 minutes = 4000 minutes (66 hours!)
    Massive congestion
    
  With fast pass (80% using it):
    200 cars × 4 minutes = 800 minutes (regular lane)
    800 cars × 2 seconds = 27 minutes (fast pass)
    Total: 827 minutes vs 4000 minutes
    
    80% time reduction!

Transponder Expiration (Cache Expiration):
  Transponder valid: 1 year
  After expiration: Use regular lane (revalidate)
  Renew transponder: Fast pass restored
  
  (Like cache revalidation)
```

---

## 6. Key Takeaways

### Essential Concepts

1. **Caching Purpose**
   - Reduce backend load by serving stored responses
   - Improve response times dramatically (10-500× faster)
   - Enable handling much higher traffic with same infrastructure
   - Protect backend during traffic spikes

2. **Cache Configuration**
   - Cache path defines storage location and metadata
   - Cache key determines uniqueness of cached items
   - Cache validity sets how long items stay fresh
   - Cache size limits prevent unbounded growth

3. **Cache Effectiveness**
   - Hit rate >90% ideal for good caching
   - Balance cache duration with data freshness needs
   - Monitor both request and byte hit rates
   - Short TTL for volatile data, long for stable

4. **Cache Safety**
   - Don't cache personalized/sensitive data
   - Never cache authenticated requests without user-specific keys
   - Don't cache mutations (POST/PUT/DELETE)
   - Be careful with negative caching (errors)

5. **Cache Optimization**
   - Use cache locking to prevent thundering herd
   - Serve stale content on errors for availability
   - Purge cache when data updates
   - Size cache appropriately for working set

### Configuration Best Practices

```nginx
# Production-Ready Caching Configuration

http {
    # Cache path with appropriate sizing
    proxy_cache_path /var/cache/nginx/api_cache
                     levels=1:2
                     keys_zone=api_cache:10m    # 10MB ≈ 80,000 keys
                     max_size=1g                # 1GB total cache
                     inactive=60m               # Remove if not accessed for 1 hour
                     use_temp_path=off;         # Write directly to cache path
    
    upstream backend {
        server backend1.example.com:8080;
        server backend2.example.com:8080;
        keepalive 32;
    }
    
    server {
        listen 80;
        server_name api.example.com;
        
        location /api/ {
            proxy_pass http://backend;
            
            # Enable caching
            proxy_cache api_cache;
            
            # Cache key (include what affects response)
            proxy_cache_key "$scheme$request_method$host$request_uri";
            
            # Cache duration by status
            proxy_cache_valid 200 10m;
            proxy_cache_valid 404 1m;
            # Don't cache 5xx errors
            
            # Cache locking (prevent thundering herd)
            proxy_cache_lock on;
            proxy_cache_lock_timeout 5s;
            proxy_cache_lock_age 5s;
            
            # Serve stale on errors
            proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
            proxy_cache_background_update on;
            
            # Conditional requests
            proxy_cache_revalidate on;
            
            # Bypass cache for conditions
            set $skip_cache 0;
            if ($request_method !~ ^GET$) {
                set $skip_cache 1;
            }
            if ($http_authorization != "") {
                set $skip_cache 1;
            }
            
            proxy_cache_bypass $skip_cache;
            proxy_no_cache $skip_cache;
            
            # Headers
            add_header X-Cache-Status $upstream_cache_status;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

### Common Mistakes to Avoid

```
❌ Caching everything by default
   ✓ Cache selectively based on content type

❌ Using "proxy_cache_valid any" (caches errors)
   ✓ Specify status codes explicitly

❌ No cache key customization
   ✓ Include relevant variables in cache key

❌ Cache key includes unnecessary variables
   ✓ Only include what affects response content

❌ No cache locking (thundering herd)
   ✓ Enable proxy_cache_lock

❌ Not serving stale on errors
   ✓ Use proxy_cache_use_stale

❌ Caching authenticated requests
   ✓ Bypass cache or include user ID in key

❌ Caching POST/PUT/DELETE requests
   ✓ Only cache safe methods (GET, HEAD)

❌ No cache monitoring
   ✓ Add X-Cache-Status header

❌ Infinite cache duration
   ✓ Set reasonable expiration times

❌ No cache purge strategy
   ✓ Plan how to invalidate stale content
```

### Performance Tuning Checklist

```
☑ Cache path configured with appropriate levels
☑ Cache zone sized for expected keys (1MB ≈ 8000 keys)
☑ Max cache size set based on disk space
☑ Inactive time configured (remove unused content)
☑ Cache key includes all relevant variables
☑ Cache validity appropriate for content type
☑ Cache locking enabled
☑ Stale content serving configured
☑ Cache bypass conditions set
☑ Monitoring headers added (X-Cache-Status)
☑ Hit rate monitored regularly
☑ Cache size monitored
☑ Backend load reduced significantly
☑ Response times improved
```

### Monitoring Metrics

**Essential Cache Metrics**:

```
Hit Rate:
  - Cache hits / total requests × 100%
  - Target: >90% for good caching
  - Monitor: Per location/endpoint

Byte Hit Rate:
  - Bytes from cache / total bytes × 100%
  - Important for bandwidth-heavy content

Cache Size:
  - Current: du -sh /var/cache/nginx
  - Max: Configured in proxy_cache_path
  - Monitor: Ensure not hitting max often

Cache Status Distribution:
  - HIT: Served from cache
  - MISS: Not in cache, fetched from backend
  - EXPIRED: Was cached, now expired
  - STALE: Served stale content
  - UPDATING: Being updated in background
  - REVALIDATED: Validated with backend (304)
  - BYPASS: Intentionally not cached

Response Time:
  - Cache HIT: Should be 1-10ms
  - Cache MISS: Backend response time
  - Compare to measure caching benefit

Backend Load:
  - Requests reaching backend
  - Should be: Total requests × (1 - hit_rate)
  - Monitor: Ensure reduction from caching
```

### Troubleshooting Guide

**Low Hit Rate**:
```
Possible Causes:
  - Cache duration too short
  - Cache key too specific
  - Content inherently not cacheable
  - Cache size too small (evictions)
  - Traffic pattern doesn't repeat
  
Investigation:
  1. Check cache status distribution
  2. Review cache key configuration
  3. Check cache size vs usage
  4. Analyze traffic patterns
  5. Review cache validity settings
```

**Stale Content Served**:
```
Possible Causes:
  - Cache duration too long
  - No cache purging on updates
  - Cache revalidation not working
  
Solutions:
  1. Reduce cache validity time
  2. Implement cache purging
  3. Use versioned URLs
  4. Enable cache revalidation
```

**Cache Growing Too Large**:
```
Possible Causes:
  - max_size too large
  - inactive time too long
  - Too many unique URLs cached
  
Solutions:
  1. Reduce max_size
  2. Reduce inactive time
  3. Review cache key (too broad?)
  4. Add more disk space
```

### Final Recommendations

1. **Start Conservative**: Short cache durations initially, increase based on data characteristics
2. **Monitor Constantly**: Hit rate and backend load are key metrics
3. **Cache Selectively**: Not everything benefits from caching
4. **Plan for Invalidation**: How will you update stale content?
5. **Test Thoroughly**: Verify cached content correct for all scenarios
6. **Document Keys**: Explain cache key design decisions
7. **Size Appropriately**: Balance disk space with caching benefit
8. **Use Locking**: Always enable cache locking for production

**Caching is one of the most effective optimizations available. Properly configured caching can reduce backend load by 90%+ while improving response times dramatically. Understanding cache keys, validity, and safety considerations ensures correct, performant caching.**

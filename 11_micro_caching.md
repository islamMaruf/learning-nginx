# Micro-caching: High-Performance Caching for Dynamic Content

## 1. Concept Overview

### What is Micro-caching?

**Micro-caching** is a caching strategy where dynamic content is cached for very short periods (typically 1-10 seconds). Unlike traditional caching that stores content for hours or days, micro-caching targets content that changes frequently but can tolerate being slightly stale for brief moments.

**The Dynamic Content Challenge**:

```
Traditional Caching Problem:

E-commerce Product Page:
  - Price: Changes frequently
  - Stock: Real-time updates
  - Reviews: New ones added constantly
  - Personalized: User-specific recommendations
  
  Cache for 1 hour: Stale prices, wrong stock
  Cache for 1 day: Completely outdated
  No caching: Server overload

News Website:
  - Breaking news: Minutes matter
  - Comment counts: Change constantly
  - User engagement: Real-time metrics
  
  Cache too long: Outdated news
  No cache: Cannot handle traffic spikes

Social Media Feed:
  - New posts: Continuous stream
  - Like counts: Change every second
  - Trending topics: Rapid updates
  
  Cache: Misses real-time feel
  No cache: Infrastructure costs explode
```

**Micro-caching Solution**:

```
Cache Duration: 1-10 seconds

Benefits of 1-Second Cache:

Traffic Spike Scenario:
  Normal: 100 req/s → 100 backend requests/s
  Spike: 10,000 req/s → ??? backend requests/s
  
  Without Cache:
    10,000 req/s → 10,000 backend requests
    Backend: Overloaded, crashes
    Response time: Seconds or timeouts
  
  With 1-Second Micro-cache:
    Second 1: Request 1 → Backend (cache miss)
              Requests 2-10,000 → Cached response
              Backend load: 1 request
    Second 2: Request 1 → Backend (cache expired)
              Requests 2-10,000 → Cached response
              Backend load: 1 request
    
    Backend requests: 1/second (vs 10,000/second)
    Reduction: 99.99%
    Content freshness: Maximum 1 second stale

Real-World Impact:
  - Black Friday sales: Handle 100x traffic
  - Breaking news: Serve millions without overload
  - API rate limiting: Reduce backend calls 1000x
  - Database load: Minimal
  - Infrastructure cost: Fraction of normal
```

### When to Use Micro-caching

**Ideal Scenarios**:

```
1. High-Traffic Dynamic Pages:
   Blog homepage: Latest posts change frequently
   Cache: 5 seconds
   Benefit: 99% reduction in database queries
   Staleness: 5 seconds max (acceptable)

2. API Rate Limiting:
   Weather API: Updates every 10 minutes
   Cache: 10 seconds
   Benefit: 600x fewer upstream API calls
   Cost: 10-second delay vs real-time

3. Expensive Computations:
   Search results: Complex ranking algorithms
   Cache: 3 seconds
   Benefit: Massive CPU savings
   Staleness: Minor ranking differences

4. Traffic Spike Protection:
   News article: Sudden viral spread
   Cache: 1 second
   Benefit: Survive 10,000x traffic spike
   Staleness: 1 second (nobody notices)

5. Database Overload Prevention:
   Product listings: Heavy queries
   Cache: 5 seconds
   Benefit: Database can breathe
   Staleness: Prices updated every 5 seconds
```

**When NOT to Use**:

```
❌ Financial transactions: Every cent matters
❌ Real-time bidding: Milliseconds count
❌ Stock trading: Instant updates required
❌ Live auctions: Current price critical
❌ Medical monitoring: Life-critical data
❌ Gaming leaderboards: Real-time competition
❌ One-time tokens: Security sensitive
❌ Shopping cart: User-specific, frequent changes
```

---

## 2. Core Theory

### Cache Validity Windows

**Short-Duration Caching**:

```nginx
proxy_cache_valid 200 1s;  # Cache successful responses for 1 second
```

**Time Window Analysis**:

```
1-Second Cache Window:

T=0.000s: Request 1 → Backend (cache miss)
          Response cached with expiry T=1.000s

T=0.100s: Request 2 → Cached (900ms remaining)
T=0.200s: Request 3 → Cached (800ms remaining)
T=0.500s: Request 4 → Cached (500ms remaining)
T=0.900s: Request 5 → Cached (100ms remaining)

T=1.001s: Request 6 → Backend (cache expired)
          New response cached with expiry T=2.001s

T=1.100s: Request 7 → Cached (900ms remaining)
...

Key Observations:
  - First request in each second hits backend
  - Subsequent requests served from cache
  - Maximum staleness: 1 second
  - Backend load: Constant (1 req/s) regardless of traffic
```

### Cache Key Design for Dynamic Content

**Basic Cache Key**:

```nginx
proxy_cache_key "$scheme$host$request_uri";
```

**Exclud

ing Dynamic Parameters**:

```nginx
# Bad: Caches every unique URL
proxy_cache_key "$scheme$host$request_uri";
# /page?t=12345 (cache entry 1)
# /page?t=12346 (cache entry 2)
# /page?t=12347 (cache entry 3)
# Result: No cache benefit (every request unique)

# Good: Ignore timestamp parameter
map $args $args_without_timestamp {
    ~^(.*)&?t=[^&]*(.*)$ $1$2;
    default $args;
}

proxy_cache_key "$scheme$host$uri?$args_without_timestamp";
# /page?t=12345 → Cache key: /page
# /page?t=12346 → Cache key: /page (same!)
# /page?t=12347 → Cache key: /page (same!)
# Result: All requests hit same cache entry
```

**User-Specific vs Shared Cache**:

```nginx
# Shared cache (same for all users)
proxy_cache_key "$scheme$host$request_uri";

# User-specific cache
proxy_cache_key "$scheme$host$request_uri$cookie_sessionid";

# Logged-in users get cached, visitors share cache
map $cookie_sessionid $cache_key_suffix {
    default         "";
    ~.+             $cookie_sessionid;
}

proxy_cache_key "$scheme$host$request_uri$cache_key_suffix";
```

### Cache Lock Mechanism

**Preventing Thundering Herd**:

```nginx
proxy_cache_lock on;
proxy_cache_lock_timeout 5s;
proxy_cache_lock_age 10s;
```

**Without Cache Lock**:

```
Scenario: Cache Expires at T=0

T=0.000s: Request 1 arrives → Cache expired → Backend request 1
T=0.001s: Request 2 arrives → Cache expired → Backend request 2
T=0.002s: Request 3 arrives → Cache expired → Backend request 3
...
T=0.099s: Request 100 arrives → Cache expired → Backend request 100

T=0.500s: Backend request 1 completes → Cache updated
T=0.500s: Requests 101+ → Cached

Problem:
  - 100 simultaneous backend requests
  - All requesting same content
  - Backend overload
  - Wasted resources (99 redundant requests)
```

**With Cache Lock**:

```
T=0.000s: Request 1 arrives → Cache expired → Lock acquired
          → Backend request 1

T=0.001s: Request 2 arrives → Cache expired → Lock held by Request 1
          → Wait for Request 1 to complete

T=0.002s: Request 3 arrives → Lock held → Wait
...
T=0.099s: Request 100 arrives → Lock held → Wait

T=0.500s: Backend request 1 completes → Cache updated → Lock released
T=0.500s: Requests 2-100 → Served from cache immediately

Result:
  - Only 1 backend request
  - Requests 2-100 wait 500ms (not hit backend)
  - 100x reduction in backend load
  - No thundering herd
```

### Stale-While-Revalidate

**Serving Stale Content During Update**:

```nginx
proxy_cache_use_stale updating;
proxy_cache_background_update on;
```

**Behavior**:

```
Cache State: Expired but stale version available

Without stale-while-revalidate:
  Request 1: Cache expired → Wait for backend → Slow response
  Request 2: Cache expired → Wait for backend → Slow response
  All requests: Wait for fresh content

With stale-while-revalidate:
  Request 1: Cache expired → Trigger background update
            → Serve stale immediately (fast!)
  Request 2: Background update in progress
            → Serve stale immediately (fast!)
  Background: Update completes → Fresh cache ready
  Request 3: → Serve fresh content

Benefits:
  - No waiting for backend
  - Always fast responses
  - Content stays reasonably fresh
  - Seamless updates
```

---

## 3. Practical Examples

### Example 1: Basic Micro-caching Setup

**Simple 1-Second Cache**:

```nginx
http {
    proxy_cache_path /var/cache/nginx/micro
                     levels=1:2
                     keys_zone=micro_cache:10m
                     max_size=1g
                     inactive=60s;
}

server {
    listen 80;
    server_name api.example.com;
    
    location /api/ {
        proxy_pass http://backend;
        
        # Enable micro-caching
        proxy_cache micro_cache;
        proxy_cache_valid 200 1s;
        proxy_cache_key "$scheme$host$request_uri";
        
        # Cache lock
        proxy_cache_lock on;
        proxy_cache_lock_timeout 5s;
        
        # Add cache status header
        add_header X-Cache-Status $upstream_cache_status;
        
        # Standard proxy headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Testing**:

```bash
# First request (cache miss)
curl -I http://api.example.com/api/data
# X-Cache-Status: MISS

# Second request within 1 second (cache hit)
curl -I http://api.example.com/api/data
# X-Cache-Status: HIT

# Wait 2 seconds, request again (cache expired)
sleep 2
curl -I http://api.example.com/api/data
# X-Cache-Status: MISS
```

### Example 2: News Website with Traffic Spike Protection

**5-Second Micro-cache for Articles**:

```nginx
http {
    proxy_cache_path /var/cache/nginx/news
                     levels=1:2
                     keys_zone=news_cache:50m
                     max_size=5g
                     inactive=10m;
}

server {
    listen 80;
    server_name news.example.com;
    
    # Homepage: 3-second cache
    location = / {
        proxy_pass http://backend;
        proxy_cache news_cache;
        proxy_cache_valid 200 3s;
        proxy_cache_lock on;
        
        add_header X-Cache-Status $upstream_cache_status;
    }
    
    # Article pages: 5-second cache
    location /article/ {
        proxy_pass http://backend;
        proxy_cache news_cache;
        proxy_cache_valid 200 5s;
        proxy_cache_lock on;
        
        # Serve stale during updates
        proxy_cache_use_stale updating;
        proxy_cache_background_update on;
        
        add_header X-Cache-Status $upstream_cache_status;
    }
    
    # Breaking news: 1-second cache
    location /breaking/ {
        proxy_pass http://backend;
        proxy_cache news_cache;
        proxy_cache_valid 200 1s;
        proxy_cache_lock on;
        
        add_header X-Cache-Status $upstream_cache_status;
    }
    
    # Comments (high churn): No cache
    location /comments/ {
        proxy_pass http://backend;
        proxy_no_cache 1;
    }
}
```

**Performance Under Load**:

```
Normal Traffic: 1,000 req/s
  Backend load: ~200 req/s (5s cache)
  Cache hit rate: 80%

Traffic Spike: 100,000 req/s
  Backend load: ~20 req/s (cache lock prevents thundering herd)
  Cache hit rate: 99.98%
  
  Without micro-cache: Backend would handle 100,000 req/s → Crash
  With micro-cache: Backend handles 20 req/s → Smooth operation
```

### Example 3: API with Selective Caching

**Cache GET, Skip POST/PUT/DELETE**:

```nginx
http {
    proxy_cache_path /var/cache/nginx/api
                     levels=1:2
                     keys_zone=api_cache:20m
                     max_size=2g
                     inactive=30s;
}

server {
    listen 80;
    server_name api.example.com;
    
    # Determine if request should bypass cache
    map $request_method $skip_cache {
        default 1;
        GET     0;
        HEAD    0;
    }
    
    location /api/ {
        proxy_pass http://backend;
        
        # Micro-cache for GET/HEAD only
        proxy_cache api_cache;
        proxy_cache_valid 200 2s;
        proxy_cache_methods GET HEAD;
        
        # Bypass cache for POST/PUT/DELETE
        proxy_cache_bypass $skip_cache;
        proxy_no_cache $skip_cache;
        
        # Cache lock
        proxy_cache_lock on;
        
        add_header X-Cache-Status $upstream_cache_status;
        proxy_set_header Host $host;
    }
}
```

**Behavior**:

```bash
# GET request: Cached
curl http://api.example.com/api/users
# X-Cache-Status: MISS (first request)

curl http://api.example.com/api/users
# X-Cache-Status: HIT (within 2s)

# POST request: Not cached
curl -X POST http://api.example.com/api/users -d '{"name":"John"}'
# X-Cache-Status: BYPASS (POST not cached)

# Subsequent GET: Cache invalidated if POST modifies data
curl http://api.example.com/api/users
# X-Cache-Status: MISS (cache may have been purged)
```

### Example 4: E-commerce Product Pages

**Personalized Content with Micro-caching**:

```nginx
http {
    proxy_cache_path /var/cache/nginx/products
                     levels=1:2
                     keys_zone=product_cache:30m
                     max_size=3g
                     inactive=5m;
    
    # Determine cache key based on user state
    map $cookie_logged_in $cache_suffix {
        default         "";           # Anonymous users share cache
        "true"          "-user";      # Logged-in users get separate cache
    }
}

server {
    listen 80;
    server_name shop.example.com;
    
    location /products/ {
        proxy_pass http://backend;
        
        # 5-second micro-cache
        proxy_cache product_cache;
        proxy_cache_valid 200 5s;
        
        # Different cache per user state
        proxy_cache_key "$scheme$host$request_uri$cache_suffix";
        
        # Cache lock
        proxy_cache_lock on;
        proxy_cache_lock_timeout 3s;
        
        # Stale content acceptable during update
        proxy_cache_use_stale updating;
        proxy_cache_background_update on;
        
        add_header X-Cache-Status $upstream_cache_status;
        add_header X-Cache-Key "$cache_suffix";
    }
}
```

**Cache Behavior**:

```
Anonymous Users:
  User A: GET /products/laptop
    Cache key: /products/laptop
    X-Cache-Status: MISS
  
  User B: GET /products/laptop (within 5s)
    Cache key: /products/laptop (same!)
    X-Cache-Status: HIT (shares with User A)

Logged-in Users:
  User C (logged in): GET /products/laptop
    Cache key: /products/laptop-user
    X-Cache-Status: MISS (different cache key)
  
  User D (logged in): GET /products/laptop (within 5s)
    Cache key: /products/laptop-user (same!)
    X-Cache-Status: HIT (shares with logged-in users)

Result:
  - Anonymous users: Shared cache (high hit rate)
  - Logged-in users: Separate cache (personalized)
  - Backend load: Minimal (2 requests per 5s max)
```

### Example 5: Third-Party API Protection

**Rate Limit Protection with 10-Second Cache**:

```nginx
http {
    proxy_cache_path /var/cache/nginx/external_api
                     levels=1:2
                     keys_zone=external_cache:10m
                     max_size=500m
                     inactive=1m;
}

server {
    listen 80;
    server_name proxy.example.com;
    
    location /weather/ {
        # Upstream API: weather.api.com (rate limit: 100 req/hour)
        proxy_pass https://weather.api.com/;
        
        # 10-second micro-cache
        proxy_cache external_cache;
        proxy_cache_valid 200 10s;
        proxy_cache_valid 404 1m;
        
        # Cache lock (prevent multiple upstream requests)
        proxy_cache_lock on;
        proxy_cache_lock_timeout 10s;
        
        # Serve stale if upstream down
        proxy_cache_use_stale error timeout updating http_500;
        proxy_cache_background_update on;
        
        # Headers
        add_header X-Cache-Status $upstream_cache_status;
        proxy_set_header Authorization "Bearer $external_api_key";
    }
}
```

**Rate Limit Protection**:

```
Without Micro-cache:
  Client requests: 1,000 req/hour
  Upstream API requests: 1,000 req/hour
  Result: Rate limit exceeded (100 req/hour max)
  Error: 429 Too Many Requests

With 10-Second Micro-cache:
  Client requests: 1,000 req/hour
  Upstream API requests: 360 req/hour (6 per minute)
  Result: Within rate limit (100 req/hour max)
  Success: All client requests served
  
  Calculation:
    60 minutes × 6 requests/minute = 360 requests/hour
    Cache hit rate: 64% (640/1000 requests cached)
```

---

## 4. Trade-offs & Pitfalls

### Staleness vs Performance

**The Fundamental Trade-off**:

```
Cache Duration: 1 second
  Staleness: Maximum 1 second old
  Performance: 99%+ cache hit rate during spikes
  Backend load: 1 request per second
  Use case: Real-time-ish content (news, social feeds)

Cache Duration: 5 seconds
  Staleness: Maximum 5 seconds old
  Performance: 99.9%+ cache hit rate
  Backend load: 0.2 requests per second
  Use case: Semi-dynamic content (product pages)

Cache Duration: 10 seconds
  Staleness: Maximum 10 seconds old
  Performance: 99.99%+ cache hit rate
  Backend load: 0.1 requests per second
  Use case: API rate limiting, external APIs

No Cache:
  Staleness: 0 (always fresh)
  Performance: 0% cache hit rate
  Backend load: All traffic
  Use case: Critical real-time data
```

**Finding the Balance**:

```
Ask These Questions:

1. How quickly does content change?
   Every second → 1s cache
   Every minute → 10s cache
   Every hour → Traditional caching

2. What's the cost of stale content?
   Minor annoyance → Longer cache OK
   User confusion → Shorter cache
   Financial impact → No cache

3. What's the traffic pattern?
   Steady → Less benefit
   Spiky → Huge benefit
   Viral potential → Essential

4. What's the backend capacity?
   High → Can tolerate less caching
   Low → Need aggressive caching
   Expensive → Max out caching
```

### Cache Key Complexity

**Over-specific Cache Keys**:

```nginx
# BAD: Too many cache key variations
proxy_cache_key "$scheme$host$request_uri$cookie_session$http_user_agent";

Problem:
  - Every user: Different session cookie → Different cache
  - Every browser: Different user agent → Different cache
  - Result: Cache hit rate near 0%
  - Benefit: None (defeats purpose)

# GOOD: Minimal cache key
proxy_cache_key "$scheme$host$request_uri";

Benefit:
  - All users share cache
  - High hit rate
  - Maximum performance
```

**Finding the Right Granularity**:

```nginx
# Scenario 1: Completely shared
proxy_cache_key "$scheme$host$request_uri";
# All users get same content

# Scenario 2: Language-specific
proxy_cache_key "$scheme$host$request_uri$cookie_language";
# English, Spanish, French users get different caches

# Scenario 3: Mobile vs Desktop
map $http_user_agent $device_type {
    default         "desktop";
    ~*mobile        "mobile";
}

proxy_cache_key "$scheme$host$request_uri$device_type";
# Mobile and desktop users get different caches
```

### Cache Size and Memory

**Inactive Timeout Impact**:

```nginx
proxy_cache_path /var/cache/nginx/micro
                 keys_zone=micro:10m
                 max_size=1g
                 inactive=60s;  # Remove if not accessed for 60s
```

**Memory Calculations**:

```
Micro-cache Characteristics:
  Cache duration: 5 seconds
  Inactive timeout: 60 seconds
  
  Cache entry lifecycle:
    T=0: Entry created (cache miss)
    T=0-5: Entry valid, served to requests
    T=5: Entry expired, still in cache
    T=5-60: Entry stale, not served
    T=60: Entry removed (inactive timeout)
  
  Wasted space: T=5 to T=60 (55 seconds)
  Efficiency: 5s useful / 60s total = 8.3%

Better Configuration:
  Cache duration: 5 seconds
  Inactive timeout: 10 seconds
  
  Efficiency: 5s / 10s = 50%
  Memory savings: 6x less waste
```

**Optimal Inactive Timeout**:

```
Rule of Thumb:
  inactive = 2 × cache_valid

Example:
  Cache valid: 5s → inactive: 10s
  Cache valid: 10s → inactive: 20s
  
Balance:
  Too short: Premature removal, more cache misses
  Too long: Memory waste, less efficient
```

---

## 5. Mental Models

### The Newspaper Stand Analogy

**Micro-caching = Fresh Newspaper Inventory**

```
Newspaper Stand (NGINX Cache):
  - Stocks newspapers (cached responses)
  - Replaces every few seconds (micro-cache duration)
  - Customers grab from stand (cache hit)
  - Delivery when empty (cache miss)

Normal Day (Steady Traffic):
  Morning edition arrives: 6:00 AM
  Customer 1 (6:01): Buy newspaper (cache miss)
  Restock: Place 100 copies on stand
  Customers 2-100 (6:01-6:02): Grab from stand (cache hit)
  
  6:05 AM: New edition arrives
  Restock: Replace all newspapers
  Next 100 customers: Fresh content
  
  Staleness: Maximum 5 minutes old
  Stand refills: Every 5 minutes

Breaking News (Traffic Spike):
  Major event: 12:00 PM
  10,000 people rush to stand!
  
  Without stand (no cache):
    Each person: Wait for delivery truck
    Truck: Makes 10,000 trips
    Result: Chaos, overwhelming
  
  With stand (micro-cache):
    Person 1: Delivery truck brings newspapers
    People 2-10,000: Grab from stand
    Truck trips: 1 (vs 10,000)
    Result: Everyone served quickly
  
  Content age: At most 5 minutes old
  Nobody complains: Recent enough

Expired Content (Stale-while-revalidate):
  6:05 AM: New edition should arrive
  Truck delayed: Traffic jam
  
  Without stale serving:
    Customers wait: No newspapers until truck arrives
    Result: Angry customers
  
  With stale serving:
    Customers: Get 6:00 AM edition (5 minutes old)
    Background: Truck on the way
    6:10 AM: Truck arrives, fresh editions
    Result: Nobody waited, slight delay acceptable
```

### The Coffee Shop Batch Brewing Analogy

**Micro-caching = Fresh Pot Every Few Minutes**

```
Coffee Shop (Backend System):
  - Brews coffee in batches (generates responses)
  - Each pot: Serves multiple customers
  - Fresh pot: Every few minutes

Traditional Service (No Cache):
  Customer orders espresso
  Barista: Grind beans, extract, serve (30 seconds)
  Next customer: Same process (30 seconds)
  100 customers: 100 × 30s = 50 minutes
  
  Rush hour: 1000 customers
  Time: 500 minutes (8+ hours!)
  Result: Impossible to serve

Batch Brewing (Micro-cache):
  Brew pot of coffee: 5 minutes
  Pour cups: 5 seconds each
  First customer: Wait 5 minutes (brew time)
  Next 50 customers: 5 seconds each (pour from pot)
  
  Rush hour: 1000 customers
  Brew 20 pots: 20 × 5 minutes = 100 minutes
  Pour 1000 cups: 1000 × 5 seconds = 83 minutes
  Total: 100 minutes (vs 8+ hours)

Freshness (Cache Duration):
  Pot brewed at 8:00 AM
  Serve customers 8:00-8:05 AM
  8:05 AM: Brew new pot (5-minute micro-cache)
  
  Customer at 8:04:59: Coffee is 4:59 minutes old
  Customer at 8:05:01: Coffee is 1 second old
  
  Maximum staleness: 5 minutes
  Average staleness: 2.5 minutes
  
  Acceptable: Coffee stays hot and fresh
  Trade-off: Batch efficiency vs individual freshness

Cache Lock (Preventing Double Brewing):
  8:05 AM: Pot empty
  Customer 1 arrives: Trigger new brew
  Customers 2-50 arrive: Wait for pot
  
  Without lock:
    Each customer: Triggers separate brew
    Result: 50 pots brewing simultaneously
    Waste: 49 pots thrown away
  
  With lock:
    Customer 1: Starts brew, locks process
    Customers 2-50: Wait 5 minutes
    Brew completes: All 50 served from same pot
    Efficiency: 50x improvement
```

---

## 6. Key Takeaways

### Micro-caching Essentials

```
Definition:
  - Cache dynamic content for 1-10 seconds
  - Trade minimal staleness for massive performance

Benefits:
  ✓ Handle traffic spikes (100-1000x)
  ✓ Reduce backend load (99%+)
  ✓ Protect against thundering herd
  ✓ Shield expensive operations
  ✓ API rate limit protection

Use Cases:
  ✓ News websites
  ✓ Social media feeds
  ✓ API endpoints
  ✓ E-commerce product pages
  ✓ Search results
  ✓ Any high-traffic dynamic content
```

### Basic Configuration

```nginx
http {
    proxy_cache_path /var/cache/nginx/micro
                     levels=1:2
                     keys_zone=micro:10m
                     max_size=1g
                     inactive=20s;  # 2× cache duration
}

server {
    location / {
        proxy_pass http://backend;
        
        # Micro-caching
        proxy_cache micro;
        proxy_cache_valid 200 5s;  # 5-second cache
        proxy_cache_key "$scheme$host$request_uri";
        
        # Prevent thundering herd
        proxy_cache_lock on;
        proxy_cache_lock_timeout 5s;
        
        # Serve stale during updates
        proxy_cache_use_stale updating;
        proxy_cache_background_update on;
        
        # Debugging
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

### Cache Duration Guidelines

```
1 second:
  - Breaking news
  - Real-time feeds
  - Live events
  - Maximum freshness needed

3-5 seconds:
  - Homepage content
  - Article pages
  - Product listings
  - Standard dynamic content

10 seconds:
  - API rate limiting
  - External API proxying
  - Expensive computations
  - Less frequently changing content

Never:
  - Financial transactions
  - User authentication
  - Shopping cart
  - Real-time critical systems
```

### Performance Impact

```
Traffic: 10,000 req/s
Cache: 5 seconds

Without Micro-cache:
  Backend: 10,000 req/s
  Database: Overloaded
  Response time: Seconds
  Infrastructure: $$$$$

With Micro-cache:
  Backend: ~2 req/s (99.98% reduction)
  Database: Minimal load
  Response time: <10ms
  Infrastructure: $
  
Savings: 5000x reduction in backend load
```

### Optimization Checklist

```
☑ Set cache duration (1-10 seconds)
☑ Enable proxy_cache_lock
☑ Configure stale-while-revalidate
☑ Set appropriate cache keys
☑ Add cache status headers (debugging)
☑ Set inactive timeout (2× cache duration)
☑ Monitor cache hit rate
☑ Bypass cache for POST/PUT/DELETE
☑ Separate cache for authenticated users
☑ Test under traffic spikes
☑ Monitor backend load reduction
☑ Document staleness acceptance
```

### Common Patterns

```nginx
# Pattern 1: Simple micro-cache
proxy_cache_valid 200 5s;
proxy_cache_lock on;

# Pattern 2: Stale during update
proxy_cache_valid 200 5s;
proxy_cache_use_stale updating;
proxy_cache_background_update on;

# Pattern 3: Method-specific
proxy_cache_methods GET HEAD;
proxy_cache_bypass $request_method;

# Pattern 4: User state aware
map $cookie_user $cache_key {
    default     "";
    ~.+         "-user";
}
proxy_cache_key "$uri$cache_key";

# Pattern 5: API protection
proxy_cache_valid 200 10s;
proxy_cache_lock on;
proxy_cache_use_stale error timeout;
```

**Micro-caching provides extreme performance benefits for dynamic content by accepting minimal staleness (1-10 seconds). This strategy protects backends during traffic spikes, reduces infrastructure costs dramatically, and maintains acceptable content freshness for most use cases.**

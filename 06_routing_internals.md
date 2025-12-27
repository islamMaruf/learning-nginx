# Routing Internals: Rewrite Rules, try_files, and Internal Redirects

## 1. Concept Overview

### What is Routing in NGINX?

**Routing** in NGINX refers to the process of transforming incoming request URIs into the actual resources to be served or proxied. This includes URL rewriting, conditional redirects, file existence checking, and internal request handling.

**The Routing Problem**:

```
Real-World Scenarios:

Old URL Structure → New URL Structure:
  /product.php?id=123 → /products/123
  /category.php?cat=shoes → /categories/shoes
  /blog/2024/01/15/post-title.html → /blog/post-title

SEO-Friendly URLs:
  /search?q=laptops&category=electronics
  → /search/laptops/electronics

Single Page Applications (SPA):
  /about, /contact, /dashboard
  → All serve /index.html
  → Client-side router handles actual routing

File Existence Checks:
  Try cache first, fallback to proxy
  Try static file, fallback to application
  Multiple fallback strategies
```

**NGINX Routing Mechanisms**:

```
1. Rewrite Module:
   Transform URLs using pattern matching
   Redirect clients to new URLs
   Internal URI modifications

2. try_files Directive:
   Check multiple file locations
   Fallback chains
   Named location targets

3. Internal Redirects:
   Change request handling without client knowledge
   Named locations (@name)
   Error page handling

4. return Directive:
   Simple redirects and responses
   HTTP status code control
   No regex overhead
```

---

## 2. Core Theory

### Rewrite Directive Deep Dive

**Syntax and Behavior**:

```nginx
rewrite regex replacement [flag];
```

**Rewrite Flags**:

```
last:
  - Stop processing rewrite directives
  - Start new location search with modified URI
  - Like "break and search again"

break:
  - Stop processing rewrite directives
  - Continue in current location block
  - Like "break and continue here"

redirect:
  - Return 302 (temporary redirect)
  - Client sees new URL
  - Client makes new request

permanent:
  - Return 301 (permanent redirect)
  - Client caches new URL
  - Search engines update indexes
```

**Flag Behavior Examples**:

```nginx
server {
    # Example 1: last flag
    location /old {
        rewrite ^/old/(.*)$ /new/$1 last;
        return 200 "This never executes";
    }
    
    location /new {
        return 200 "New location reached\n";
    }
}

# Request: GET /old/page
# Step 1: Match location /old
# Step 2: Rewrite /old/page → /new/page
# Step 3: 'last' flag → restart location matching
# Step 4: Match location /new
# Response: "New location reached"
```

```nginx
server {
    # Example 2: break flag
    location /test {
        rewrite ^/test/(.*)$ /modified/$1 break;
        return 200 "This DOES execute\n";
    }
}

# Request: GET /test/page
# Step 1: Match location /test
# Step 2: Rewrite /test/page → /modified/page
# Step 3: 'break' flag → stop rewrites, stay in location
# Step 4: Continue processing in same location
# Step 5: Execute return directive
# Response: "This DOES execute"
```

**Rewrite Processing Order**:

```nginx
server {
    # Server-level rewrites (executed FIRST)
    rewrite ^/v1/(.*)$ /api/v2/$1 last;
    
    location /api/ {
        # Location-level rewrites (executed AFTER server-level)
        rewrite ^/api/v2/users/(.*)$ /api/v2/accounts/$1 last;
        
        proxy_pass http://backend;
    }
}

# Request: GET /v1/users/123
# 
# Phase 1: Server Rewrite
#   Input: /v1/users/123
#   Rule: ^/v1/(.*)$ → /api/v2/$1
#   Output: /api/v2/users/123
#   Flag: last → Start location matching
#
# Phase 2: Find Location
#   URI: /api/v2/users/123
#   Match: location /api/
#
# Phase 3: Location Rewrite
#   Input: /api/v2/users/123
#   Rule: ^/api/v2/users/(.*)$ → /api/v2/accounts/$1
#   Output: /api/v2/accounts/123
#   Flag: last → Start location matching again
#
# Phase 4: Find Location Again
#   URI: /api/v2/accounts/123
#   Match: location /api/
#
# Phase 5: Content Phase
#   Execute: proxy_pass http://backend
#   Backend receives: GET /api/v2/accounts/123
```

### try_files Mechanics

**Syntax**:

```nginx
try_files file1 file2 ... final_fallback;
```

**How try_files Works**:

```nginx
location / {
    root /var/www/html;
    try_files $uri $uri/ /index.html;
}
```

**Execution Flow**:

```
Request: GET /about/team

Step 1: Try $uri (exact file)
  Check: /var/www/html/about/team
  Test: Is this a file?
  Result: No → Continue

Step 2: Try $uri/ (directory with index)
  Check: /var/www/html/about/team/
  Test: Is this a directory?
  If yes: Check for index file
    Try: /var/www/html/about/team/index.html
    Result: No → Continue

Step 3: Try final fallback
  Serve: /var/www/html/index.html
  Result: Success → Return file

Key Points:
  - Each parameter tested in order
  - First match wins
  - Last parameter is fallback
  - Can be file, named location, or status code
```

**try_files Parameters**:

```nginx
# 1. File paths
try_files $uri $uri/ /index.html;

# 2. Named location
try_files $uri $uri/ @backend;

location @backend {
    proxy_pass http://backend_server;
}

# 3. Status code
try_files $uri $uri/ =404;

# 4. Multiple fallbacks
try_files $uri $uri/index.html $uri.html @proxy;
```

**try_files vs if**:

```nginx
# BAD: Using if (slower, can cause issues)
location / {
    root /var/www/html;
    
    if (!-f $request_filename) {
        rewrite ^ /index.html last;
    }
}

# GOOD: Using try_files (faster, cleaner)
location / {
    root /var/www/html;
    try_files $uri /index.html;
}

Performance:
  if: Requires file system check, rewrite processing
  try_files: Native, optimized, faster
```

### Internal Redirects and Named Locations

**Named Locations**:

```nginx
location / {
    try_files $uri @backend;
}

location @backend {
    # Named location (internal only)
    proxy_pass http://backend_server;
    proxy_set_header Host $host;
}
```

**Named Location Characteristics**:

```
Properties:
  - Start with @ symbol
  - Cannot be accessed externally
  - Only via internal redirects
  - Used with try_files, error_page, rewrite

Cannot do:
  GET /@backend  ← 404 Not Found

Can do:
  try_files $uri @backend;  ← Works
  error_page 404 @notfound;  ← Works
```

**Error Page Handling**:

```nginx
server {
    root /var/www/html;
    
    # Custom error pages
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;
    
    # Error page with named location
    error_page 404 @notfound;
    
    location @notfound {
        return 200 "Custom 404 handler\n";
    }
    
    # Proxy error handling
    location /api/ {
        proxy_pass http://backend;
        error_page 502 @api_down;
    }
    
    location @api_down {
        return 503 "API temporarily unavailable\n";
    }
}
```

### Recursive Rewrite Detection

**Loop Prevention**:

```nginx
# NGINX automatically detects and prevents loops

server {
    location /loop {
        rewrite ^/(.*)$ /$1 last;
    }
}

# Request: GET /loop
# Iteration 1: /loop → /loop (rewrite)
# Iteration 2: /loop → /loop (rewrite)
# ...
# Iteration 10: /loop → /loop (rewrite)
# Result: 500 Internal Server Error
# Error log: "rewrite or internal redirection cycle"

Maximum Iterations: 10
Protection: Automatic
No infinite loops possible
```

**Avoiding Loops**:

```nginx
# BAD: Potential loop
location / {
    rewrite ^/(.*)$ /$1 last;  # Rewrites to itself!
}

# GOOD: Rewrite changes URI
location /old {
    rewrite ^/old/(.*)$ /new/$1 last;  # Different path
}

# GOOD: Use break to prevent restart
location /test {
    rewrite ^/test$ /modified break;
    proxy_pass http://backend;
}

# GOOD: Condition prevents loop
location / {
    if ($uri !~ ^/new/) {
        rewrite ^/(.*)$ /new/$1 last;
    }
}
```

---

## 3. Practical Examples

### Example 1: SEO-Friendly URL Rewriting

**Old PHP URLs → Clean URLs**:

```nginx
server {
    server_name example.com;
    root /var/www/html;
    
    # Product pages: /product.php?id=123 → /products/123
    rewrite ^/product\.php$ /products/ permanent;
    
    location /products/ {
        # Extract ID from query string
        if ($args ~* "id=(\d+)") {
            set $product_id $1;
            rewrite ^ /products/$product_id? permanent;
        }
        
        # Serve product pages
        try_files $uri $uri/ @app;
    }
    
    # Category pages: /category.php?cat=electronics → /categories/electronics
    if ($args ~* "cat=(\w+)") {
        set $category $1;
        rewrite ^/category\.php$ /categories/$category? permanent;
    }
    
    location @app {
        proxy_pass http://backend;
    }
}
```

**Testing**:

```bash
# Old URL
curl -I http://example.com/product.php?id=123
# Response:
# HTTP/1.1 301 Moved Permanently
# Location: http://example.com/products/123

# New URL
curl http://example.com/products/123
# Serves product page
```

### Example 2: SPA Routing with API Separation

**React/Vue/Angular Application**:

```nginx
server {
    listen 80;
    server_name app.example.com;
    root /var/www/spa/dist;
    index index.html;
    
    # API requests → proxy to backend
    location /api/ {
        proxy_pass http://backend:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # Static assets → serve directly with caching
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }
    
    # All other routes → SPA (index.html)
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

**Request Flow**:

```
Request: GET /dashboard
  → try_files $uri $uri/ /index.html
  → File /dashboard not found
  → Directory /dashboard/ not found
  → Serve /index.html
  → React Router handles /dashboard

Request: GET /api/users
  → Match location /api/
  → Proxy to backend:3000

Request: GET /static/app.js
  → Match location ~* \.(js|...)$
  → Serve directly
  → Cache for 1 year

Request: GET /unknown-page
  → try_files → /index.html
  → SPA shows "Not Found" page
```

### Example 3: Multi-Fallback Strategy

**Cache → Static → Proxy Chain**:

```nginx
server {
    listen 80;
    server_name example.com;
    
    location / {
        # Try cache first, then static file, then proxy
        try_files /cache$uri $uri @dynamic;
    }
    
    location @dynamic {
        # Proxy to backend
        proxy_pass http://backend;
        proxy_cache my_cache;
        proxy_cache_valid 200 10m;
        
        # Cache response for next request
        proxy_cache_key $request_uri;
    }
}
```

**Behavior**:

```
First Request: GET /page
  Step 1: try_files /cache/page
    Result: Not found
  Step 2: try_files /page (static)
    Result: Not found
  Step 3: Named location @dynamic
    Action: Proxy to backend
    Response: Generated content
    Cache: Save to /cache/page (if configured)

Second Request: GET /page
  Step 1: try_files /cache/page
    Result: Found! (cached from previous request)
    Action: Serve cached file
    Speed: Microseconds (vs milliseconds from backend)
```

### Example 4: Conditional Routing with map

**Route Based on User Agent**:

```nginx
http {
    # Map user agent to backend
    map $http_user_agent $backend {
        default         main_backend;
        ~*mobile        mobile_backend;
        ~*bot|crawler   bot_backend;
    }
    
    upstream main_backend {
        server backend1:8080;
    }
    
    upstream mobile_backend {
        server mobile1:8080;
    }
    
    upstream bot_backend {
        server bot1:8080;
    }
    
    server {
        location / {
            proxy_pass http://$backend;
        }
    }
}
```

**Request Routing**:

```
Desktop Browser:
  User-Agent: Mozilla/5.0 (Windows...)
  $backend = main_backend
  → Proxy to backend1:8080

Mobile Browser:
  User-Agent: Mozilla/5.0 (iPhone...)
  $backend = mobile_backend
  → Proxy to mobile1:8080

Search Bot:
  User-Agent: Googlebot/2.1
  $backend = bot_backend
  → Proxy to bot1:8080
```

### Example 5: WordPress Permalink Routing

**WordPress Clean URLs**:

```nginx
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/wordpress;
    index index.php;
    
    location / {
        # Try file, then directory, then WordPress routing
        try_files $uri $uri/ /index.php?$args;
    }
    
    # PHP processing
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
    
    # Deny access to sensitive files
    location ~ /\.(ht|git|svn) {
        deny all;
    }
}
```

**How It Works**:

```
Request: GET /2024/01/my-post

Step 1: try_files $uri
  Check: /var/www/wordpress/2024/01/my-post
  Result: Not a file

Step 2: try_files $uri/
  Check: /var/www/wordpress/2024/01/my-post/
  Result: Not a directory

Step 3: Fallback /index.php?$args
  URI: /index.php?/2024/01/my-post
  Match: location ~ \.php$
  Action: Pass to PHP-FPM
  WordPress: Parse permalink, query database
  Response: Blog post content
```

### Example 6: A/B Testing with Cookie-Based Routing

**Split Traffic by Cookie**:

```nginx
http {
    map $cookie_variant $backend {
        default     backend_a;
        "b"         backend_b;
    }
    
    upstream backend_a {
        server app_a:8080;
    }
    
    upstream backend_b {
        server app_b:8080;
    }
    
    server {
        location / {
            # Set cookie if not present
            if ($cookie_variant = "") {
                # Random selection (50/50 split)
                set $variant "a";
                add_header Set-Cookie "variant=a; Path=/; Max-Age=86400";
            }
            
            proxy_pass http://$backend;
            proxy_set_header Host $host;
        }
    }
}
```

**User Experience**:

```
User 1 (First Visit):
  Cookie: None
  Assigned: Variant A
  Response: Set-Cookie: variant=a
  Served by: backend_a

User 1 (Return Visit):
  Cookie: variant=a
  Served by: backend_a (consistent experience)

User 2 (First Visit):
  Cookie: None
  Assigned: Variant B
  Response: Set-Cookie: variant=b
  Served by: backend_b
```

---

## 4. Trade-offs & Pitfalls

### rewrite vs return Performance

**Performance Comparison**:

```nginx
# SLOW: rewrite with regex
location /old {
    rewrite ^/old/(.*)$ https://new.com/$1 permanent;
}

Processing:
  1. Compile regex: ^/old/(.*)$
  2. Execute pattern match
  3. Capture group: (.*)
  4. Substitute: $1
  5. Generate redirect
  Time: ~10-50 microseconds

# FAST: return directive
location /old {
    return 301 https://new.com$request_uri;
}

Processing:
  1. Generate redirect with variable
  Time: ~1-5 microseconds

Speed difference: 5-10x faster with return
```

**When to Use Each**:

```
Use return When:
  ✓ Simple redirects
  ✓ No pattern matching needed
  ✓ Static replacements
  ✓ Performance critical

Use rewrite When:
  ✓ Pattern extraction needed
  ✓ Complex transformations
  ✓ Conditional matching
  ✓ Capture groups required
```

### try_files with Proxy Backend

**Common Mistake**:

```nginx
# WRONG: Proxy without protocol
location / {
    try_files $uri @backend;
}

location @backend {
    proxy_pass backend;  # ← Missing http://
}

# Error: "proxy_pass cannot have URI part in location given by regular expression"
```

**Correct Usage**:

```nginx
location / {
    try_files $uri @backend;
}

location @backend {
    proxy_pass http://backend;  # ← Correct
}
```

### Rewrite Flag Confusion

**last vs break**:

```nginx
# Scenario 1: Use last to find new location
server {
    location /api-v1 {
        rewrite ^/api-v1/(.*)$ /api-v2/$1 last;  # ← Find /api-v2 location
    }
    
    location /api-v2 {
        proxy_pass http://new_backend;
    }
}

# Scenario 2: Use break to stay in location
server {
    location /cache {
        rewrite ^/cache/(.*)$ /data/$1 break;  # ← Stay here
        root /var/www;  # Serves /var/www/data/*
    }
}

# Scenario 3: Wrong flag causes issues
server {
    location /test {
        rewrite ^/test$ /modified break;  # ← break used
        proxy_pass http://backend;  # ← But proxy after rewrite
        # URI sent to backend: /modified (correct)
    }
    
    location /test2 {
        rewrite ^/test2$ /modified last;  # ← last used
        proxy_pass http://backend;  # ← Never executes!
        # Because 'last' restarts location matching
    }
}
```

### if Directive Limitations

**The "if is evil" Problem**:

```nginx
# DANGEROUS: if with certain directives
location / {
    if ($request_uri = /special) {
        proxy_pass http://backend;  # ← Can cause issues
    }
}

# Problems:
# 1. Proxy might not work correctly
# 2. Other directives in location might not execute
# 3. Unexpected behavior with rewrites
```

**Safe Alternatives**:

```nginx
# GOOD: Separate location
location = /special {
    proxy_pass http://backend;
}

# GOOD: Use map
map $request_uri $is_special {
    /special    1;
    default     0;
}

location / {
    if ($is_special = 1) {
        return 200 "Special handling";
    }
}

# GOOD: Use try_files
location / {
    try_files $uri @special;
}

location @special {
    proxy_pass http://backend;
}
```

**Safe if Conditions**:

```
Generally Safe:
  ✓ return directive
  ✓ rewrite with last/redirect/permanent
  ✓ set variable

Generally Unsafe:
  ✗ proxy_pass
  ✗ fastcgi_pass
  ✗ root/alias
  ✗ Multiple directives in if block
```

---

## 5. Mental Models

### The GPS Navigation Analogy

**Routing = GPS Route Calculation**

```
Destination Input (URL):
  User: "Take me to /products/laptop"
  GPS: Calculating route...
  NGINX: Matching location blocks...

Route Options (Location Blocks):
  Option 1: Exact match (=)
    GPS: "This is the exact address"
    NGINX: location = /products/laptop
    Priority: Highest (direct match)
  
  Option 2: Prefix match (^~)
    GPS: "This road leads there"
    NGINX: location ^~ /products/
    Priority: High (known path)
  
  Option 3: Regex match (~)
    GPS: "Pattern matches multiple routes"
    NGINX: location ~ /products/\w+
    Priority: Medium (pattern matching)

Rewrite (Detour):
  GPS: "Road closed, rerouting"
  NGINX: rewrite /old-path /new-path
  
  last flag: Calculate new route from scratch
  break flag: Continue on current route
  redirect: Tell user about new route
  permanent: Update maps with new route

try_files (Multiple Attempts):
  GPS: "Trying main road"
  Result: Closed
  GPS: "Trying alternate route"
  Result: Closed
  GPS: "Taking backup route"
  Result: Success!
  
  NGINX: try_files $uri $uri/ /index.html
  Try 1: File
  Try 2: Directory
  Try 3: Fallback

Named Locations (Hidden Routes):
  GPS: "Secret shortcut (locals only)"
  NGINX: location @backend
  Access: Only through internal redirects
  Not visible: To external requests
```

### The Restaurant Order Routing Analogy

**Request Processing = Restaurant Kitchen**

```
Customer Order (HTTP Request):
  Customer: "I'd like the chef's special"
  Request: GET /special
  Host: Takes order, routes to kitchen

Rewrite Rules (Menu Changes):
  Host: "Chef's special is now item #42"
  Rewrite: /special → /menu/item/42
  
  last flag: "Let me check the updated menu"
    (Search menu again with new item)
  
  break flag: "Got it, proceeding to kitchen"
    (Continue with this order)

try_files (Ingredient Checking):
  Chef: "Do we have fresh salmon?"
    Check: Fresh (try_files $uri)
    Result: No
  
  Chef: "Do we have frozen salmon?"
    Check: Frozen (try_files $uri/)
    Result: No
  
  Chef: "Okay, substitute with chicken"
    Fallback: Chicken (try_files /fallback)
    Result: Yes → Prepare chicken dish

Named Locations (Kitchen Stations):
  Station @grill: Grilling station
  Station @fryer: Frying station
  Station @prep: Prep station
  
  Access: Only by kitchen staff (internal)
  Not on: Customer menu (external requests blocked)
  
  Order routing:
    Steak order → @grill station
    Fries order → @fryer station

Error Handling (Wrong Orders):
  Order issue: Item not available (404)
  Error page: "Sorry, we're out"
  Named location: @out_of_stock
  Action: Suggest alternatives

Multiple Kitchens (Upstream Backends):
  Main kitchen: Regular orders
  Pastry kitchen: Desserts
  Bar: Drinks
  
  Router (Host): Determines which kitchen
  Based on: Order type (location blocks)
```

---

## 6. Key Takeaways

### Rewrite Rules Essentials

```
Syntax: rewrite regex replacement [flag];

Flags:
  last:     Stop rewrites, search locations again
  break:    Stop rewrites, continue in location
  redirect: Return 302 temporary redirect
  permanent: Return 301 permanent redirect

Performance:
  return > rewrite
  Use return for simple redirects
  Use rewrite for pattern matching
```

### try_files Best Practices

```nginx
# Pattern 1: Static site with fallback
location / {
    try_files $uri $uri/ /index.html;
}

# Pattern 2: Cache then proxy
location / {
    try_files /cache$uri @backend;
}

location @backend {
    proxy_pass http://backend;
}

# Pattern 3: Multiple fallbacks
location / {
    try_files $uri $uri/index.html $uri.html @app;
}

# Pattern 4: 404 if not found
location / {
    try_files $uri $uri/ =404;
}
```

### Routing Decision Tree

```
1. Choose return if:
   ✓ Simple redirect
   ✓ No pattern matching
   ✓ Static URL transformation

2. Choose rewrite if:
   ✓ Pattern extraction needed
   ✓ Capture groups required
   ✓ Complex transformations

3. Choose try_files if:
   ✓ File existence checking
   ✓ Multiple fallback options
   ✓ SPA routing

4. Choose map if:
   ✓ Many conditional routes
   ✓ Variable-based routing
   ✓ Cleaner than multiple if blocks
```

### Common Patterns

```nginx
# 1. Simple redirect
server {
    server_name old.com;
    return 301 https://new.com$request_uri;
}

# 2. SEO-friendly rewrites
rewrite ^/product-(\d+)$ /products/$1 permanent;

# 3. SPA routing
location / {
    try_files $uri /index.html;
}

# 4. API versioning
location /api/v1/ {
    rewrite ^/api/v1/(.*)$ /api/v2/$1 last;
}

location /api/v2/ {
    proxy_pass http://backend;
}

# 5. Cache fallback
location / {
    try_files /cache$uri @dynamic;
}

# 6. Error handling
error_page 404 @notfound;

location @notfound {
    return 404 "Custom not found page";
}
```

### Performance Optimization

```
Avoid:
  ❌ Complex regex in hot paths
  ❌ Multiple rewrite iterations
  ❌ if with proxy_pass
  ❌ Unnecessary file system checks

Prefer:
  ✓ return over rewrite
  ✓ Exact location matches
  ✓ Named locations for fallbacks
  ✓ map for complex conditionals
  ✓ try_files for file checks
```

### Debugging Checklist

```
☑ Enable rewrite_log for debugging
☑ Check error_log for cycles
☑ Test rewrite patterns with curl
☑ Verify location match order
☑ Confirm flag behavior (last vs break)
☑ Check for infinite redirect loops
☑ Validate regex patterns
☑ Test all fallback paths
☑ Monitor performance impact
☑ Document complex routing logic
```

### Security Considerations

```
☑ Validate external input in rewrites
☑ Prevent path traversal (../)
☑ Limit regex complexity (DoS prevention)
☑ Use named locations for sensitive routes
☑ Sanitize variables in rewrites
☑ Set appropriate error pages
☑ Don't expose internal paths
☑ Rate limit redirect endpoints
```

**NGINX routing provides powerful URL manipulation through rewrites, flexible fallback strategies with try_files, and clean internal request handling with named locations. Master these tools to build sophisticated, maintainable routing configurations.**

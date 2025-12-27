# Foundations & NGINX Basics

## 1. Concept Overview

### What is NGINX?

NGINX (pronounced "engine-X") is a powerful, open-source software that serves multiple critical functions in modern web infrastructure:

**Primary Functions**:
1. **Web Server**: Delivers static content (HTML, CSS, JavaScript, images) directly to clients
2. **Reverse Proxy**: Sits between clients and backend application servers, forwarding requests and responses
3. **Load Balancer**: Distributes incoming traffic across multiple backend servers
4. **HTTP Cache**: Stores responses to reduce backend load and improve performance
5. **API Gateway**: Routes and manages API traffic in microservices architectures

**Why NGINX Exists**:

Traditional web servers like Apache were designed in the 1990s when web traffic patterns were different:
- Fewer concurrent connections
- Less traffic per server
- Different resource constraints

```
Apache Architecture (Process-Based):
  Request 1 → Process 1 (separate memory space)
  Request 2 → Process 2 (separate memory space)
  Request 3 → Process 3 (separate memory space)
  ...
  Request 10,000 → Process 10,000
  
Problems at Scale:
  - Each process uses 1-5 MB memory
  - 10,000 connections = 10-50 GB memory!
  - Context switching overhead between processes
  - Cannot handle high concurrency efficiently
```

NGINX was created in 2002 by Igor Sysoev to solve the "C10K problem" (handling 10,000 concurrent connections):

```
NGINX Architecture (Event-Based):
  Requests 1-10,000 → Single Master Process
                    → Worker Processes (typically = CPU cores)
                    → Each worker handles thousands of connections
  
Advantages:
  - Minimal memory per connection (~1-2 KB)
  - 10,000 connections = ~10-20 MB memory
  - No context switching overhead
  - Efficient handling of many concurrent connections
```

### The Problem NGINX Solves

**Problem 1: High Concurrency**

Modern websites need to handle many simultaneous users:

```
E-commerce Site During Sale:
  - 100,000 concurrent users browsing
  - Each user makes multiple requests:
    * HTML page
    * 10-50 CSS/JS files
    * 20-100 images
    
Total: 500,000+ concurrent connections

Traditional Web Server:
  ✗ Cannot handle efficiently
  ✗ High memory usage
  ✗ Performance degrades

NGINX:
  ✓ Handles efficiently with event-driven architecture
  ✓ Low memory footprint
  ✓ Consistent performance
```

**Problem 2: Static Content Delivery**

Applications often mix static and dynamic content:

```
Typical Web Page:
  - HTML: Generated dynamically by application
  - CSS files: Static, rarely change
  - JavaScript files: Static, rarely change
  - Images: Static, don't change
  - Videos: Static, large files

Inefficient Approach:
  All requests → Application Server
  Application loads, processes, returns static files
  Wasted CPU cycles
  Higher latency

NGINX Approach:
  Static requests → NGINX serves directly from disk
  Dynamic requests → NGINX forwards to application
  Application server freed to handle business logic
  Significantly faster static file delivery
```

**Problem 3: Application Server Protection**

Application servers (Node.js, Python, PHP) need protection:

```
Without Reverse Proxy:
  Internet → Application Server
  
Vulnerabilities:
  - Direct exposure to attacks
  - No request filtering
  - Application handles SSL/TLS (CPU intensive)
  - Application manages connections
  - No request buffering

With NGINX Reverse Proxy:
  Internet → NGINX → Application Server
  
Protection:
  ✓ NGINX filters malicious requests
  ✓ NGINX handles SSL/TLS termination
  ✓ NGINX buffers slow clients
  ✓ Application focuses on business logic
  ✓ Additional security layer
```

**Problem 4: Scaling Horizontally**

Single application server has capacity limits:

```
Single Server Architecture:
  Clients → Single Application Server
  
Limits:
  - Maximum throughput: 1,000 requests/second
  - Server failure = complete outage
  - No geographic distribution
  - Expensive vertical scaling (bigger servers)

Load Balanced Architecture:
  Clients → NGINX Load Balancer → Multiple Application Servers
  
Benefits:
  ✓ Throughput: 10,000+ requests/second (10 servers)
  ✓ Redundancy: Server failure doesn't cause outage
  ✓ Geographic distribution possible
  ✓ Cost-effective horizontal scaling (more smaller servers)
```

### Core Architecture Concepts

**Event-Driven, Non-Blocking Architecture**:

```
Traditional Blocking Model (Apache):

Request arrives:
  1. Create/allocate thread/process
  2. Read request → BLOCKS until complete
  3. Process request
  4. Write response → BLOCKS until complete
  5. Close connection
  6. Deallocate thread/process

If step 2 or 4 waits (slow client/network):
  Entire thread/process idle
  Memory wasted
  Cannot handle other requests

---

NGINX Non-Blocking Model:

Request arrives:
  1. Accept connection (non-blocking)
  2. Register event: "data available to read"
  3. Continue handling other connections
  4. When data available: Read chunk
  5. Register event: "ready to write"
  6. When socket writable: Write chunk
  7. Handle thousands of connections concurrently

Single worker process:
  - Handles 10,000+ connections
  - Uses event loop (like Node.js)
  - Efficient CPU utilization
  - Minimal memory per connection
```

**Master-Worker Process Model**:

```
NGINX Process Architecture:

[Master Process]
  - Reads configuration
  - Manages worker processes
  - Handles signals (reload, restart)
  - Binds to ports (80, 443)
  
  ├─ [Worker Process 1] (CPU core 1)
  │   Handles subset of connections
  │   
  ├─ [Worker Process 2] (CPU core 2)
  │   Handles subset of connections
  │   
  ├─ [Worker Process 3] (CPU core 3)
  │   Handles subset of connections
  │   
  └─ [Worker Process 4] (CPU core 4)
      Handles subset of connections

Connection Distribution:
  New connection → OS assigns to worker
  Each worker independent
  No shared memory (isolation)
  Kernel does load balancing across workers
```

**Configuration Structure**:

NGINX uses a hierarchical configuration structure:

```
nginx.conf structure:

[Events Context]
  - Worker connections
  - Event model selection
  
[HTTP Context]
  - HTTP-level settings
  - MIME types
  - Logging
  - Timeouts
  
  [Server Context #1]
    - Listen directives (ports)
    - Server name (domain)
    
    [Location Context #1]
      - Specific URL pattern
      - Handling directives
      
    [Location Context #2]
      - Another URL pattern
      - Different handling
  
  [Server Context #2]
    - Another domain/port
    
    [Location Context]
      - URL handling
```

**Key Concepts Hierarchy**:

```
1. NGINX Instance
   ├─ 2. Master Process
   │    └─ 3. Worker Processes (typically = CPU cores)
   │         └─ 4. Connections (many per worker)
   │              └─ 5. Requests (can be multiple per connection with HTTP/1.1 keepalive)
   │
   └─ Configuration Structure:
        ├─ Main Context (process-level)
        ├─ Events Context (connection handling)
        └─ HTTP Context (HTTP settings)
             └─ Server Contexts (virtual hosts)
                  └─ Location Contexts (URL routing)
```

---

## 2. Core Theory

### Event-Driven Architecture Deep Dive

**What is an Event?**

An event is a notification that something has happened:

```
Network Events:
  - Socket readable (data available to read)
  - Socket writable (buffer has space to write)
  - Connection accepted (new client)
  - Connection closed (client disconnected)
  - Timeout occurred (no activity for X seconds)

File System Events:
  - File readable (data available)
  - File opened successfully
  - File write completed
```

**Event Loop Mechanism**:

```
NGINX Worker Process Event Loop:

1. Initialize:
   event_queue = []
   connection_pool = []

2. Main Loop (runs forever):
   while true:
       // Wait for events (non-blocking system call)
       events = get_events(timeout=1ms)
       
       for each event in events:
           if event.type == CONNECTION_READABLE:
               data = read_non_blocking(event.connection)
               process_request(data)
               register_event(event.connection, WRITABLE)
           
           elif event.type == CONNECTION_WRITABLE:
               write_non_blocking(event.connection, response_data)
               if write_complete:
                   register_event(event.connection, READABLE)
           
           elif event.type == NEW_CONNECTION:
               accept_connection()
               register_event(new_connection, READABLE)
           
           elif event.type == TIMEOUT:
               close_connection(event.connection)
       
       // Continue to next iteration immediately
       // Handles thousands of events per loop iteration
```

**Comparison: Blocking vs. Non-Blocking**:

```
Blocking I/O (Traditional):

function handle_request():
    data = read(socket)  // BLOCKS until all data received
    result = process(data)
    write(socket, result)  // BLOCKS until all data sent
    close(socket)

Timeline:
  0ms:    read() called
  0-100ms: WAITING for client to send data (idle)
  100ms:  Data received
  105ms:  Processing complete
  105ms:  write() called
  105-150ms: WAITING for client to receive (idle)
  150ms:  Complete

Total time: 150ms
Idle time: 95ms (63% wasted)
Cannot handle other requests during idle time

---

Non-Blocking I/O (NGINX):

function handle_request():
    if data_available:
        data = read_non_blocking(socket)  // Returns immediately
        if data_complete:
            result = process(data)
            write_non_blocking(socket, result)  // Returns immediately
    
    if write_complete:
        close_connection()

Timeline for Connection #1:
  0ms:    Try read → No data yet, return immediately
  0ms:    Handle other connections
  100ms:  Event: data available on Connection #1
  100ms:  Read data, process, queue write
  100ms:  Continue handling other connections
  150ms:  Event: socket writable on Connection #1
  150ms:  Write data, complete

Same total time: 150ms
But handled 1000+ other connections during wait times
No wasted idle time
```

### Process Model Details

**Master Process Responsibilities**:

1. **Configuration Management**:
```
Master Process Actions:

Startup:
  1. Read nginx.conf
  2. Parse configuration
  3. Validate syntax
  4. Initialize modules
  5. Bind to network ports (80, 443, etc.)
  6. Spawn worker processes

Configuration Reload:
  1. Receive SIGHUP signal
  2. Load new configuration
  3. Validate new configuration
  4. If valid:
     - Spawn new workers with new config
     - Signal old workers to gracefully shutdown
     - Old workers finish current requests
     - Old workers exit
  5. If invalid:
     - Keep running with old configuration
     - Log error

Graceful Shutdown:
  1. Receive SIGTERM or SIGQUIT
  2. Stop accepting new connections
  3. Signal workers to finish current requests
  4. Wait for all requests to complete
  5. Clean shutdown
```

2. **Worker Process Management**:
```
Master Process Monitoring:

Continuous monitoring:
  for each worker process:
      if worker_crashed:
          log_error("Worker PID " + worker.pid + " crashed")
          spawn_new_worker()
      
      if worker_frozen:
          log_error("Worker PID " + worker.pid + " not responding")
          kill_worker()
          spawn_new_worker()

Result:
  - Automatic recovery from worker crashes
  - Service continues uninterrupted
  - Master process ensures always N workers running
```

**Worker Process Responsibilities**:

```
Worker Process Lifecycle:

1. Initialization:
   - Inherit socket file descriptors from master
   - Initialize event system (epoll, kqueue)
   - Load configuration into memory
   - Initialize connection pool
   - Enter event loop

2. Request Handling:
   while running:
       - Accept new connections (share load with other workers)
       - Read client requests
       - Process request (lookup location, apply rules)
       - Generate or proxy request
       - Send response to client
       - Maintain connection (if keepalive)
       - Log access and errors

3. Graceful Shutdown:
   - Stop accepting new connections
   - Finish processing current requests
   - Close all connections
   - Free resources
   - Exit
```

**Worker Count Configuration**:

```
Optimal Worker Count:

General Rule:
  worker_processes = Number of CPU cores

Reasoning:
  - Each worker is CPU-bound
  - More workers than cores = context switching overhead
  - Fewer workers than cores = underutilized CPU

Examples:

4-core server:
  worker_processes 4;

8-core server with hyperthreading (16 logical cores):
  worker_processes 8;  # Use physical cores, not logical

Auto-detection:
  worker_processes auto;  # NGINX detects CPU cores

Special Cases:

I/O intensive workload (lots of disk reads):
  worker_processes = CPU cores + 2
  Extra workers handle blocking I/O

Dedicated reverse proxy (no disk I/O):
  worker_processes = CPU cores
  Pure network I/O benefits from exact match
```

### Configuration Contexts

**Context Hierarchy**:

```
Main Context (outermost):
  - Process-level directives
  - user, worker_processes, error_log
  - No specific block, just top level

Events Context:
  events {
      # Connection handling
      worker_connections 1024;
  }

HTTP Context:
  http {
      # HTTP-level settings
      include mime.types;
      default_type application/octet-stream;
      
      # Can contain multiple server blocks
      server {
          # Virtual host settings
          listen 80;
          server_name example.com;
          
          # Can contain multiple location blocks
          location / {
              # URL-specific handling
              root /var/www/html;
          }
          
          location /api/ {
              proxy_pass http://backend;
          }
      }
  }
```

**Directive Inheritance**:

```
Inheritance Rules:

Child contexts inherit from parent contexts
Child contexts can override parent settings

Example:

http {
    # Applies to all server blocks unless overridden
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    
    server {
        # Inherits access_log and error_log from http context
        listen 80;
        server_name example.com;
        
        location / {
            # Inherits logs from server (which inherited from http)
            root /var/www/html;
        }
        
        location /admin/ {
            # Overrides inherited access_log
            access_log /var/log/nginx/admin_access.log;
            # Still inherits error_log from server
            root /var/www/admin;
        }
    }
    
    server {
        # Separate server block
        # Inherits from http context independently
        listen 80;
        server_name another.com;
        
        # Override error_log for this server
        error_log /var/log/nginx/another_error.log;
        
        location / {
            root /var/www/another;
        }
    }
}
```

**Context-Specific Directives**:

```
Main Context Only:
  - user (run workers as this user)
  - worker_processes (number of workers)
  - pid (process ID file location)

Events Context Only:
  - worker_connections (max connections per worker)
  - use (event model: epoll, kqueue, etc.)

HTTP Context:
  - include (include other config files)
  - default_type (default MIME type)
  - keepalive_timeout (connection keepalive)
  - server {} (virtual host definition)

Server Context:
  - listen (port binding)
  - server_name (domain name matching)
  - location {} (URL pattern matching)
  - ssl_certificate (SSL cert file)

Location Context:
  - root (document root)
  - alias (path mapping)
  - proxy_pass (reverse proxy target)
  - return (immediate response)
  - try_files (file existence checking)
```

### Request Processing Flow

**Complete Request Lifecycle**:

```
1. Connection Acceptance:
   Client → SYN packet → Server
   Server → SYN-ACK → Client
   Client → ACK → Server
   TCP connection established
   
   NGINX:
   - Master process listening on port 80
   - OS assigns connection to worker process
   - Worker accepts connection
   - Registers socket in event system

2. Request Reading:
   Client sends HTTP request:
     GET /index.html HTTP/1.1
     Host: example.com
     User-Agent: Mozilla/5.0
     ...
   
   NGINX worker:
   - Event: socket readable
   - Read data non-blocking
   - Parse HTTP request
   - Validate request format

3. Server Block Selection:
   NGINX matches request to server block:
   
   Matching criteria (in order):
   a) IP:Port match
   b) Host header match (server_name)
   c) Default server
   
   Example:
     Request Host: example.com:80
     
     Matches:
     server {
         listen 80;
         server_name example.com;
         ...
     }

4. Location Block Selection:
   NGINX matches URI to location blocks:
   
   Request URI: /images/photo.jpg
   
   Matching process:
   a) Exact match: location = /images/photo.jpg
   b) Preferential prefix: location ^~ /images/
   c) Regex (first match): location ~ \.jpg$
   d) Prefix match: location /images/
   
   Selected location determines handling

5. Request Processing:
   Based on location directives:
   
   Option A: Serve static file
     - Construct file path: root + URI
     - Check file existence
     - Check permissions
     - Read file
     - Determine MIME type
     - Prepare response
   
   Option B: Proxy to backend
     - Resolve backend server
     - Establish backend connection
     - Forward request
     - Wait for backend response
     - Forward response to client
   
   Option C: Return immediate response
     - Generate response (redirect, error, etc.)
     - No file access or proxying

6. Response Generation:
   - Build HTTP response headers
   - Add server identification
   - Add content type
   - Add content length
   - Add date/time
   - Add custom headers

7. Response Sending:
   - Event: socket writable
   - Write response non-blocking
   - May require multiple write operations
   - Track bytes sent

8. Connection Handling:
   HTTP/1.0 (no keepalive):
     - Close connection after response
     
   HTTP/1.1 (keepalive):
     - Keep connection open
     - Wait for next request
     - Timeout after keepalive_timeout
     - Close if timeout or client closes

9. Logging:
   - Access log: Request details and response status
   - Error log: Any errors during processing
```

**Example Request Flow Diagram**:

```
Client Request: GET /api/users HTTP/1.1
                Host: example.com

Step-by-Step:

1. TCP Connection
   Client ←→ NGINX Worker #2

2. Read Request
   Worker #2: Parse HTTP request
   
3. Server Selection
   server_name example.com → Matched

4. Location Selection
   URI: /api/users
   location /api/ → Matched
   
5. Proxy Processing
   location /api/ {
       proxy_pass http://backend;
   }
   
6. Backend Connection
   NGINX ←→ Backend Server (app:3000)
   
7. Forward Request
   NGINX → Backend: GET /api/users
   
8. Backend Processing
   Backend: Query database, generate response
   
9. Backend Response
   Backend → NGINX: HTTP/1.1 200 OK
                     Content-Type: application/json
                     {"users": [...]}
   
10. Forward Response
    NGINX → Client: HTTP/1.1 200 OK
                    {"users": [...]}

11. Connection Keepalive
    Connection remains open for next request

Total Time: 150ms
  - TCP handshake: 20ms
  - Request read: 5ms
  - Backend processing: 100ms
  - Response send: 25ms
```

### HTTP Request Parsing

**Request Structure**:

```
HTTP Request Format:

[Request Line]
[Headers]
[Empty Line]
[Body - optional]

Example:

POST /api/data HTTP/1.1                    ← Request Line
Host: example.com                           ← Headers start
User-Agent: Mozilla/5.0                     
Content-Type: application/json             
Content-Length: 27                         
Connection: keep-alive                     ← Headers end
                                            ← Empty line
{"name":"John","age":30}                   ← Body
```

**NGINX Parsing Process**:

```
Parsing State Machine:

State 1: Read Request Line
  Read until \r\n
  Parse: Method URI Protocol
  Example: GET /index.html HTTP/1.1
  
  Store:
    $request_method = "GET"
    $uri = "/index.html"
    $server_protocol = "HTTP/1.1"

State 2: Read Headers
  while true:
      line = read_until(\r\n)
      
      if line empty:
          break  // End of headers
      
      parse_header(line)
      
      Examples:
        Host: example.com → $host = "example.com"
        User-Agent: Mozilla → $http_user_agent = "Mozilla"
        Cookie: session=abc → $http_cookie = "session=abc"

State 3: Read Body (if Content-Length > 0)
  bytes_to_read = Content-Length header
  body_data = read(bytes_to_read)
  
  Store:
    $request_body = body_data

State 4: Validation
  - Check protocol version (HTTP/1.0, HTTP/1.1, HTTP/2)
  - Validate required headers (Host for HTTP/1.1)
  - Check method allowed
  - Validate Content-Length if present

State 5: Ready for Processing
  Request completely parsed
  All data available in variables
  Ready to match server and location
```

---

## 3. Practical Examples

### Example 1: Minimal Working Configuration

**Simplest Possible NGINX Config**:

```nginx
# /etc/nginx/nginx.conf

# Main context
user www-data;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /var/run/nginx.pid;

# Events context
events {
    worker_connections 1024;
}

# HTTP context
http {
    # Server context
    server {
        # Listen on port 80
        listen 80;
        
        # Server name (domain)
        server_name localhost;
        
        # Location context
        location / {
            # Serve files from this directory
            root /var/www/html;
            # Default file
            index index.html;
        }
    }
}
```

**What This Configuration Does**:

```
1. Process Configuration:
   - Runs workers as www-data user (security)
   - Creates workers automatically based on CPU cores
   - Logs errors to /var/log/nginx/error.log

2. Connection Handling:
   - Each worker can handle 1024 concurrent connections
   - Total capacity: workers × 1024 connections

3. HTTP Server:
   - Listens on port 80
   - Responds to requests for "localhost"
   - Serves files from /var/www/html
   - Default file: index.html

Request Example:
  curl http://localhost/
  → NGINX serves /var/www/html/index.html
  
  curl http://localhost/about.html
  → NGINX serves /var/www/html/about.html
```

### Example 2: Static File Server

**Complete Static Website Configuration**:

```nginx
http {
    # MIME types
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log warn;
    
    # Performance
    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;
    
    # Server block
    server {
        listen 80;
        server_name example.com www.example.com;
        
        # Document root
        root /var/www/example.com;
        index index.html index.htm;
        
        # Main location
        location / {
            try_files $uri $uri/ =404;
        }
        
        # Static assets with caching
        location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
        
        # Deny access to hidden files
        location ~ /\. {
            deny all;
            access_log off;
            log_not_found off;
        }
    }
}
```

**File Structure Example**:

```
/var/www/example.com/
  ├── index.html
  ├── about.html
  ├── contact.html
  ├── css/
  │   ├── style.css
  │   └── responsive.css
  ├── js/
  │   ├── app.js
  │   └── utils.js
  └── images/
      ├── logo.png
      ├── banner.jpg
      └── photo1.jpg
```

**Request Handling Examples**:

```
Request 1: GET http://example.com/
  1. Match server block: server_name example.com
  2. Match location: location /
  3. try_files $uri $uri/ =404
     - Try /index.html → EXISTS
  4. Serve /var/www/example.com/index.html
  5. Return 200 OK

Request 2: GET http://example.com/about.html
  1. Match server: example.com
  2. Match location: location /
  3. try_files $uri $uri/ =404
     - Try /about.html → EXISTS
  4. Serve /var/www/example.com/about.html
  5. Return 200 OK

Request 3: GET http://example.com/css/style.css
  1. Match server: example.com
  2. Match location: location ~* \.(css)$
  3. Serve /var/www/example.com/css/style.css
  4. Add headers:
     Expires: [1 year from now]
     Cache-Control: public, immutable
  5. Return 200 OK

Request 4: GET http://example.com/.git/config
  1. Match server: example.com
  2. Match location: location ~ /\.
  3. deny all → Return 403 Forbidden
  4. No file access (security protection)
```

### Example 3: Basic Reverse Proxy

**Proxy to Application Server**:

```nginx
# Application server running on localhost:3000

http {
    # Upstream definition
    upstream app_backend {
        server 127.0.0.1:3000;
    }
    
    server {
        listen 80;
        server_name app.example.com;
        
        # Proxy all requests to backend
        location / {
            proxy_pass http://app_backend;
            
            # Headers to preserve client info
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # Timeouts
            proxy_connect_timeout 10s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }
        
        # Static files served directly by NGINX
        location /static/ {
            alias /var/www/app/static/;
            expires 30d;
            add_header Cache-Control "public";
        }
    }
}
```

**Request Flow**:

```
Dynamic Request:
  Client → GET http://app.example.com/users
  
  NGINX:
    1. Matches server block: app.example.com
    2. Matches location: /
    3. proxy_pass to http://127.0.0.1:3000
    4. Forwards request with headers:
       GET /users HTTP/1.1
       Host: app.example.com
       X-Real-IP: 203.0.113.45
       X-Forwarded-For: 203.0.113.45
    5. Backend processes request
    6. NGINX forwards response to client

Static Request:
  Client → GET http://app.example.com/static/logo.png
  
  NGINX:
    1. Matches server block: app.example.com
    2. Matches location: /static/
    3. Maps to /var/www/app/static/logo.png
    4. Serves file directly (no backend involvement)
    5. Adds caching headers
    6. Returns to client

Result:
  - Dynamic content: Backend handles (database queries, etc.)
  - Static content: NGINX serves directly (faster)
  - Backend freed from serving static files
```

### Example 4: Multiple Worker Configuration

**Optimized for 8-Core Server**:

```nginx
# Tuned for high-performance server

user www-data;
worker_processes 8;  # Match CPU cores
worker_rlimit_nofile 65535;  # Max file descriptors

error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 8192;  # Connections per worker
    use epoll;  # Linux: efficient event model
    multi_accept on;  # Accept multiple connections at once
}

http {
    # Basic settings
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    
    # Buffer sizes
    client_body_buffer_size 128k;
    client_max_body_size 10m;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 16k;
    
    # Timeouts
    client_body_timeout 12;
    client_header_timeout 12;
    send_timeout 10;
    
    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    
    # Server configuration
    server {
        listen 80;
        server_name hightraffic.example.com;
        
        location / {
            root /var/www/html;
            index index.html;
        }
    }
}
```

**Performance Calculations**:

```
Configuration:
  - 8 worker processes
  - 8192 connections per worker
  - Total capacity: 8 × 8192 = 65,536 concurrent connections

Memory Usage Estimate:
  - Each connection: ~2 KB
  - Total: 65,536 × 2 KB = 128 MB for connections
  - Workers overhead: ~50 MB
  - Total: ~180 MB memory

Throughput Capacity:
  - Average request time: 100ms
  - Per connection throughput: 10 requests/second
  - Total capacity: 65,536 × 10 = 655,360 requests/second
  
Realistically:
  - Keep some headroom (80% capacity)
  - Practical limit: ~500,000 requests/second
```

### Example 5: Multiple Virtual Hosts

**Hosting Multiple Websites**:

```nginx
http {
    # Default server (catches undefined server names)
    server {
        listen 80 default_server;
        server_name _;
        
        return 444;  # Close connection without response
    }
    
    # Website 1
    server {
        listen 80;
        server_name site1.example.com;
        
        root /var/www/site1;
        index index.html;
        
        location / {
            try_files $uri $uri/ =404;
        }
    }
    
    # Website 2
    server {
        listen 80;
        server_name site2.example.com www.site2.example.com;
        
        root /var/www/site2;
        index index.php index.html;
        
        location / {
            try_files $uri $uri/ =404;
        }
        
        location ~ \.php$ {
            fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
            fastcgi_index index.php;
            include fastcgi_params;
        }
    }
    
    # Website 3 (reverse proxy to app)
    server {
        listen 80;
        server_name app.example.com;
        
        location / {
            proxy_pass http://127.0.0.1:3000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

**Server Selection Process**:

```
Request 1: Host: site1.example.com
  → Matches: server_name site1.example.com
  → Serves: /var/www/site1

Request 2: Host: www.site2.example.com
  → Matches: server_name site2.example.com www.site2.example.com
  → Serves: /var/www/site2

Request 3: Host: app.example.com
  → Matches: server_name app.example.com
  → Proxies: http://127.0.0.1:3000

Request 4: Host: unknown.com
  → No match found
  → Falls to: default_server
  → Returns: 444 (connection closed)

Request 5: Direct IP: http://203.0.113.10/
  → No Host header or IP used
  → Falls to: default_server
  → Returns: 444
```

---

## 4. Trade-offs & Pitfalls

### Worker Process Configuration

**Too Few Workers**:

```
Problem:
  4-core server with worker_processes 1

Impact:
  - Only 1 CPU core utilized (75% CPU wasted)
  - Single worker bottleneck
  - Lower throughput
  - No redundancy if worker hangs

Example:
  Server capacity: 4 cores × 10,000 req/sec = 40,000 req/sec potential
  Actual capacity: 1 worker = 10,000 req/sec
  Waste: 30,000 req/sec (75% capacity unused)
```

**Too Many Workers**:

```
Problem:
  4-core server with worker_processes 16

Impact:
  - Context switching overhead
  - Cache thrashing (poor CPU cache utilization)
  - Increased memory usage
  - No performance gain, possible degradation

Example:
  4 cores cannot run 16 processes simultaneously
  OS constantly switches between processes
  Each context switch: ~1-10 microseconds overhead
  At high request rates: significant performance loss
```

**Optimal Configuration**:

```
Best Practice:
  worker_processes auto;  # Let NGINX detect cores

Or explicitly:
  4 CPU cores → worker_processes 4;
  8 CPU cores → worker_processes 8;

Special Case (disk-intensive):
  If workload heavily uses disk I/O:
  worker_processes = CPU cores + 1 or + 2
  Extra workers handle blocking I/O operations
```

### Worker Connections Limits

**Too Low**:

```
Problem:
  worker_connections 512;
  worker_processes 4;
  Total capacity: 4 × 512 = 2,048 connections

Impact:
  - Connections rejected when limit reached
  - Error: "worker_connections are not enough"
  - Users see connection refused
  - Lost requests = lost business

Example Scenario:
  E-commerce site during sale
  5,000 concurrent users
  Capacity: 2,048 connections
  Result: 2,952 users cannot connect (59% rejection!)
```

**Too High**:

```
Problem:
  worker_connections 100000;
  worker_processes 4;
  Total capacity: 400,000 connections

Impact:
  - May exceed system limits
  - Requires increased system file descriptor limit
  - Higher memory usage (even if not all used)
  - Potential system instability

System Limits:
  Default Linux: 1024 file descriptors per process
  Need to increase:
    /etc/security/limits.conf
    worker_rlimit_nofile 100000;
```

**Right-Sizing**:

```
Formula:
  max_clients = worker_processes × worker_connections

Consider:
  - Each client connection = 1 file descriptor
  - Proxy connections = 2 file descriptors (client + backend)
  - File access = additional file descriptors

Example Calculation:
  Target: 10,000 concurrent connections
  Workers: 4
  Required: worker_connections = 10,000 / 4 = 2,500
  
  Add safety margin (20%): 2,500 × 1.2 = 3,000
  
  Configuration:
    worker_processes 4;
    worker_connections 3000;
    worker_rlimit_nofile 6000;  # 2× connections for safety
```

### Buffer Size Configuration

**Default Buffers Too Small**:

```
Problem:
  client_body_buffer_size 8k;  # Default
  User uploads 5 MB file

Impact:
  - Body doesn't fit in memory buffer
  - NGINX writes to temporary file on disk
  - Disk I/O = slow
  - Increased latency

Performance:
  Memory buffer: ~1ms
  Disk buffer: ~50-100ms (50-100× slower!)
```

**Buffers Too Large**:

```
Problem:
  client_body_buffer_size 10m;  # 10 MB per connection
  1000 concurrent uploads

Impact:
  - Memory usage: 1000 × 10 MB = 10 GB!
  - System may run out of memory
  - OOM killer may terminate NGINX
  - Service outage

Example:
  Server RAM: 8 GB
  OS overhead: 1 GB
  Available: 7 GB
  Buffers: 10 GB needed
  Result: System crashes
```

**Balanced Configuration**:

```
Strategy: Size buffers for common case, allow disk for exceptions

client_body_buffer_size 128k;  # Handles most requests
client_max_body_size 10m;      # Maximum allowed upload

Behavior:
  - Request < 128 KB: Handled in memory (fast)
  - Request 128 KB - 10 MB: Spills to disk (acceptable)
  - Request > 10 MB: Rejected (prevents abuse)

Reasoning:
  Most requests: < 128 KB (forms, JSON payloads)
  Occasional large files: Use disk (acceptable for uploads)
  Memory usage: Bounded and predictable
```

### Timeout Configuration

**Timeouts Too Short**:

```
Problem:
  proxy_read_timeout 5s;  # 5 seconds
  Backend query takes 10 seconds

Impact:
  - NGINX times out before backend finishes
  - Client sees 504 Gateway Timeout
  - Backend still processing (wasted work)
  - User frustration

Example:
  Report generation: 30 seconds
  Timeout: 5 seconds
  Result: Report never completes, always times out
```

**Timeouts Too Long**:

```
Problem:
  proxy_read_timeout 300s;  # 5 minutes
  Backend crashes immediately

Impact:
  - Client waits 5 minutes before seeing error
  - Connection held open unnecessarily
  - Resources wasted
  - Poor user experience

Example:
  Backend is down
  User clicks button
  Waits 5 minutes
  Finally sees error
  Terrible UX!
```

**Appropriate Timeouts**:

```
General Guidelines:

Fast endpoints (API queries):
  proxy_read_timeout 10s;
  proxy_connect_timeout 3s;

Moderate endpoints (form processing):
  proxy_read_timeout 30s;
  proxy_connect_timeout 5s;

Slow endpoints (reports, exports):
  proxy_read_timeout 120s;
  proxy_connect_timeout 10s;

Per-Location Configuration:
  location /api/quick {
      proxy_read_timeout 10s;
      proxy_pass http://backend;
  }
  
  location /api/reports {
      proxy_read_timeout 180s;  # 3 minutes for reports
      proxy_pass http://backend;
  }

Reasoning:
  Match timeout to expected operation time
  Add buffer (20-50% more than typical)
  Fail fast for truly broken requests
```

### Security Pitfalls

**Exposing Version Information**:

```
Default Behavior:
  HTTP/1.1 500 Internal Server Error
  Server: nginx/1.18.0  ← Version exposed!

Risk:
  - Attackers know exact version
  - Can exploit known vulnerabilities
  - Security through obscurity

Solution:
  server_tokens off;

Result:
  HTTP/1.1 500 Internal Server Error
  Server: nginx  ← No version information
```

**No Rate Limiting**:

```
Problem:
  No rate limiting configured

Attack Scenario:
  Attacker: 100,000 requests/second
  Server overwhelmed
  Legitimate users cannot connect
  DDoS success

Solution:
  limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;
  
  server {
      location / {
          limit_req zone=one burst=20;
      }
  }

Effect:
  Each IP: Maximum 10 requests/second
  Burst: Up to 20 requests allowed temporarily
  Excess: 503 Service Unavailable
  Server protected from abuse
```

**Default Server Misconfiguration**:

```
Problem:
  No default_server defined
  First server block acts as default

Risk:
  Access via IP: http://203.0.113.10/
  Routes to first server block (may be internal app)
  Unintended access to wrong application

Solution:
  server {
      listen 80 default_server;
      server_name _;
      return 444;  # Close connection
  }
  
  server {
      listen 80;
      server_name example.com;
      # Actual application
  }

Effect:
  Undefined hosts → Rejected
  IP access → Rejected
  Only valid server_name → Accepted
```

---

## 5. Mental Models

### The Restaurant Analogy

**NGINX = Restaurant Operations**

```
Restaurant Components:

Host/Hostess (Master Process):
  - Greets customers
  - Manages table assignments
  - Oversees waitstaff
  - Handles complaints
  - Doesn't serve directly

Waitstaff (Worker Processes):
  - Serve customers
  - Take orders
  - Deliver food
  - Handle multiple tables simultaneously
  - Independent operation

Tables (Connections):
  - Each customer occupies a table
  - Limited number of tables
  - Tables freed when customers leave

Kitchen (Backend Servers):
  - Prepares food (dynamic content)
  - Waiter relays orders
  - Waiter delivers finished dishes

Storage Room (Static File Storage):
  - Pre-packaged items (static files)
  - Waiter retrieves directly
  - No kitchen involvement needed

Restaurant Operations:

Scenario 1: Simple Order (Static Content)
  Customer: "I'll have water"
  Waiter: Gets water from storage
  No kitchen involvement
  Fast service

Scenario 2: Complex Order (Dynamic Content)
  Customer: "Custom salad with specific ingredients"
  Waiter: Relays order to kitchen
  Kitchen: Prepares custom salad
  Waiter: Delivers to customer
  Slower (kitchen time)

Scenario 3: Busy Period (High Traffic)
  100 customers arrive simultaneously
  4 waiters handle 25 customers each
  Efficient operation
  All customers served

Scenario 4: Understaffed (Too Few Workers)
  100 customers, only 1 waiter
  Long wait times
  Poor experience
  Customers leave (connections rejected)

Scenario 5: Overstaffed (Too Many Workers)
  4 tables, 20 waiters
  Waiters bump into each other
  Inefficiency
  No benefit

Optimal Configuration:
  - Waiters = Number of service areas (CPU cores)
  - Tables = Capacity (worker_connections)
  - Storage = Quick access (static files)
  - Kitchen = Complex work (backend)
```

### The Post Office Sorting Facility Analogy

**NGINX = Mail Distribution Center**

```
Facility Components:

Facility Manager (Master Process):
  - Oversees operations
  - Manages sorter staff
  - Doesn't sort mail directly
  - Handles facility issues

Mail Sorters (Worker Processes):
  - Sort incoming mail
  - Determine destination
  - Route to appropriate bin
  - Handle multiple pieces simultaneously

Sorting Bins (Upstream Groups):
  - Local delivery
  - Regional delivery
  - International delivery

Delivery Routes (Backend Servers):
  - Multiple trucks per route
  - Load balancing across trucks

Mail Sorting Process:

Incoming Mail (HTTP Request):
  1. Mail arrives at facility
  2. Sorter examines address
  3. Determines destination
  4. Places in appropriate bin
  5. Truck delivers to destination

Local Mail (Static Content):
  - Address: Same city
  - No truck needed
  - Direct from facility
  - Fast delivery

Regional Mail (Proxied Request):
  - Address: Different city
  - Load onto truck
  - Truck delivers
  - Return confirmation
  - Slower (travel time)

High Volume Handling:
  - 4 sorters work simultaneously
  - Each handles different section
  - Parallel processing
  - Efficient throughput

Sorting Rules (Configuration):
  - Zip code 90000-92999 → Bin A
  - Zip code 10000-12999 → Bin B
  - International → Bin C
  - Damaged/undeliverable → Rejection bin
```

### The Traffic Control Analogy

**NGINX = Traffic Management System**

```
Components:

Traffic Control Center (Master Process):
  - Monitors entire system
  - Coordinates traffic lights
  - Doesn't direct individual cars
  - Handles system issues

Traffic Lights (Worker Processes):
  - Direct individual vehicles
  - Make routing decisions
  - Handle multiple lanes
  - Operate independently

Roads (Connections):
  - Limited lane capacity
  - Congestion if exceeded
  - Smooth flow when properly managed

Destinations (Backend Servers):
  - Shopping district
  - Business district
  - Residential area

Traffic Flow:

Light Traffic (Normal Load):
  - Cars move freely
  - Minimal waits
  - Smooth operation
  - Quick destination reaching

Heavy Traffic (High Load):
  - All lanes utilized
  - Some waiting
  - Still organized
  - Eventually all reach destination

Gridlock (Overload):
  - Too many cars
  - All lanes full
  - New cars rejected (cannot enter)
  - Poor experience

Traffic Routing:

Route 1: Local Street (Static Files)
  - Destination: Nearby store
  - Direct path
  - Quick arrival
  - No highway needed

Route 2: Highway (Reverse Proxy)
  - Destination: Far location
  - Requires highway access
  - Longer travel time
  - More infrastructure

Optimization:
  - Lights synchronized (workers balanced)
  - Lanes utilized fully (worker_connections)
  - Alternative routes available (failover)
  - Bottlenecks identified and fixed
```

---

## 6. Key Takeaways

### Core Concepts Summary

1. **NGINX Architecture**
   - Event-driven, non-blocking I/O model
   - Master-worker process architecture
   - Efficient high-concurrency handling
   - Low memory footprint per connection

2. **Process Model**
   - Master process: Configuration and worker management
   - Worker processes: Handle client connections
   - Optimal workers = CPU cores
   - Each worker handles thousands of connections

3. **Configuration Structure**
   - Hierarchical contexts: main → events → http → server → location
   - Directives inherit from parent contexts
   - Child contexts can override parent directives
   - Modular, reusable configuration

4. **Request Processing**
   - Server block selection based on listen + server_name
   - Location matching with precedence rules
   - Static file serving or proxying
   - Non-blocking throughout entire lifecycle

5. **Performance Factors**
   - Worker count affects CPU utilization
   - Worker connections determine capacity
   - Buffer sizes balance memory and performance
   - Timeouts prevent resource waste

### Configuration Best Practices

```nginx
# Production-Ready Starter Configuration

user www-data;
worker_processes auto;  # Auto-detect CPU cores
worker_rlimit_nofile 65535;

error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 4096;
    use epoll;  # Linux
    multi_accept on;
}

http {
    # Basic settings
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Performance
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    
    # Timeouts
    keepalive_timeout 65;
    client_body_timeout 12;
    client_header_timeout 12;
    send_timeout 10;
    
    # Buffer sizes
    client_body_buffer_size 128k;
    client_max_body_size 10m;
    client_header_buffer_size 1k;
    
    # Security
    server_tokens off;
    
    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    
    # Server blocks
    include /etc/nginx/sites-enabled/*;
}
```

### Common Mistakes to Avoid

```
❌ Not setting worker_processes (defaults to 1)
   ✓ Use worker_processes auto;

❌ Worker connections too low (default 512)
   ✓ Set worker_connections 4096 or higher

❌ No rate limiting
   ✓ Implement limit_req directives

❌ Exposing version (server_tokens on)
   ✓ Set server_tokens off;

❌ No default_server defined
   ✓ Create catch-all default_server

❌ Timeouts too short or too long
   ✓ Match timeouts to actual operation times

❌ Buffers sized incorrectly
   ✓ Balance memory usage with performance needs

❌ Not monitoring error logs
   ✓ Regularly review logs for issues

❌ Single large configuration file
   ✓ Split into include files for maintainability

❌ No testing after configuration changes
   ✓ Always test with nginx -t before reload
```

### Performance Optimization Checklist

```
☑ worker_processes set to auto or number of CPU cores
☑ worker_connections set based on expected load
☑ worker_rlimit_nofile increased for high connections
☑ sendfile enabled for efficient static file serving
☑ tcp_nopush and tcp_nodelay enabled
☑ keepalive_timeout configured appropriately
☑ Buffer sizes tuned for your traffic patterns
☑ Timeouts set based on application requirements
☑ Logging configured (but not excessive)
☑ server_tokens disabled for security
☑ Static file locations configured
☑ Appropriate event model selected (epoll on Linux)
☑ Configuration tested and validated
☑ Monitoring and alerting set up
```

### Troubleshooting Common Issues

**Issue: "worker_connections are not enough"**
```
Problem: Too many concurrent connections
Solution: Increase worker_connections or add more workers
Check current: ps aux | grep nginx | wc -l
Increase: worker_connections 8192;
```

**Issue: "502 Bad Gateway"**
```
Problem: Backend not responding or down
Check: Backend service status
Solution: Restart backend or increase proxy_connect_timeout
```

**Issue: "connect() failed (111: Connection refused)"**
```
Problem: Cannot connect to upstream server
Check: Is backend listening on specified port?
Verify: netstat -tlnp | grep 3000
Solution: Start backend service or correct upstream address
```

**Issue: High CPU usage****
```
Problem: Too many workers or CPU-intensive operations
Check: top or htop
Solution: Verify worker_processes matches CPU cores
Consider: Add caching to reduce computation
```

**Issue: High memory usage**
```
Problem: Too many connections or large buffers
Check: free -m
Solution: Reduce worker_connections or buffer sizes
Monitor: Per-process memory usage
```

### Understanding NGINX Variables

**Common Built-in Variables**:
```
$remote_addr       Client IP address
$request_method    HTTP method (GET, POST, etc.)
$request_uri       Full original request URI
$uri               Current URI (may change with rewrites)
$args              URL query string
$host              Host header from request
$server_name       Server name that matched
$server_port       Port on which request received
$scheme            Protocol (http or https)
$request_time      Total request processing time
$upstream_response_time  Backend response time
```

**Usage Example**:
```nginx
log_format detailed '$remote_addr - $remote_user [$time_local] '
                   '"$request" $status $body_bytes_sent '
                   '"$http_referer" "$http_user_agent" '
                   'rt=$request_time uct=$upstream_connect_time '
                   'uht=$upstream_header_time urt=$upstream_response_time';

access_log /var/log/nginx/access.log detailed;
```

### Testing Configuration

**Basic Syntax Check**:
```bash
# Test configuration without affecting running instance
nginx -t

# Output if successful:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# If errors found:
# nginx: [emerg] unexpected "}" in /etc/nginx/nginx.conf:42
```

**Reload Configuration**:
```bash
# Reload configuration gracefully (no downtime)
nginx -s reload

# Or using systemd:
systemctl reload nginx

# Graceful reload process:
# 1. Master reads new configuration
# 2. Validates new configuration
# 3. Spawns new workers with new config
# 4. Signals old workers to finish current requests
# 5. Old workers exit gracefully
# 6. No connection drops
```

**Check Running Configuration**:
```bash
# Show master and worker processes
ps aux | grep nginx

# Check listening ports
ss -tlnp | grep nginx

# Check connection count
ss -s | grep ESTAB
```

### Scaling Considerations

**Single Server Limits**:
```
Typical NGINX Server Capacity:
  - 50,000 requests/second
  - 10,000 concurrent connections
  - 1-10 Gbps throughput

When You Hit Limits:
  - Add more worker_connections (up to system limits)
  - Optimize application (reduce request time)
  - Add caching layers
  - Implement CDN
  - Scale horizontally (multiple NGINX instances)
```

**Horizontal Scaling**:
```
Multi-NGINX Architecture:

DNS Round Robin:
  example.com → 203.0.113.1 (NGINX 1)
  example.com → 203.0.113.2 (NGINX 2)
  example.com → 203.0.113.3 (NGINX 3)

Or Hardware Load Balancer:
  [Load Balancer]
       ├─ NGINX 1
       ├─ NGINX 2
       └─ NGINX 3

Benefits:
  - Linear capacity scaling
  - Redundancy (failure of one doesn't affect others)
  - Geographic distribution
  - Rolling updates possible
```

### Final Recommendations

1. **Start Simple**: Begin with basic configuration, add complexity as needed
2. **Monitor Everything**: You can't optimize what you don't measure
3. **Test Before Deploying**: Always use `nginx -t` before reload
4. **Gradual Tuning**: Change one parameter at a time, measure impact
5. **Document Changes**: Comment configuration explaining "why"
6. **Regular Updates**: Keep NGINX updated for security and features
7. **Learn by Doing**: Experiment in safe environment
8. **Read Error Logs**: Most issues clearly logged
9. **Understand Basics First**: Master fundamentals before advanced features
10. **Plan for Growth**: Design configuration with scaling in mind

**NGINX is a powerful, flexible tool. Understanding its architecture and core concepts enables you to build high-performance, reliable web infrastructures that scale to meet your needs.**

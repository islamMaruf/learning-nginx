# Logging: Access Logs, Error Logs, and Monitoring

## 1. Concept Overview

### Why Logging Matters

**Logging** in NGINX captures detailed information about every request, error, and system event. Proper logging enables debugging, performance analysis, security monitoring, compliance, and operational insights.

**What Logs Tell You**:

```
Without Logs:
  - "Website is slow" → No data to investigate
  - "Someone hacked us" → No evidence
  - "Traffic dropped" → No visibility
  - "Errors happening" → No details
  - "Compliance audit" → No records

With Logs:
  - Performance issues: Identify slow endpoints
  - Security incidents: Track attack patterns
  - Traffic analysis: Understand user behavior
  - Error diagnosis: Pinpoint root causes
  - Compliance: Prove adherence to regulations
  - Capacity planning: Historical trends
```

### NGINX Log Types

```
1. Access Logs:
   - Every HTTP request
   - Client IP, request method, URI
   - Response status, size
   - User agent, referrer
   - Response time

2. Error Logs:
   - Application errors
   - Configuration issues
   - Proxy failures
   - System problems
   - Debug information
```

---

## 2. Core Theory

### Access Log Format

**Default Combined Format**:

```nginx
log_format combined '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';
```

**Example Log Entry**:

```
192.168.1.100 - john [27/Dec/2024:14:30:45 +0000] "GET /api/users HTTP/1.1" 200 1234 "https://example.com/" "Mozilla/5.0..."

Breaking it down:
  192.168.1.100:         Client IP address ($remote_addr)
  -:                     Identity (usually -)
  john:                  Authenticated user ($remote_user)
  [27/Dec/2024:14:30:45 +0000]: Timestamp ($time_local)
  "GET /api/users HTTP/1.1": Request line ($request)
  200:                   Status code ($status)
  1234:                  Response size in bytes ($body_bytes_sent)
  "https://example.com/": Referrer ($http_referer)
  "Mozilla/5.0...":      User agent ($http_user_agent)
```

### Available Log Variables

**Common Variables**:

```
Connection:
  $remote_addr        Client IP address
  $remote_port        Client port
  $remote_user        Authenticated username
  $connection         Connection serial number
  $connection_requests Number of requests on connection

Request:
  $request            Full request line
  $request_method     GET, POST, PUT, DELETE, etc.
  $request_uri        Full URI with arguments
  $uri                URI without arguments
  $args               Query string arguments
  $scheme             http or https
  $host               Hostname from request
  $server_name        Virtual host name

Response:
  $status             HTTP response status code
  $body_bytes_sent    Response body size
  $bytes_sent         Total bytes sent (headers + body)
  $request_length     Request length (headers + body)
  $request_time       Request processing time (seconds)
  $upstream_response_time Backend response time

Headers:
  $http_user_agent    User-Agent header
  $http_referer       Referer header
  $http_cookie        Cookie header
  $http_x_forwarded_for X-Forwarded-For header
  $http_<name>        Any request header (lowercase, - to _)

Upstream:
  $upstream_addr      Backend server address
  $upstream_status    Backend response status
  $upstream_response_time Backend processing time
  $upstream_cache_status Cache status (HIT, MISS, BYPASS)

Time:
  $time_local         Local time
  $time_iso8601       ISO 8601 format
  $msec               Current time in milliseconds
```

### Custom Log Formats

**JSON Format for Analysis**:

```nginx
log_format json escape=json '{'
    '"time":"$time_iso8601",'
    '"remote_addr":"$remote_addr",'
    '"request_method":"$request_method",'
    '"request_uri":"$request_uri",'
    '"status":$status,'
    '"body_bytes_sent":$body_bytes_sent,'
    '"request_time":$request_time,'
    '"upstream_response_time":"$upstream_response_time",'
    '"http_referer":"$http_referer",'
    '"http_user_agent":"$http_user_agent"'
'}';
```

**Performance Monitoring Format**:

```nginx
log_format performance '$remote_addr - $remote_user [$time_local] '
                       '"$request" $status $body_bytes_sent '
                       'rt=$request_time urt=$upstream_response_time '
                       'cs=$upstream_cache_status';
```

### Error Log Levels

**Log Levels** (most to least verbose):

```
debug:    Detailed debugging information
          Every internal operation
          File I/O, memory allocation
          Not for production (huge logs)

info:     Informational messages
          Normal operations
          Configuration reloads

notice:   Normal but significant events
          Worker process started
          Configuration changes

warn:     Warning messages
          Non-critical issues
          Deprecated usage

error:    Error messages
          Request failures
          Connection issues
          Most important for operations

crit:     Critical conditions
          System functionality impaired

alert:    Action must be taken immediately
          Severe system issues

emerg:    System is unusable
          Complete failure
```

**Configuration**:

```nginx
error_log /var/log/nginx/error.log warn;

# Logs warn, error, crit, alert, emerg
# Does NOT log debug, info, notice
```

---

## 3. Practical Examples

### Example 1: Comprehensive Access Logging

**Detailed Request Tracking**:

```nginx
http {
    log_format detailed '$remote_addr - $remote_user [$time_local] '
                        '"$request" $status $body_bytes_sent '
                        '"$http_referer" "$http_user_agent" '
                        'rt=$request_time urt=$upstream_response_time '
                        'uct="$upstream_connect_time" '
                        'uht="$upstream_header_time" '
                        'cs=$upstream_cache_status';
    
    access_log /var/log/nginx/access.log detailed;
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend;
    }
}
```

**Log Entry Example**:

```
192.168.1.100 - - [27/Dec/2024:14:30:45 +0000] "GET /api/users HTTP/1.1" 200 5432 "-" "curl/7.68.0" rt=0.245 urt=0.240 uct="0.001" uht="0.235" cs=MISS

Analysis:
  Total time: 0.245s
  Backend time: 0.240s
  Connect time: 0.001s (fast connection)
  Header time: 0.235s (slow backend processing)
  Cache: MISS (request went to backend)
  
  Insight: Backend processing slow, consider caching
```

### Example 2: JSON Logging for Elasticsearch

**Structured Logging**:

```nginx
http {
    log_format json_analytics escape=json '{'
        '"timestamp":"$time_iso8601",'
        '"client":{'
            '"ip":"$remote_addr",'
            '"port":$remote_port,'
            '"user":"$remote_user"'
        '},'
        '"request":{'
            '"method":"$request_method",'
            '"uri":"$request_uri",'
            '"protocol":"$server_protocol",'
            '"host":"$host"'
        '},'
        '"response":{'
            '"status":$status,'
            '"bytes":$body_bytes_sent,'
            '"time":$request_time'
        '},'
        '"upstream":{'
            '"addr":"$upstream_addr",'
            '"status":"$upstream_status",'
            '"response_time":"$upstream_response_time",'
            '"cache_status":"$upstream_cache_status"'
        '},'
        '"user_agent":"$http_user_agent",'
        '"referer":"$http_referer"'
    '}';
    
    access_log /var/log/nginx/access.json json_analytics;
}
```

**Log Entry**:

```json
{
  "timestamp": "2024-12-27T14:30:45+00:00",
  "client": {
    "ip": "192.168.1.100",
    "port": 54321,
    "user": "-"
  },
  "request": {
    "method": "GET",
    "uri": "/api/users?page=1",
    "protocol": "HTTP/1.1",
    "host": "api.example.com"
  },
  "response": {
    "status": 200,
    "bytes": 5432,
    "time": 0.245
  },
  "upstream": {
    "addr": "10.0.1.5:8080",
    "status": "200",
    "response_time": "0.240",
    "cache_status": "MISS"
  },
  "user_agent": "Mozilla/5.0...",
  "referer": "https://example.com/dashboard"
}
```

**Benefits**:

```
Structured JSON:
  ✓ Easy parsing
  ✓ Elasticsearch/Kibana integration
  ✓ Complex queries
  ✓ Aggregations
  ✓ Visualization

Example Elasticsearch queries:
  - Average response time per endpoint
  - Top 10 slowest requests
  - Error rate over time
  - Traffic by country
  - Most active users
```

### Example 3: Conditional Logging

**Skip Logging for Static Assets**:

```nginx
http {
    # Map to determine if request should be logged
    map $request_uri $loggable {
        default 1;
        ~*\.(jpg|jpeg|png|gif|ico|css|js)$ 0;
        /health 0;
        /metrics 0;
    }
    
    access_log /var/log/nginx/access.log combined if=$loggable;
}

server {
    location / {
        proxy_pass http://backend;
    }
    
    location /images/ {
        root /var/www;
        access_log off;  # Don't log at all
    }
}
```

**Benefits**:

```
Reduced Log Volume:
  Without filtering: 10,000 req/s = 10,000 log entries/s
  With filtering: 2,000 dynamic req/s = 2,000 log entries/s
  
  Savings:
    - 80% less disk I/O
    - 80% less storage
    - Faster log analysis
    - Focus on important requests
```

### Example 4: Per-Location Logging

**Different Logs for Different Sections**:

```nginx
http {
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent';
    
    log_format api '$remote_addr [$time_local] "$request" '
                   '$status $body_bytes_sent rt=$request_time '
                   'api_key=$http_x_api_key';
}

server {
    # Default log
    access_log /var/log/nginx/access.log main;
    
    # Website logs
    location / {
        access_log /var/log/nginx/website.log main;
        proxy_pass http://web_backend;
    }
    
    # API logs (separate file)
    location /api/ {
        access_log /var/log/nginx/api.log api;
        proxy_pass http://api_backend;
    }
    
    # Admin logs (separate + main)
    location /admin/ {
        access_log /var/log/nginx/admin.log main;
        access_log /var/log/nginx/access.log main;  # Also log to main
        proxy_pass http://admin_backend;
    }
}
```

**Organization Benefits**:

```
Separate Log Files:
  /var/log/nginx/website.log: Public website traffic
  /var/log/nginx/api.log: API usage patterns
  /var/log/nginx/admin.log: Administrative actions
  
Advantages:
  ✓ Easier analysis (focused scope)
  ✓ Different retention policies
  ✓ Separate monitoring/alerting
  ✓ Security isolation
  ✓ Compliance requirements
```

### Example 5: Error Logging with Context

**Detailed Error Tracking**:

```nginx
http {
    # Main error log
    error_log /var/log/nginx/error.log warn;
}

server {
    server_name example.com;
    
    # Server-specific error log
    error_log /var/log/nginx/example.com-error.log notice;
    
    location / {
        proxy_pass http://backend;
        
        # Enable debug logging for this location
        error_log /var/log/nginx/debug.log debug;
    }
}
```

**Error Log Examples**:

```
2024/12/27 14:30:45 [error] 12345#0: *67890 connect() failed (111: Connection refused) while connecting to upstream, client: 192.168.1.100, server: example.com, request: "GET /api/users HTTP/1.1", upstream: "http://10.0.1.5:8080/api/users", host: "api.example.com"

Breaking it down:
  2024/12/27 14:30:45: Timestamp
  [error]: Log level
  12345#0: Worker process PID
  *67890: Connection number
  connect() failed (111: Connection refused): Error message
  while connecting to upstream: Context
  client: 192.168.1.100: Client IP
  server: example.com: Virtual host
  request: "GET /api/users HTTP/1.1": Request
  upstream: "http://10.0.1.5:8080/api/users": Backend
  host: "api.example.com": Host header
```

### Example 6: Real-Time Log Analysis

**Monitoring Script**:

```bash
#!/bin/bash
# Monitor NGINX logs in real-time

# Count requests per second
tail -f /var/log/nginx/access.log | \
    awk '{print $4}' | \
    uniq -c

# Monitor error rates
tail -f /var/log/nginx/access.log | \
    awk '{print $9}' | \
    grep -E '^(4|5)' | \
    uniq -c

# Track slow requests (>1 second)
tail -f /var/log/nginx/access.log | \
    awk '$NF > 1.0 {print $0}'

# Top IPs by request count
tail -n 10000 /var/log/nginx/access.log | \
    awk '{print $1}' | \
    sort | \
    uniq -c | \
    sort -rn | \
    head -10
```

---

## 4. Trade-offs & Pitfalls

### Log Volume vs Performance

**Impact of Logging**:

```
High-Traffic Scenario: 10,000 req/s

Full Logging:
  Log entry size: ~500 bytes
  Log volume: 10,000 × 500 = 5 MB/s
  Daily: 5 MB/s × 86,400 s = 432 GB/day
  
  Disk I/O impact:
    - Constant writes
    - Potential bottleneck
    - SSD wear
    - Storage costs

Selective Logging (80% filtered):
  Log volume: 2,000 × 500 = 1 MB/s
  Daily: 86 GB/day
  
  Savings:
    - 80% less disk I/O
    - 80% less storage
    - Better performance
    - Lower costs
```

**Mitigation Strategies**:

```
1. Buffer Logs:
   access_log /var/log/nginx/access.log combined buffer=32k;
   
   Batches writes: Less frequent I/O
   Trade-off: Potential log loss on crash

2. Log to Separate Disk:
   access_log /logs/nginx/access.log;  # Different mount
   
   Isolates I/O: Main disk not affected
   Trade-off: Additional hardware cost

3. Log to Syslog:
   access_log syslog:server=logserver:514 combined;
   
   Offloads I/O: Network instead of disk
   Trade-off: Network dependency

4. Sample Logs:
   map $request_id $log_sample {
       ~^.{1}0$ 1;  # 10% sampling
       default 0;
   }
   access_log /var/log/nginx/access.log combined if=$log_sample;
   
   Reduces volume: 90% fewer logs
   Trade-off: Incomplete picture
```

### Log Rotation Challenges

**Without Proper Rotation**:

```
Problem:
  Day 1: access.log = 1 GB
  Day 2: access.log = 5 GB
  Day 30: access.log = 150 GB
  
  Issues:
    - Disk full
    - Slow analysis
    - NGINX may stop logging
    - System instability
```

**Logrotate Configuration**:

```bash
# /etc/logrotate.d/nginx

/var/log/nginx/*.log {
    daily                  # Rotate daily
    missingok             # Don't error if log missing
    rotate 14             # Keep 14 days
    compress              # Gzip old logs
    delaycompress         # Don't compress most recent
    notifempty            # Don't rotate if empty
    create 0640 nginx adm # Create new log with permissions
    sharedscripts         # Run postrotate once
    postrotate
        # Reopen log files
        if [ -f /var/run/nginx.pid ]; then
            kill -USR1 `cat /var/run/nginx.pid`
        fi
    endscript
}
```

**Rotation Process**:

```
Before Rotation:
  access.log         (current, 1 GB)
  access.log.1.gz    (yesterday, compressed)
  access.log.2.gz    (2 days ago)
  ...

Rotation Steps:
  1. Rename: access.log → access.log.1
  2. Compress: access.log.1 → access.log.1.gz
  3. Create: New empty access.log
  4. Signal NGINX: kill -USR1 (reopen logs)
  5. Delete: access.log.14.gz (oldest)

After Rotation:
  access.log         (new, 0 bytes)
  access.log.1       (today, 1 GB, not compressed yet)
  access.log.2.gz    (yesterday)
  ...
  access.log.14.gz   (13 days ago)
```

---

## 5. Mental Models

### The Black Box Flight Recorder Analogy

**Logging = Aircraft Data Recorder**

```
Aircraft Operation (Web Server):
  Every flight: Recorded continuously
  All instruments: Altitude, speed, heading
  All communications: Radio, commands
  All events: Normal and abnormal

Flight Recorder (NGINX Logs):
  Access logs: Flight path (every request)
  Error logs: Warnings and emergencies
  
Normal Flight (Successful Requests):
  Pilot: "Cruising at 35,000 feet"
  Recorder: Time, altitude, speed, position
  
  NGINX: "GET /api/users 200 OK"
  Log: Timestamp, IP, status, response time

Emergency (Errors):
  Pilot: "Engine failure!"
  Recorder: All sensor data, alarms
  
  NGINX: "502 Bad Gateway"
  Error log: Connection refused, upstream details

Post-Incident Investigation:
  Crash investigators: Review flight recorder
  Identify: What went wrong, when, why
  
  DevOps: Review NGINX logs
  Identify: Error patterns, performance issues

Different Detail Levels:
  Quick-Look Display: Key metrics only
  Full Recorder: Every sensor, every millisecond
  
  NGINX access log: Basic request info
  NGINX error log debug: Every internal operation

Retention:
  Flight recorder: Overwrites old data
  Keep: Last 25 hours
  
  NGINX logs: Rotate daily
  Keep: Last 14 days (configurable)
```

### The Hospital Medical Records Analogy

**Logging = Patient Chart**

```
Patient Visit (HTTP Request):
  Check-in: Client connects
  Vital signs: Request headers
  Treatment: Backend processing
  Outcome: Response status
  Discharge: Connection closed

Medical Chart (Access Log):
  Patient ID: Client IP
  Timestamp: Visit time
  Chief complaint: Request URI
  Vital signs: Headers, user agent
  Procedure: Request method
  Outcome: Status code (200 = healthy, 500 = critical)
  Duration: Response time

Emergency Department (Error Log):
  Only serious cases: Errors, not normal requests
  Detailed notes: Stack traces, context
  Severity levels: Stable, critical, code blue
  
  NGINX: warn, error, crit levels
  
Critical Events (error level):
  "Patient coding!" → Immediate attention
  "Backend server down!" → Immediate action

Regular Checkup (access log):
  "Patient healthy" → Note and continue
  "Request successful" → Log and serve next

Retention Policies:
  Medical: Keep 7 years (legal requirement)
  NGINX: Keep 14 days (configurable)
  
  Both: Balance storage vs compliance

Privacy:
  Medical: HIPAA compliance
  NGINX: Sanitize PII, encrypt sensitive logs
```

---

## 6. Key Takeaways

### Essential Logging Configuration

```nginx
http {
    # Access log format
    log_format main '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time urt=$upstream_response_time';
    
    # Main access log
    access_log /var/log/nginx/access.log main buffer=32k;
    
    # Error log
    error_log /var/log/nginx/error.log warn;
}

server {
    # Server-specific logs
    access_log /var/log/nginx/example.com.log main;
    error_log /var/log/nginx/example.com-error.log;
    
    location /static/ {
        # Disable logging for static files
        access_log off;
    }
}
```

### Log Format Best Practices

```
Include These Variables:
  ✓ $remote_addr (client IP)
  ✓ $time_local (timestamp)
  ✓ $request (full request line)
  ✓ $status (response status)
  ✓ $body_bytes_sent (response size)
  ✓ $request_time (total time)
  ✓ $upstream_response_time (backend time)
  ✓ $upstream_cache_status (cache hit/miss)
  ✓ $http_user_agent (client type)

Optional Variables:
  - $http_x_forwarded_for (real IP behind proxy)
  - $upstream_addr (which backend served request)
  - $request_length (request size)
  - $ssl_protocol (TLS version)
```

### Error Log Levels Guide

```
Production: error or warn
  Only actual problems
  Manageable log volume
  Actionable information

Staging: notice
  More context
  Configuration changes
  Performance insights

Development: info or debug
  Detailed operations
  Troubleshooting
  Learning/understanding

Debug level: Temporary only
  Massive log volume
  Performance impact
  Use for specific issues only
```

### Performance Optimization

```
☑ Use buffer for access logs (buffer=32k)
☑ Disable logging for static assets
☑ Use conditional logging ($loggable)
☑ Log to separate disk/partition
☑ Use syslog for centralized logging
☑ Compress rotated logs
☑ Set appropriate retention (14-30 days)
☑ Monitor disk usage
☑ Index logs for fast searching
☑ Use log aggregation tools
```

### Monitoring Checklist

```
☑ Track error rate (4xx/5xx responses)
☑ Monitor average response time
☑ Alert on slow requests (>1s)
☑ Track cache hit rate
☑ Monitor upstream failures
☑ Watch for unusual traffic patterns
☑ Alert on disk space (logs partition)
☑ Monitor log rotation success
☑ Track authentication failures
☑ Watch for attack patterns
☑ Set up log aggregation (ELK, Splunk)
☑ Create dashboards (Grafana, Kibana)
```

### Log Analysis Commands

```bash
# Top 10 IPs by request count
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

# Requests per status code
awk '{print $9}' access.log | sort | uniq -c

# Average response time
awk '{sum+=$NF; count++} END {print sum/count}' access.log

# Slow requests (>1s)
awk '$NF > 1.0' access.log

# Most requested URLs
awk '{print $7}' access.log | sort | uniq -c | sort -rn | head -10

# Requests per hour
awk '{print $4}' access.log | cut -d: -f2 | sort | uniq -c

# Error rate
awk '$9 >= 400' access.log | wc -l

# Top user agents
awk -F'"' '{print $6}' access.log | sort | uniq -c | sort -rn | head -10
```

**Proper logging enables debugging, performance optimization, security monitoring, and compliance. Configure appropriate log formats, implement rotation, and use log analysis tools to gain operational insights and maintain system health.**

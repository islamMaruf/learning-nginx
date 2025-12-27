# Health Checks: Monitoring Backend Server Availability

## 1. Concept Overview

### What are Health Checks?

**Health checks** are automated mechanisms that continuously monitor backend server availability and responsiveness. NGINX uses health check results to route traffic only to healthy servers, ensuring high availability and preventing requests from being sent to failed or degraded backends.

**The Problem Without Health Checks**:

```
Scenario: Backend Server Crashes

Without Health Checks:
  T=0: Backend server 1 crashes
  T=1s: Request → NGINX → Backend 1 → Connection refused
  T=1s: Client sees 502 Bad Gateway
  T=2s: Request → NGINX → Backend 1 → Connection refused
  T=2s: Client sees 502 Bad Gateway
  ...continues...
  T=30s: After 30+ failures, NGINX marks Backend 1 as down
  
  Impact:
    - 30+ seconds of failed requests
    - Poor user experience
    - Customers lost
    - Manual intervention needed

With Health Checks:
  T=0: Backend server 1 crashes
  T=1s: Health check fails
  T=1s: NGINX marks Backend 1 as down immediately
  T=2s: All requests → Backend 2 (healthy)
  T=2s: Clients receive successful responses
  
  Impact:
    - ~1 second potential disruption
    - Service remains available
    - Automatic failover
    - No manual intervention
```

### Types of Health Checks

**1. Passive Health Checks (Open Source NGINX)**:

```
How It Works:
  - Monitor actual client requests
  - Track failures during normal traffic
  - Mark server unhealthy after N failures
  - No additional traffic generated

Behavior:
  Request 1 to Backend 1: Success
  Request 2 to Backend 1: Timeout (failure 1)
  Request 3 to Backend 1: Connection refused (failure 2)
  Request 4 to Backend 1: Timeout (failure 3)
  → Mark Backend 1 as down (after 3 failures)
  
  Future requests: Route to other backends
  
  After fail_timeout period:
    - Try Backend 1 again
    - If succeeds: Mark as up
    - If fails: Mark as down again

Advantages:
  ✓ No extra traffic
  ✓ Works with real traffic patterns
  ✓ Available in open source
  
Disadvantages:
  ✗ Requires failed requests to detect
  ✗ Delayed detection (waits for failures)
  ✗ Clients experience some failures
```

**2. Active Health Checks (NGINX Plus)**:

```
How It Works:
  - NGINX sends dedicated health check requests
  - Separate from client traffic
  - Proactive failure detection
  - Configurable interval and criteria

Behavior:
  T=0: Send health check to Backend 1 → Success
  T=5s: Send health check to Backend 1 → Success
  T=10s: Send health check to Backend 1 → Failure
  T=10s: Immediate marking as down (no client impact)
  T=10s: All client requests → Other backends
  
  T=15s: Send health check to Backend 1 → Still failing
  T=20s: Send health check to Backend 1 → Success!
  T=20s: Mark Backend 1 as up
  T=20s: Resume sending client traffic

Advantages:
  ✓ Proactive detection
  ✓ No client impact
  ✓ Immediate failover
  ✓ Customizable checks
  
Disadvantages:
  ✗ Requires NGINX Plus (commercial)
  ✗ Generates additional traffic
  ✗ More complex configuration
```

### Health Check Criteria

**Connection-Based**:
```
Check: Can connection be established?

Success: TCP handshake completes
Failure: Connection refused, timeout

Use Case:
  - Basic availability
  - Service running check
  - Port reachability
```

**HTTP Status-Based**:
```
Check: Does backend return successful HTTP status?

Success: 200, 201, 204 (configurable)
Failure: 500, 502, 503, 504, or no response

Use Case:
  - Web applications
  - API endpoints
  - Application-level health
```

**Response Content-Based** (NGINX Plus):
```
Check: Does response contain expected content?

Example:
  Send: GET /health
  Expect: "status": "healthy"
  Success: Response contains expected string
  Failure: Response doesn't match

Use Case:
  - Detailed health validation
  - Database connectivity checks
  - Dependency verification
```

---

## 2. Core Theory

### Passive Health Check Mechanics

**Configuration Parameters**:

```nginx
upstream backend {
    server backend1.example.com:8080 max_fails=3 fail_timeout=30s;
    server backend2.example.com:8080 max_fails=3 fail_timeout=30s;
}
```

**Parameter Meanings**:

**max_fails**:
```
Definition: Number of failed attempts before marking server unhealthy

Behavior:
  max_fails=3:
    - Failure 1: Count 1, server still healthy
    - Failure 2: Count 2, server still healthy
    - Failure 3: Count 3, server marked UNHEALTHY
    
  What counts as failure?
    - Connection refused
    - Connection timeout
    - HTTP 500, 502, 503, 504 (configurable)
    - No response

Default: max_fails=1
```

**fail_timeout**:
```
Definition: Time window for counting failures AND cooldown period

Two Purposes:

1. Time Window:
   How long to count failures before marking unhealthy
   
   Example (max_fails=3, fail_timeout=30s):
     T=0s: Failure 1
     T=5s: Failure 2
     T=10s: Failure 3
     → Mark unhealthy (3 failures in 30s window)

2. Cooldown Period:
   How long server stays marked unhealthy
   
   Example:
     T=10s: Marked unhealthy
     T=40s: Try server again (after 30s cooldown)
     If success: Mark healthy
     If failure: Another 30s cooldown

Default: fail_timeout=10s
```

**State Machine**:

```
[Healthy]
    ↓ (failure count reaches max_fails)
[Unhealthy]
    ↓ (wait fail_timeout)
[Checking]
    ↓ (send one probe request)
    ├→ Success → [Healthy]
    └→ Failure → [Unhealthy] (another fail_timeout wait)
```

### What Constitutes a Failure

**Default Failures**:
```
NGINX considers these errors as failures by default:
  - Connection error (refused, network unreachable)
  - Connection timeout
  - No response received

Does NOT include by default:
  - HTTP 4xx errors (400, 404, etc.)
  - HTTP 5xx errors
```

**Configuring Failure Conditions**:

```nginx
location / {
    proxy_pass http://backend;
    
    # What errors trigger trying next server
    proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
    
    # Also count these as health check failures
    proxy_next_upstream_tries 2;
    proxy_next_upstream_timeout 10s;
}
```

**proxy_next_upstream Values**:
```
error:      Connection error
timeout:    Connection or response timeout
invalid_header: Invalid response header
http_500:   Internal Server Error
http_502:   Bad Gateway
http_503:   Service Unavailable
http_504:   Gateway Timeout
http_403:   Forbidden
http_404:   Not Found
http_429:   Too Many Requests
off:        Disable failover
```

### Health Check Timing

**Detection Delay (Passive)**:

```
Configuration:
  max_fails=3
  fail_timeout=30s
  proxy_connect_timeout=5s

Worst Case Scenario (Server Crash):
  T=0: Server crashes
  T=0: Request 1 arrives
       → Try connect: 5s timeout
       → Failure 1 (count: 1/3)
  T=5: Request 2 arrives
       → Try connect: 5s timeout
       → Failure 2 (count: 2/3)
  T=10: Request 3 arrives
        → Try connect: 5s timeout
        → Failure 3 (count: 3/3)
  T=15: Server marked UNHEALTHY
  
  Detection Time: 15 seconds
  Failed Requests: 3
  Affected Clients: 3

Optimized Configuration:
  max_fails=2 (fewer attempts)
  proxy_connect_timeout=2s (faster timeout)
  
  Detection Time: 4 seconds
  Failed Requests: 2
  Better user experience
```

**Recovery Time**:

```
Configuration:
  fail_timeout=30s

Timeline:
  T=0: Server marked unhealthy
  T=0-30s: No traffic sent to server
  T=30s: Send one probe request
    If success: Immediately mark healthy, resume traffic
    If failure: Wait another 30s
  
Recovery Delay: 30 seconds minimum

Trade-off:
  Shorter fail_timeout (10s):
    ✓ Faster recovery
    ✗ More probes to failing server
    
  Longer fail_timeout (60s):
    ✗ Slower recovery
    ✓ Less traffic to failing server
```

### Load Distribution During Failure

**Automatic Rebalancing**:

```
Initial State (3 healthy servers):
  Server A: 33% traffic
  Server B: 33% traffic
  Server C: 33% traffic

Server B Fails:
  Server A: 50% traffic (33% → 50%)
  Server B: 0% traffic (unhealthy)
  Server C: 50% traffic (33% → 50%)

Server B Recovers:
  Server A: 33% traffic (50% → 33%)
  Server B: 33% traffic (0% → 33%)
  Server C: 33% traffic (50% → 33%)

Automatic load redistribution
No manual intervention required
```

**Degraded Performance During Failure**:

```
Scenario: 3 Servers, Each Handles 1000 req/s

Normal Operation:
  Total capacity: 3000 req/s
  Each server: 1000 req/s (at capacity)

One Server Fails:
  Available capacity: 2000 req/s
  If traffic is 3000 req/s:
    Each healthy server: 1500 req/s
    Result: Overload (50% over capacity)
    
  Symptoms:
    - Increased latency
    - Possible cascading failures
    - Queue buildup

Mitigation:
  - Overprovision capacity (4 servers for 3000 req/s)
  - Auto-scaling
  - Rate limiting
  - Circuit breakers
```

---

## 3. Practical Examples

### Example 1: Basic Passive Health Checks

**Simple Configuration**:

```nginx
upstream api_backend {
    # Basic health check parameters
    server api1.example.com:8080 max_fails=3 fail_timeout=30s;
    server api2.example.com:8080 max_fails=3 fail_timeout=30s;
    server api3.example.com:8080 max_fails=3 fail_timeout=30s;
}

server {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://api_backend;
        
        # Connection timeouts (affect failure detection)
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 30s;
        
        # What errors trigger failover
        proxy_next_upstream error timeout http_500 http_502 http_503;
        proxy_next_upstream_tries 2;
        
        # Standard headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Behavior Testing**:

```bash
# Simulate server failure
# On api1.example.com:
sudo systemctl stop application

# Monitor NGINX error log
tail -f /var/log/nginx/error.log

# Send requests
for i in {1..10}; do
    curl http://api.example.com
    sleep 1
done

# Expected log output:
# [error] connect() failed (111: Connection refused) while connecting to upstream
# [error] connect() failed (111: Connection refused) while connecting to upstream
# [error] connect() failed (111: Connection refused) while connecting to upstream
# [warn] upstream server temporarily disabled while connecting to upstream

# After 3 failures, api1 marked unhealthy
# Subsequent requests go to api2 and api3

# Restart application
sudo systemctl start application

# Wait fail_timeout period (30s)
# NGINX tries api1 again
# If successful, api1 receives traffic again
```

### Example 2: Aggressive Health Checking

**Fast Failure Detection**:

```nginx
upstream fast_failover {
    # Aggressive failure detection
    server backend1.internal:8080 max_fails=2 fail_timeout=10s;
    server backend2.internal:8080 max_fails=2 fail_timeout=10s;
    server backend3.internal:8080 max_fails=2 fail_timeout=10s;
}

server {
    location / {
        proxy_pass http://fast_failover;
        
        # Short timeouts for fast detection
        proxy_connect_timeout 2s;
        proxy_send_timeout 5s;
        proxy_read_timeout 10s;
        
        # Aggressive failover
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_next_upstream_tries 3;
        proxy_next_upstream_timeout 5s;
        
        # Headers
        proxy_set_header Host $host;
    }
}
```

**Performance Characteristics**:

```
Failure Detection:
  2 failures × 2s timeout = 4s worst case
  Much faster than default (15s+)

Recovery Check:
  Every 10s (fail_timeout)
  Quick recovery when server returns

Trade-offs:
  Pros: Fast failover, minimal client impact
  Cons: More sensitive (may mark slow servers as down)
```

### Example 3: Conservative Health Checking

**Tolerant of Transient Issues**:

```nginx
upstream tolerant_backend {
    # Conservative health checks
    server backend1.internal:8080 max_fails=5 fail_timeout=60s;
    server backend2.internal:8080 max_fails=5 fail_timeout=60s;
}

server {
    location / {
        proxy_pass http://tolerant_backend;
        
        # Longer timeouts
        proxy_connect_timeout 10s;
        proxy_send_timeout 30s;
        proxy_read_timeout 60s;
        
        # Only failover on serious errors
        proxy_next_upstream error timeout http_502 http_504;
        proxy_next_upstream_tries 2;
        
        proxy_set_header Host $host;
    }
}
```

**Use Cases**:

```
When to Use Conservative:
  - Backends with occasional slow responses
  - Network with intermittent issues
  - Expensive backend operations (don't want false positives)
  - Small server pool (can't afford removing servers easily)

Characteristics:
  - Requires 5 failures before marking down
  - Longer cooldown (60s)
  - Tolerates transient issues
  - May send more failed requests to clients
```

### Example 4: Backup Server Configuration

**Primary + Backup Setup**:

```nginx
upstream primary_with_backup {
    # Primary servers
    server primary1.internal:8080 max_fails=3 fail_timeout=30s;
    server primary2.internal:8080 max_fails=3 fail_timeout=30s;
    
    # Backup server (only used if all primaries down)
    server backup.internal:8080 backup;
}

server {
    location / {
        proxy_pass http://primary_with_backup;
        proxy_set_header Host $host;
    }
}
```

**Behavior**:

```
Normal Operation:
  primary1: 50% traffic
  primary2: 50% traffic
  backup: 0% traffic (idle)

primary1 Fails:
  primary1: 0% (unhealthy)
  primary2: 100% traffic
  backup: 0% (primaries still available)

Both Primaries Fail:
  primary1: 0% (unhealthy)
  primary2: 0% (unhealthy)
  backup: 100% traffic (activated!)

Recovery (primary1 comes back):
  primary1: 50% traffic
  primary2: 0% (still unhealthy)
  backup: 0% (primary available)

Use Cases:
  - Disaster recovery
  - Reduced-capacity fallback
  - Different backend technology
  - Cost optimization (smaller backup server)
```

### Example 5: Health Check with Status Codes

**Selective Status Code Handling**:

```nginx
upstream selective_failover {
    server backend1.internal:8080 max_fails=3 fail_timeout=30s;
    server backend2.internal:8080 max_fails=3 fail_timeout=30s;
}

server {
    location / {
        proxy_pass http://selective_failover;
        
        # Failover triggers
        proxy_next_upstream error timeout http_502 http_503 http_504;
        
        # Do NOT failover on these
        # proxy_next_upstream http_500;  # Internal errors (may be request-specific)
        # proxy_next_upstream http_404;  # Not found (content issue, not server)
        
        proxy_next_upstream_tries 2;
        proxy_set_header Host $host;
    }
    
    location /api/ {
        proxy_pass http://selective_failover;
        
        # For API, even 500 should trigger failover
        proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
        proxy_next_upstream_tries 2;
        proxy_set_header Host $host;
    }
}
```

**Reasoning**:

```
HTTP 500 (Internal Server Error):
  Could be: Request-specific bug
  May not indicate server health
  Both servers might return same error
  Decision: Usually don't failover (unless API)

HTTP 502 (Bad Gateway):
  Means: NGINX can't communicate with backend
  Indicates: Server down or unreachable
  Decision: Always failover

HTTP 503 (Service Unavailable):
  Could be: Temporary overload, maintenance mode
  Indicates: Server can't handle requests
  Decision: Failover to spread load

HTTP 504 (Gateway Timeout):
  Means: Backend too slow
  Indicates: Performance issue
  Decision: Failover to faster server

HTTP 404 (Not Found):
  Means: Resource doesn't exist
  Not related to: Server health
  Decision: Never failover
```

### Example 6: Zone-Based Health Tracking

**Shared Memory for Health State**:

```nginx
upstream tracked_backend {
    zone backend_zone 64k;
    
    server backend1.internal:8080 max_fails=3 fail_timeout=30s;
    server backend2.internal:8080 max_fails=3 fail_timeout=30s;
    server backend3.internal:8080 max_fails=3 fail_timeout=30s;
}

server {
    location / {
        proxy_pass http://tracked_backend;
        proxy_set_header Host $host;
    }
    
    # Status endpoint (requires stub_status module)
    location /nginx_status {
        stub_status;
        allow 127.0.0.1;
        deny all;
    }
}
```

**Benefits of Zone**:

```
Without Zone:
  - Each worker process tracks health independently
  - Worker 1: Marks backend1 unhealthy
  - Worker 2: Still thinks backend1 healthy
  - Inconsistent behavior across workers

With Zone (shared memory):
  - Health state shared across all workers
  - Worker 1: Marks backend1 unhealthy
  - Worker 2: Immediately aware of unhealthy state
  - Consistent behavior
  
Memory Usage:
  64k supports ~512 servers
  Minimal overhead
  
Required For:
  - NGINX Plus features
  - API management
  - Dynamic upstream modification
```

---

## 4. Trade-offs & Pitfalls

### Aggressive vs Conservative Trade-offs

**Aggressive Configuration** (max_fails=2, fail_timeout=10s):

```
Pros:
  ✓ Fast failure detection (4-6 seconds)
  ✓ Minimal client impact
  ✓ Quick recovery (10 seconds)
  ✓ Better user experience

Cons:
  ✗ False positives (transient issues mark server down)
  ✗ May remove healthy but slow servers
  ✗ More probes to failing servers
  ✗ Sensitive to network blips

When to Use:
  - High availability requirement
  - Stable network
  - Fast backend responses expected
  - Large server pool (can afford removing servers)
```

**Conservative Configuration** (max_fails=5, fail_timeout=60s):

```
Pros:
  ✓ Tolerates transient issues
  ✓ Won't remove slow but functional servers
  ✓ Fewer false positives
  ✓ Less probe traffic

Cons:
  ✗ Slow failure detection (25-50 seconds)
  ✗ More failed requests reach clients
  ✗ Slow recovery (60 seconds)
  ✗ Poor user experience during failures

When to Use:
  - Unstable network
  - Occasional slow responses normal
  - Small server pool
  - Cost of false positive high
```

### Timeout Configuration Impact

**Short Timeouts**:

```
Configuration:
  proxy_connect_timeout 2s;
  proxy_read_timeout 10s;

Pros:
  ✓ Fast failure detection
  ✓ Don't wait long for dead servers
  ✓ Quick failover

Cons:
  ✗ May timeout legitimate slow requests
  ✗ High false positive rate
  ✗ Slow backends marked unhealthy unfairly

Example Problem:
  Backend generates report: 15 seconds
  Timeout: 10 seconds
  Result: Request times out, marked as failure
  But: Backend was healthy, just slow operation
  
  Consequence: Perfectly healthy server marked down
```

**Long Timeouts**:

```
Configuration:
  proxy_connect_timeout 10s;
  proxy_read_timeout 60s;

Pros:
  ✓ Accommodates slow operations
  ✓ Fewer false positives
  ✓ Won't mark healthy but slow servers as down

Cons:
  ✗ Slow failure detection
  ✗ Clients wait longer for dead servers
  ✗ Poor user experience during failures

Example Problem:
  Backend crashes immediately
  Timeout: 60 seconds
  Result: Client waits 60 seconds for error
  
  Consequence: Terrible user experience
```

**Balanced Approach**:

```
Per-Location Timeouts:

location /api/quick {
    proxy_connect_timeout 3s;
    proxy_read_timeout 10s;
    proxy_pass http://backend;
}

location /api/reports {
    proxy_connect_timeout 5s;
    proxy_read_timeout 120s;  # Reports take longer
    proxy_pass http://backend;
}

Match timeouts to expected operation time
Different endpoints = different timeouts
```

### Cascading Failures

**The Thundering Herd Problem**:

```
Scenario: 3 Servers, All at 80% Capacity

Normal Load: 2400 req/s
  Server 1: 800 req/s (80% of 1000 capacity)
  Server 2: 800 req/s (80%)
  Server 3: 800 req/s (80%)

Server 1 Fails:
  Remaining capacity: 2000 req/s
  Actual load: 2400 req/s
  
  Server 2: 1200 req/s (120% capacity - overloaded!)
  Server 3: 1200 req/s (120% capacity - overloaded!)
  
  Result:
    - Both servers now slow/unstable
    - May start timing out
    - Health checks may fail
    - Both marked unhealthy!
    
  Total Failure: All servers down
```

**Mitigation Strategies**:

```
1. Overprovision Capacity:
   Plan for N-1 or N-2 redundancy
   If need 3000 req/s: Deploy 5 servers (1000 req/s each)
   
   One fails: 4000 req/s available vs 3000 needed (OK)

2. Rate Limiting:
   Limit incoming traffic to sustainable level
   Prevents overload during degraded state

3. Auto-Scaling:
   Automatically add capacity when servers fail
   Cloud providers: Spin up new instances

4. Circuit Breakers:
   Stop trying failed servers completely
   Don't waste resources on dead servers

5. Graceful Degradation:
   Reduce feature set during high load
   Priority to core functionality
```

### False Positives

**Network Hiccups**:

```
Scenario:
  Network: Momentary 2-second outage
  max_fails=2
  fail_timeout=30s

Timeline:
  T=0: Network blip starts
  T=1: Request 1 fails (network down)
  T=2: Request 2 fails (network down)
  T=2: Backend marked unhealthy (2 failures)
  T=2: Network restored
  T=2-32: No traffic to perfectly healthy backend!
  T=32: Probe succeeds, backend restored

Problem:
  2-second network issue → 30-second outage for backend
  False positive: Backend was never unhealthy

Solution:
  Increase max_fails: max_fails=5
  Multiple chances: Less sensitive to blips
```

**Slow But Functional Backends**:

```
Scenario:
  Backend under high load: 5-second response time
  Normal: 100ms response time
  proxy_read_timeout 3s
  max_fails=3

Timeline:
  Request 1: 5s response → Timeout (failure 1)
  Request 2: 5s response → Timeout (failure 2)
  Request 3: 5s response → Timeout (failure 3)
  Backend: Marked unhealthy

Problem:
  Backend slow but functional
  Would eventually respond
  Marked down due to timeout

Solution:
  Increase proxy_read_timeout: 10s
  Or better: Investigate and fix backend performance
```

---

## 5. Mental Models

### The Emergency Room Triage Analogy

**Health Checks = Medical Triage**

```
Hospital Setup:
  ER Doctors (Backend Servers): Treat patients
  Triage Nurse (NGINX): Directs patients to doctors
  Clipboard (Health Check): Tracks doctor availability

Triage Process:

Normal Operation:
  Doctor 1: Available, treating patients
  Doctor 2: Available, treating patients
  Doctor 3: Available, treating patients
  
  New patient arrives:
    Triage: Check doctors, send to least busy

Doctor 1 Unavailable:
  Doctor 1: Called away (emergency surgery)
  
  Passive Detection:
    Patient sent to Doctor 1 → No response
    Try again → No response
    Try third time → No response
    After 3 attempts: Mark Doctor 1 unavailable
    
  Active Detection (NGINX Plus equivalent):
    Nurse checks Doctor 1 every 5 minutes
    Doctor not at station: Immediately mark unavailable
    No patients sent to unavailable doctor

Doctor Recovery:
  Doctor 1: Returns from surgery
  
  Passive:
    After 30 minutes: Try sending one patient
    If Doctor accepts: Mark available
    
  Active:
    Nurse notices Doctor returned
    Immediately mark available
    Resume sending patients

max_fails (Attempts Before Marking Unavailable):
  Low (2-3): Quick to mark unavailable
    Benefit: Patients don't wait at empty station
    Risk: Busy doctor might be marked unavailable
    
  High (5+): Slow to mark unavailable
    Benefit: Tolerate temporary busy
    Risk: More patients wait at unavailable doctor

fail_timeout (Check Interval):
  Short (10s): Check frequently
    Benefit: Quick recovery when doctor returns
    Risk: More checking overhead
    
  Long (60s): Check infrequently
    Benefit: Less overhead
    Risk: Delayed recovery
```

### The Restaurant Analogy

**Health Checks = Server Availability Tracking**

```
Restaurant Setup:
  Servers (Backend Servers): Take orders, serve food
  Host (NGINX): Seats customers, tracks server availability
  Server Status Board (Health State): Tracks who's working

Operations:

All Servers Working:
  Server A: Section 1 (Tables 1-10)
  Server B: Section 2 (Tables 11-20)
  Server C: Section 3 (Tables 21-30)
  
  New customer: Host assigns to server with fewest tables

Server B Goes on Break:
  Host notices: Server B not responding
  After customers complain 3 times: Mark Server B unavailable
  New customers: Only seated in Sections 1 and 3
  Server A and C: Now handling more tables each

Server B Returns:
  After break time (fail_timeout): Try Server B again
  Seat one test customer
  If successful: Resume normal seating pattern

Kitchen Health Check (HTTP Status):
  Not just "Is server present?"
  But: "Can server actually deliver food?"
  
  Server C present but kitchen backed up:
    Server takes order but can't deliver (503 Service Unavailable)
    After 3 failed deliveries: Don't seat in Section 3
    Even though Server C physically present

max_fails (Complaint Threshold):
  Low (2): Mark server unavailable after 2 complaints
    Fast response to problems
    But might remove server during temporary rush
    
  High (5): Require 5 complaints
    Tolerate busy periods
    But more customers get poor service before action

fail_timeout (Break Duration Before Retry):
  Short (10 min): Quick retry
  Long (60 min): Extended break before trying again
```

---

## 6. Key Takeaways

### Essential Concepts

1. **Health Check Purpose**
   - Detect failed backend servers automatically
   - Route traffic only to healthy servers
   - Minimize client impact from backend failures
   - Enable high availability architectures

2. **Passive vs Active**
   - Passive: Open source, uses real traffic, delayed detection
   - Active: NGINX Plus, dedicated probes, proactive detection
   - Choose based on requirements and budget

3. **Configuration Parameters**
   - max_fails: Failure threshold (lower = faster detection)
   - fail_timeout: Window and cooldown (affects detection and recovery speed)
   - Timeouts: Must match operation characteristics

4. **Failure Definition**
   - Connection errors always count
   - Configure HTTP status codes to count
   - Match failure definition to application needs

5. **Recovery Mechanism**
   - Automatic retry after fail_timeout
   - Single successful request restores health
   - Balance recovery speed with probe overhead

### Configuration Best Practices

```nginx
# Balanced Configuration for Most Use Cases

upstream balanced_backend {
    # Zone for shared health state (optional but recommended)
    zone backend_zone 64k;
    
    # Moderate health check sensitivity
    server backend1.internal:8080 max_fails=3 fail_timeout=30s;
    server backend2.internal:8080 max_fails=3 fail_timeout=30s;
    server backend3.internal:8080 max_fails=3 fail_timeout=30s;
    
    # Optional backup
    server backup.internal:8080 backup;
    
    # Connection pooling
    keepalive 32;
}

server {
    listen 80;
    server_name app.example.com;
    
    location / {
        proxy_pass http://balanced_backend;
        
        # Reasonable timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
        
        # Comprehensive failover conditions
        proxy_next_upstream error timeout http_502 http_503 http_504;
        proxy_next_upstream_tries 2;
        proxy_next_upstream_timeout 15s;
        
        # Standard headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### Common Mistakes

```
❌ Default max_fails=1 (too sensitive)
   ✓ Set max_fails=3 for balance

❌ Very long fail_timeout (120s+)
   ✓ Use 20-30s for faster recovery

❌ Not configuring proxy_next_upstream
   ✓ Define appropriate error conditions

❌ Same timeout for all endpoints
   ✓ Match timeouts to operation type

❌ No backup server for critical systems
   ✓ Configure backup for disaster recovery

❌ Timeouts too short for slow operations
   ✓ Allow adequate time for complex operations

❌ Not monitoring upstream health status
   ✓ Log and alert on backend failures

❌ No capacity planning for N-1 failures
   ✓ Overprovision for redundancy

❌ Ignoring false positive rate
   ✓ Tune based on actual failure patterns

❌ Not testing failover scenarios
   ✓ Regular failover drills
```

### Tuning Guidelines

```
High Availability (Fast Failover):
  max_fails=2
  fail_timeout=10s
  proxy_connect_timeout=2s
  proxy_read_timeout=10s

Stable Network (Balanced):
  max_fails=3
  fail_timeout=30s
  proxy_connect_timeout=5s
  proxy_read_timeout=30s

Unstable/Slow (Tolerant):
  max_fails=5
  fail_timeout=60s
  proxy_connect_timeout=10s
  proxy_read_timeout=60s

Per-Application Tuning:
  API calls: Short timeouts
  Reports: Long timeouts
  File uploads: Very long timeouts
  Configure per location block
```

### Monitoring Checklist

```
☑ Track backend health status changes
☑ Alert on server marked unhealthy
☑ Monitor failure rate per backend
☑ Track recovery time
☑ Log timeout occurrences
☑ Monitor false positive rate
☑ Track traffic distribution
☑ Alert on multiple simultaneous failures
☑ Monitor capacity headroom
☑ Regular failover testing
☑ Document expected behavior
☑ Review tuning periodically
```

### Troubleshooting Guide

```
Issue: Backends frequently marked unhealthy
  Causes:
    - Timeouts too aggressive
    - max_fails too low
    - Network instability
    - Backend genuinely slow
  
  Investigation:
    1. Check error logs for failure types
    2. Monitor backend response times
    3. Test network stability
    4. Review timeout configuration
  
  Solutions:
    - Increase timeouts
    - Increase max_fails
    - Investigate backend performance
    - Fix network issues

Issue: Slow failure detection
  Causes:
    - max_fails too high
    - fail_timeout too long
    - Timeouts too long
  
  Solutions:
    - Decrease max_fails (to 2-3)
    - Decrease fail_timeout (to 10-20s)
    - Decrease connection timeout

Issue: Servers not recovering
  Causes:
    - fail_timeout too long
    - Server genuinely failing health checks
    - Network blocking recovery probes
  
  Investigation:
    1. Wait full fail_timeout period
    2. Check backend logs for probe attempts
    3. Test backend directly
  
  Solutions:
    - Decrease fail_timeout
    - Fix backend issues
    - Verify network connectivity

Issue: Cascading failures
  Causes:
    - Insufficient capacity for N-1
    - No rate limiting
    - Resource exhaustion
  
  Solutions:
    - Add more capacity
    - Implement rate limiting
    - Configure auto-scaling
    - Graceful degradation
```

**Health checks are fundamental to high availability. Proper configuration ensures automatic failover, minimal client impact, and quick recovery from backend failures. Balance detection speed with tolerance for transient issues based on your specific requirements.**

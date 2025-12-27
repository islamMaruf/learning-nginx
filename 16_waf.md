# Web Application Firewall (WAF): ModSecurity & OWASP Rules

## 1. Concept Overview

### Why Web Application Firewalls Matter

A **Web Application Firewall (WAF)** sits between users and your application, inspecting HTTP traffic for malicious patterns and blocking attacks before they reach your application.

**The Attack Landscape**:

```
Common Web Attacks:

SQL Injection:
  URL: example.com/product?id=1' OR '1'='1
  Goal: Extract database contents
  Impact: Data breach, complete compromise

Cross-Site Scripting (XSS):
  Input: <script>alert(document.cookie)</script>
  Goal: Steal user sessions, inject malware
  Impact: User account takeover

Path Traversal:
  URL: example.com/download?file=../../../etc/passwd
  Goal: Access unauthorized files
  Impact: System file disclosure

Command Injection:
  Input: ; rm -rf /
  Goal: Execute arbitrary commands
  Impact: Server compromise

Without WAF:
  Attack → Application → Exploited
  
With WAF:
  Attack → WAF → Blocked
         → Application → Safe
```

**Defense Layers**:

```
Traditional Security (Not Enough):

Firewall:
  Blocks: Port-level attacks
  Misses: Application-level attacks
  Example: SQL injection on port 80 ✗

Application Code:
  Blocks: Known vulnerabilities (if patched)
  Misses: Zero-day exploits, logic flaws
  Problem: Developers miss edge cases

WAF (Additional Layer):
  Blocks: Application-level attacks
  Protects: Against known patterns
  Updates: New rules for new threats
  
Defense in Depth:
  Firewall (network) + WAF (app) + Secure code = Best protection
```

### ModSecurity Overview

**ModSecurity** is the most popular open-source WAF, integrating with NGINX to provide real-time attack detection and blocking.

```
Architecture:

HTTP Request
  ↓
NGINX receives request
  ↓
ModSecurity analyzes:
  - Request headers
  - Request body
  - File uploads
  - Response headers
  - Response body
  ↓
Check against rules:
  - SQL injection patterns
  - XSS patterns
  - Path traversal patterns
  - Protocol violations
  - Anomaly scoring
  ↓
Decision:
  ✓ Safe: Pass to application
  ✗ Malicious: Block (403/404)
  ? Suspicious: Log and allow/block
```

---

## 2. Core Theory

### OWASP Core Rule Set (CRS)

**What is OWASP CRS?**

```
OWASP CRS:
  - 300+ security rules
  - Updated regularly
  - Covers OWASP Top 10
  - Community-maintained
  - Production-ready

Coverage:
  1. SQL Injection
  2. Cross-Site Scripting (XSS)
  3. Local File Inclusion (LFI)
  4. Remote File Inclusion (RFI)
  5. Remote Code Execution (RCE)
  6. PHP Code Injection
  7. Session Fixation
  8. Scanner/Bot Detection
  9. Metadata/Error Leakages
  10. Protocol Violations
```

**Rule Structure**:

```nginx
# Example SQL Injection Rule
SecRule ARGS|ARGS_NAMES|REQUEST_COOKIES|REQUEST_COOKIES_NAMES|REQUEST_BODY|REQUEST_HEADERS|XML:/*|XML://@* \
    "@rx (?i:(?:\b(?:(?:s(?:elect\b(?:.{1,100}?\b(?:(?:length|count|top)\b.{1,100}?\bfrom|from\b.{1,100}?\bwhere)|.*?\b(?:d(?:ump\b.*\bfrom|ata_type)|(?:to_(?:numbe|cha)|inst)r))|p_(?:sqlexec|execute(?:sql)?|(?:prepar|execut)e(?:stmt)?|send(?:string)?|passw))|(?:exec(?:ute)?|set(?:property)?|create|insert|update|delete)\b)))" \
    "id:942100,\
    phase:2,\
    block,\
    capture,\
    log,\
    auditlog,\
    msg:'SQL Injection Attack Detected via libinjection',\
    logdata:'Matched Data: %{TX.0} found within %{MATCHED_VAR_NAME}: %{MATCHED_VAR}',\
    tag:'application-multi',\
    tag:'language-multi',\
    tag:'platform-multi',\
    tag:'attack-sqli',\
    tag:'paranoia-level/1',\
    tag:'OWASP_CRS',\
    tag:'capec/1000/152/248/66',\
    ctl:auditLogParts=+E,\
    ver:'OWASP_CRS/3.3.4',\
    severity:'CRITICAL'"
```

**Breaking Down the Rule**:

```
SecRule: Directive to create a rule

Targets (what to inspect):
  ARGS: URL parameters (?id=123)
  ARGS_NAMES: Parameter names
  REQUEST_COOKIES: Cookies
  REQUEST_BODY: POST data
  REQUEST_HEADERS: HTTP headers
  XML: XML data

Operator (@rx): Regular expression match
  Pattern: Detects SQL keywords (SELECT, FROM, WHERE, etc.)
  
Actions:
  id:942100: Unique rule identifier
  phase:2: Request body phase
  block: Block the request
  log: Write to error log
  auditlog: Write detailed audit log
  msg: Log message
  severity:CRITICAL: Severity level
  tag: Categorization tags
```

### Anomaly Scoring Mode

**How Anomaly Scoring Works**:

```
Traditional Mode (Blocking):
  Rule matches → Immediate block
  Problem: False positives block legitimate users

Anomaly Scoring Mode:
  Rule matches → Add to score
  Score threshold → Block if exceeded
  Benefit: Reduces false positives

Scoring Example:

Request: POST /login username=admin' OR '1'='1
  
  Check 1: SQL injection pattern detected
    Rule: 942100
    Severity: CRITICAL
    Score: +5
    
  Check 2: Multiple SQL keywords
    Rule: 942150
    Severity: WARNING
    Score: +4
    
  Check 3: Unusual character sequence
    Rule: 942200
    Severity: NOTICE
    Score: +3
    
  Total Score: 12
  Threshold: 5 (configurable)
  Decision: 12 > 5 → Block (403 Forbidden)

Legitimate Request: POST /login username=admin

  Check 1: No SQL patterns
    Score: 0
  
  Check 2: No anomalies
    Score: 0
  
  Total Score: 0
  Threshold: 5
  Decision: 0 < 5 → Allow
```

**Score Thresholds**:

```
Paranoia Levels:

Level 1 (Recommended):
  Rules: ~200 rules
  False positives: Low
  Protection: Good
  Use: Production

Level 2:
  Rules: ~250 rules
  False positives: Moderate
  Protection: Better
  Use: High-security environments

Level 3:
  Rules: ~300 rules
  False positives: High
  Protection: Best
  Use: Detection mode, tuning required

Level 4 (Experimental):
  Rules: All rules
  False positives: Very high
  Protection: Maximum
  Use: Testing only

Anomaly Threshold:

Score 5 (Strict):
  Blocks: Most attacks
  False positives: Higher
  Use: After tuning

Score 10 (Moderate):
  Blocks: Clear attacks
  False positives: Lower
  Use: Default, production

Score 20 (Permissive):
  Blocks: Obvious attacks
  False positives: Minimal
  Use: Initial deployment
```

### Request Processing Phases

**ModSecurity Phases**:

```
Phase 1: Request Headers
  Time: After headers received, before body
  Inspects: Request line, headers
  Use: Block based on headers (User-Agent, etc.)
  
  Example: Block scanners
    SecRule REQUEST_HEADERS:User-Agent "@contains nikto" "id:1000,phase:1,deny"

Phase 2: Request Body
  Time: After full request received
  Inspects: POST data, file uploads
  Use: Main attack detection (SQL injection, XSS)
  
  Example: SQL injection in POST
    SecRule REQUEST_BODY "@rx select.*from" "id:1001,phase:2,deny"

Phase 3: Response Headers
  Time: After backend response, before body
  Inspects: Response status, headers
  Use: Prevent information disclosure
  
  Example: Block error messages
    SecRule RESPONSE_HEADERS:Content-Type "@contains text/html" "id:1002,phase:3,pass"

Phase 4: Response Body
  Time: After full response received
  Inspects: Response content
  Use: Data loss prevention, sensitive data masking
  
  Example: Mask credit cards
    SecRule RESPONSE_BODY "@rx \d{4}-\d{4}-\d{4}-\d{4}" "id:1003,phase:4,deny"

Phase 5: Logging
  Time: After response sent
  Inspects: All collected data
  Use: Post-processing, alerting
```

### Rule Exclusions & Tuning

**False Positive Handling**:

```
Scenario: Blog post contains SQL keywords

Request: POST /blog/new
Body: "In this tutorial, we'll learn SELECT statements..."

Problem:
  ModSecurity rule 942100: Detects "SELECT"
  Anomaly score: +5
  Result: Blocked (false positive)

Solution 1: Disable rule for specific location
  SecRuleRemoveById 942100

Solution 2: Disable rule for specific parameter
  SecRuleUpdateTargetById 942100 "!ARGS:blog_content"

Solution 3: Increase threshold for path
  SecAction "id:1000,phase:1,pass,nolog,\
    setvar:'tx.inbound_anomaly_score_threshold=15'"

Best Practice:
  ✓ Disable specific rule for specific parameter
  ✗ Disable entire rule globally (reduces security)
```

---

## 3. Practical Examples

### Example 1: Basic ModSecurity Installation

**Install ModSecurity**:

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install libmodsecurity3 libmodsecurity-dev

# Build NGINX with ModSecurity
git clone --depth 1 https://github.com/SpiderLabs/ModSecurity-nginx.git
cd ModSecurity-nginx

# Download NGINX source (match your version)
wget http://nginx.org/download/nginx-1.24.0.tar.gz
tar -xzvf nginx-1.24.0.tar.gz
cd nginx-1.24.0

# Configure with ModSecurity module
./configure --add-dynamic-module=../ModSecurity-nginx \
    --with-http_ssl_module \
    --with-http_v2_module

make
sudo make install

# Or use pre-built packages (if available)
sudo apt install nginx-module-modsecurity
```

**Download OWASP CRS**:

```bash
cd /etc/nginx
sudo git clone https://github.com/coreruleset/coreruleset.git modsecurity-crs
cd modsecurity-crs
sudo cp crs-setup.conf.example crs-setup.conf
```

**ModSecurity Configuration**:

```nginx
# /etc/nginx/modsec/main.conf
SecRuleEngine On
SecRequestBodyAccess On
SecResponseBodyAccess On
SecResponseBodyMimeType text/plain text/html text/xml
SecDataDir /var/cache/modsecurity
SecTmpDir /tmp
SecAuditEngine RelevantOnly
SecAuditLog /var/log/nginx/modsec_audit.log

# Load OWASP CRS
Include /etc/nginx/modsecurity-crs/crs-setup.conf
Include /etc/nginx/modsecurity-crs/rules/*.conf
```

**NGINX Configuration**:

```nginx
# Load ModSecurity module
load_module modules/ngx_http_modsecurity_module.so;

http {
    # Enable ModSecurity
    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/main.conf;
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend;
    }
}
```

### Example 2: Production Configuration

**Tuned Setup**:

```nginx
# /etc/nginx/modsec/main.conf

# Basic configuration
SecRuleEngine On
SecRequestBodyAccess On
SecRequestBodyLimit 13107200
SecRequestBodyNoFilesLimit 131072
SecResponseBodyAccess On
SecResponseBodyMimeType text/plain text/html text/xml application/json
SecDataDir /var/cache/modsecurity
SecTmpDir /tmp

# Audit logging
SecAuditEngine RelevantOnly
SecAuditLogRelevantStatus "^(?:5|4(?!04))"
SecAuditLogParts ABIJDEFHZ
SecAuditLogType Serial
SecAuditLog /var/log/nginx/modsec_audit.log

# Upload handling
SecUploadDir /tmp
SecUploadKeepFiles Off

# Debug logging (disable in production)
SecDebugLog /var/log/nginx/modsec_debug.log
SecDebugLogLevel 0

# OWASP CRS Configuration
Include /etc/nginx/modsecurity-crs/crs-setup.conf

# Paranoia Level (1 = production, 2 = strict)
SecAction "id:900000,phase:1,nolog,pass,t:none,\
  setvar:tx.paranoia_level=1"

# Anomaly Thresholds
SecAction "id:900110,phase:1,nolog,pass,t:none,\
  setvar:tx.inbound_anomaly_score_threshold=5,\
  setvar:tx.outbound_anomaly_score_threshold=4"

# Load OWASP CRS rules
Include /etc/nginx/modsecurity-crs/rules/*.conf

# Custom rules
Include /etc/nginx/modsec/custom-rules.conf
```

**Custom Rules**:

```nginx
# /etc/nginx/modsec/custom-rules.conf

# Block specific user agents (scanners)
SecRule REQUEST_HEADERS:User-Agent "@rx (nikto|sqlmap|nmap|masscan)" \
    "id:10001,phase:1,deny,status:403,\
    msg:'Scanner detected',log,auditlog"

# Rate limiting (prevent brute force)
SecAction "id:10002,phase:1,pass,initcol:ip=%{REMOTE_ADDR},\
    setvar:ip.requests=+1,expirevar:ip.requests=10"

SecRule IP:REQUESTS "@gt 100" \
    "id:10003,phase:1,deny,status:429,\
    msg:'Rate limit exceeded',log"

# Require specific header for API
SecRule REQUEST_URI "@beginsWith /api/" \
    "id:10004,phase:1,pass,chain"
SecRule &REQUEST_HEADERS:X-API-Key "@eq 0" \
    "deny,status:401,msg:'Missing API key'"
```

### Example 3: Geographic Blocking

**Block by Country**:

```nginx
# Install GeoIP2 module
sudo apt install libnginx-mod-http-geoip2

# NGINX configuration
http {
    geoip2 /usr/share/GeoIP/GeoLite2-Country.mmdb {
        auto_reload 5m;
        $geoip2_data_country_code country iso_code;
    }
    
    # Map to create block list
    map $geoip2_data_country_code $blocked_country {
        default 0;
        CN 1;  # China
        RU 1;  # Russia
        KP 1;  # North Korea
    }
}

server {
    listen 80;
    server_name example.com;
    
    # Block if from blocked country
    if ($blocked_country) {
        return 403;
    }
    
    location / {
        modsecurity on;
        modsecurity_rules_file /etc/nginx/modsec/main.conf;
        proxy_pass http://backend;
    }
}
```

### Example 4: Path-Specific Protection

**Different Rules for Different Paths**:

```nginx
server {
    listen 80;
    server_name example.com;
    
    # Public content (lenient)
    location /public/ {
        modsecurity on;
        modsecurity_rules '
            SecRuleEngine On
            SecAction "id:900110,phase:1,pass,\
                setvar:tx.inbound_anomaly_score_threshold=10"
            Include /etc/nginx/modsecurity-crs/crs-setup.conf
            Include /etc/nginx/modsecurity-crs/rules/*.conf
        ';
        root /var/www/html;
    }
    
    # Admin panel (strict)
    location /admin/ {
        modsecurity on;
        modsecurity_rules '
            SecRuleEngine On
            SecAction "id:900110,phase:1,pass,\
                setvar:tx.inbound_anomaly_score_threshold=5,\
                setvar:tx.paranoia_level=2"
            Include /etc/nginx/modsecurity-crs/crs-setup.conf
            Include /etc/nginx/modsecurity-crs/rules/*.conf
        ';
        
        # Additional IP restriction
        allow 192.168.1.0/24;
        deny all;
        
        proxy_pass http://backend;
    }
    
    # API (custom rules)
    location /api/ {
        modsecurity on;
        modsecurity_rules_file /etc/nginx/modsec/api-rules.conf;
        proxy_pass http://api_backend;
    }
}
```

### Example 5: False Positive Tuning

**Handling WordPress False Positives**:

```nginx
# /etc/nginx/modsec/wordpress-exclusions.conf

# Allow WordPress admin AJAX
SecRule REQUEST_URI "@beginsWith /wp-admin/admin-ajax.php" \
    "id:10100,phase:1,pass,nolog,ctl:ruleEngine=Off"

# Disable specific rules for post content
SecRule REQUEST_URI "@beginsWith /wp-admin/post.php" \
    "id:10101,phase:1,pass,nolog,\
    ctl:ruleRemoveById=942100,\
    ctl:ruleRemoveById=942200,\
    ctl:ruleRemoveById=942260,\
    ctl:ruleRemoveById=942300,\
    ctl:ruleRemoveById=942340"

# Allow HTML in comments (XSS rules might block)
SecRule REQUEST_URI "@beginsWith /wp-comments-post.php" \
    "id:10102,phase:1,pass,nolog,\
    ctl:ruleRemoveTargetById=941100;ARGS:comment"

# Disable rules for plugin updates
SecRule REQUEST_URI "@beginsWith /wp-admin/update.php" \
    "id:10103,phase:1,pass,nolog,\
    setvar:tx.inbound_anomaly_score_threshold=50"
```

**Application to NGINX**:

```nginx
server {
    listen 80;
    server_name wordpress.example.com;
    
    location / {
        modsecurity on;
        modsecurity_rules_file /etc/nginx/modsec/main.conf;
        modsecurity_rules_file /etc/nginx/modsec/wordpress-exclusions.conf;
        
        proxy_pass http://wordpress_backend;
    }
}
```

### Example 6: Detection Mode & Monitoring

**Start in Detection Mode**:

```nginx
# /etc/nginx/modsec/detection.conf

# Detection only (no blocking)
SecRuleEngine DetectionOnly

# Log everything
SecAuditEngine On
SecAuditLogType Serial
SecAuditLog /var/log/nginx/modsec_audit.log

# Standard configuration
SecRequestBodyAccess On
SecResponseBodyAccess On
Include /etc/nginx/modsecurity-crs/crs-setup.conf
Include /etc/nginx/modsecurity-crs/rules/*.conf
```

**Analyze Logs**:

```bash
# Count blocked requests by rule
grep -o 'id "[0-9]*"' /var/log/nginx/modsec_audit.log | sort | uniq -c | sort -rn

# Most triggered rules
awk '/\[id "/{print $0}' /var/log/nginx/modsec_audit.log | \
    grep -o 'id "[0-9]*"' | sort | uniq -c | sort -rn | head -10

# False positives (legitimate traffic blocked)
grep 'GET /admin/' /var/log/nginx/modsec_audit.log | grep blocked

# After analysis, switch to blocking mode
SecRuleEngine On
```

---

## 4. Trade-offs & Pitfalls

### Performance Impact

**ModSecurity Overhead**:

```
Baseline (No WAF):
  Requests/second: 10,000
  Latency: 50 ms
  CPU: 40%

With ModSecurity (OWASP CRS):
  Requests/second: 8,000 (20% reduction)
  Latency: 65 ms (+15 ms)
  CPU: 55% (+15%)

Impact Factors:
  - Request body inspection: High cost
  - Response body inspection: Very high cost
  - Number of rules: More rules = slower
  - Paranoia level: Higher = more rules = slower

Mitigation:
  ✓ Disable response body inspection if not needed
  ✓ Use paranoia level 1 in production
  ✓ Exclude static assets from inspection
  ✓ Use caching to reduce backend load
```

**Selective Inspection**:

```nginx
server {
    # Skip WAF for static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff2)$ {
        modsecurity off;
        root /var/www/html;
        expires 1y;
    }
    
    # Full WAF for dynamic content
    location / {
        modsecurity on;
        modsecurity_rules_file /etc/nginx/modsec/main.conf;
        proxy_pass http://backend;
    }
}
```

### False Positives

**The Tuning Challenge**:

```
Initial Deployment:
  Day 1: Deploy with paranoia level 2
  Result: 50% of legitimate traffic blocked
  
  User complaints: "Can't submit form"
  Admin action: Disable WAF entirely ✗
  
Better Approach:
  Week 1: Detection mode (no blocking)
    Collect logs
    Identify false positives
  
  Week 2: Tune rules
    Add exclusions for legitimate traffic
    Test with real users
  
  Week 3: Enable blocking (paranoia level 1)
    Monitor closely
    Adjust threshold if needed
  
  Week 4: Review and optimize
    Final tuning
    Document exclusions

Ongoing:
  - Monitor logs weekly
  - Adjust for new features
  - Update CRS regularly
```

### Bypass Techniques

**Attackers Adapt**:

```
WAF Evasion Techniques:

1. Encoding:
   Normal: ' OR 1=1--
   Encoded: %27%20OR%201%3D1--
   Double-encoded: %2527%2520OR...

2. Case Variation:
   Normal: SELECT * FROM users
   Mixed: sElEcT * FrOm users

3. Comment Injection:
   Normal: UNION SELECT
   Obfuscated: UN/**/ION SEL/**/ECT

4. Whitespace:
   Normal: SELECT FROM
   Tabs: SELECT    FROM
   Newlines: SELECT\nFROM

Defense:
  ✓ OWASP CRS handles most evasions
  ✓ Normalization rules
  ✓ Multiple detection patterns
  ✓ Keep rules updated
```

---

## 5. Mental Models

### The Security Guard Analogy

**WAF = Security Guard at Building Entrance**

```
Without Security Guard (No WAF):

Building Entrance:
  Anyone enters: No questions asked
  Thieves: Walk right in
  Weapons: Easily concealed
  Result: High crime rate
  
  Website equivalent:
    Any request: Processed
    SQL injection: Executed
    XSS attacks: Successful
    Result: Site compromised

With Security Guard (WAF):

Building Entrance:
  Security guard: Checks everyone
  
  Legitimate visitor:
    Shows ID: Valid
    Bag check: No weapons
    Guard: "Welcome, proceed"
  
  Suspicious person:
    No ID: Red flag
    Refuses bag check: Red flag
    Guard: "Access denied"
  
  Website equivalent:
    Normal request: Passes checks
    SQL injection: Pattern detected
    WAF: Blocks (403 Forbidden)
    Application: Never receives attack

Rule Updates = Training:
  New threats: Security briefings
  New tactics: Updated procedures
  Ongoing: Weekly training sessions
  
  WAF equivalent:
    New attacks: OWASP CRS updates
    New rules: Protect against exploits
    Ongoing: Regular updates
```

### The Airport Security Analogy

**ModSecurity Phases = Airport Security Checkpoints**

```
Phase 1 (Request Headers) = Check-in Counter:
  Check: Ticket, ID
  Questions: "Where are you going?"
  Fast: Surface-level verification
  Block: Obvious problems (no ticket)
  
  WAF equivalent:
    Check: User-Agent, headers
    Detect: Known scanner signatures
    Fast: Header-only inspection
    Block: Malicious bots

Phase 2 (Request Body) = Security Screening:
  Check: Bags, body scan
  Thorough: X-ray inspection
  Slow: Detailed examination
  Block: Weapons, prohibited items
  
  WAF equivalent:
    Check: POST data, file uploads
    Thorough: SQL injection, XSS detection
    Slow: Full body inspection
    Block: Attack payloads

Phase 3-4 (Response) = Exit Inspection:
  Check: Bags on way out
  Prevent: Theft of airport property
  Rare: Most security is entrance
  
  WAF equivalent:
    Check: Response content
    Prevent: Data leakage
    Optional: Often disabled for performance

Anomaly Scoring = Cumulative Suspicion:
  
  One item: Laptop (no problem)
  Two items: Laptop + large battery (flagged)
  Three items: Laptop + battery + wires (detained)
  
  Score accumulates: Multiple red flags = block
  
  WAF equivalent:
    One match: SQL keyword (minor)
    Two matches: SQL + special chars (moderate)
    Three matches: Multiple patterns (blocked)
```

---

## 6. Key Takeaways

### Essential ModSecurity Configuration

```nginx
# /etc/nginx/modsec/main.conf

# Core configuration
SecRuleEngine On
SecRequestBodyAccess On
SecRequestBodyLimit 13107200
SecResponseBodyAccess On
SecResponseBodyMimeType text/plain text/html application/json

# Audit logging
SecAuditEngine RelevantOnly
SecAuditLogRelevantStatus "^(?:5|4(?!04))"
SecAuditLog /var/log/nginx/modsec_audit.log

# OWASP CRS
Include /etc/nginx/modsecurity-crs/crs-setup.conf

# Paranoia Level 1 (production)
SecAction "id:900000,phase:1,pass,\
    setvar:tx.paranoia_level=1"

# Anomaly threshold
SecAction "id:900110,phase:1,pass,\
    setvar:tx.inbound_anomaly_score_threshold=5"

# Load rules
Include /etc/nginx/modsecurity-crs/rules/*.conf
```

### Deployment Strategy

```
Phase 1: Detection Mode (Week 1)
  SecRuleEngine DetectionOnly
  Goal: Collect baseline
  Action: Monitor logs, no blocking

Phase 2: Tuning (Week 2)
  Analyze false positives
  Create exclusion rules
  Test with real traffic

Phase 3: Soft Launch (Week 3)
  SecRuleEngine On
  Higher threshold (10)
  Monitor closely

Phase 4: Production (Week 4+)
  Lower threshold (5)
  Paranoia level 1
  Regular monitoring
```

### Rule Tuning Guidelines

```nginx
# Bad: Disable rule globally
SecRuleRemoveById 942100  ✗

# Good: Disable for specific parameter
SecRuleUpdateTargetById 942100 "!ARGS:blog_content"  ✓

# Bad: Disable WAF for entire location
location /admin/ {
    modsecurity off;  ✗
}

# Good: Adjust threshold for location
location /admin/ {
    modsecurity_rules '
        SecAction "id:1000,phase:1,pass,\
            setvar:tx.inbound_anomaly_score_threshold=10"
    ';  ✓
}
```

### Monitoring Checklist

```bash
# Check if ModSecurity is running
nginx -t
curl -I http://localhost | grep "Mod_Security"

# Review audit logs
tail -f /var/log/nginx/modsec_audit.log

# Count blocks per rule
awk '/\[id "/{print}' /var/log/nginx/modsec_audit.log | \
    grep -o 'id "[0-9]*"' | sort | uniq -c | sort -rn

# False positive check
grep "HTTP/1.1\" 403" /var/log/nginx/access.log

# Update CRS
cd /etc/nginx/modsecurity-crs
git pull
nginx -s reload
```

### Common Mistakes

```
❌ Enabling in blocking mode immediately
❌ Using paranoia level 3+ in production
❌ Not tuning for your application
❌ Disabling entire rule sets for false positives
❌ Not monitoring audit logs
❌ Inspecting static assets (performance waste)
❌ Not updating CRS regularly
❌ Ignoring false positive patterns
❌ Setting threshold too low (more FPs)
❌ Not testing before production deployment
```

### Protection Coverage

```
✓ SQL Injection (OWASP #3)
✓ Cross-Site Scripting (OWASP #7)
✓ Path Traversal
✓ Remote Code Execution
✓ XML External Entity (XXE)
✓ Server-Side Request Forgery (SSRF)
✓ Command Injection
✓ Session Fixation
✓ Scanner Detection
✓ Protocol Violations

✗ Does NOT Replace:
  - Application security code review
  - Regular security patching
  - Secure coding practices
  - Input validation in application
  - Authentication/authorization logic
  - Business logic flaws
```

### Performance Optimization

```nginx
# Disable for static assets
location ~* \.(jpg|png|css|js)$ {
    modsecurity off;
}

# Disable response body inspection
SecResponseBodyAccess Off

# Use paranoia level 1
setvar:tx.paranoia_level=1

# Limit request body size
SecRequestBodyLimit 1048576  # 1 MB

# Cache processed rules
SecDataDir /var/cache/modsecurity
```

**A WAF is an essential security layer but requires tuning for your application. Start in detection mode, analyze logs, create exclusions, then enable blocking. Use OWASP CRS paranoia level 1 with anomaly threshold 5-10 for production. Update rules regularly and monitor continuously.**
